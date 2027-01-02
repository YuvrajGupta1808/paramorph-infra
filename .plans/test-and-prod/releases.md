# Releases

A merge into `develop` puts the new version into `test`. A merge into `main` prepares the same for `prod` and then waits until the owner presses "Approve" on GitHub.

## Three repos release, each its own part

| Repo | Puts online |
| --- | --- |
| `paramorph-app` | The app's files, to Firebase Hosting |
| `paramorph-server` | The database changes and the server, to Cloud Run. `core` and `identity` go online as part of it |
| `paramorph-infra` | Changes to the setup itself |

Each has one workflow file, `deploy.yml`, that starts on a push to `develop` or `main`. It can also be started by hand for these two branches, with the same approval. That is needed for a first release, for a rebuilt environment, and when only a setting of the app changed. It does not wait for the version tag, because a workflow cannot be started by a tag that another workflow made with GitHub's own token.

When one change needs several repos, the order is `infra`, then `server`, then `app`. A server version therefore has to work with the app version before it.

## From a merge to `test`

```mermaid
flowchart LR
    Merge[Merge into develop] --> Build[Build, without any Google rights]
    Build --> Upload[Sign in to test and upload]
    Upload --> Check[Check the address]
    Check -->|works| Done[Online in test]
    Check -->|broken| Back[The version before stays or comes back]
```

## From a merge to `prod`

```mermaid
flowchart LR
    Merge[Weekly merge into main] --> Build[Build, without any Google rights]
    Build --> Wait{Owner approves?}
    Wait -->|yes| Upload[Sign in to prod and upload]
    Wait -->|no| Stop[prod stays as it is]
    Upload --> Check[Check the address]
    Check -->|works| Done[Online in prod]
    Check -->|broken| Back[The version before stays or comes back]
```

- The approval belongs to the [environment](#the-environments-on-github) `prod`.
- GitHub sends the owner an email when a release waits. Each repo with a change asks once, so a week has at most three approvals.
- For `infra`, the list of what would be created, changed or removed is shown before the approval. It shows names only, because the logs of a public repo are public. After the approval exactly that list is carried out, and nothing newer. A list also holds the server's image and its share of visitors from the day it was made. So when `server` was released in between, the release stops, and the list is made again. The full list can hold private values, so it waits in a private storage of `prod` and is deleted after 30 days.
- An urgent fix on a `hotfix/` branch goes the same way, because it also ends in `main`.
- Two releases of one repo never run at the same time in one environment.
- After the approval a release first checks that its commit is still the newest on `main`. If not, it stops, so an old release that waited cannot replace a newer one.

**A limit of the approval:** GitHub sees who is signed in, not who presses the button. An AI session on the owner's Mac uses the owner's GitHub sign-in and could approve as well. So the owner adds rules to the Claude settings that refuse it ([task 6](owner-tasks.md#before-step-1)), and approves in the browser.

## The environments on GitHub

`configure-github.sh` in `paramorph-studio` makes them in `app`, `infra` and `server`:

| Environment | Accepts | Approval |
| --- | --- | --- |
| `test` | Only `develop` | None |
| `prod-preview`, only in `infra` | Only `main` | None. It can read and store the list, and change nothing else. It runs without Terraform's lock (`-lock=false`), which it may not write |
| `prod` | Only `main` | The owner is the [required reviewer](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments). Nobody can go around it, also not the owner. "Prevent self-review" stays off, because the owner also starts the release |

This is free, because the repos are public. They have to exist before the first `deploy.yml` is merged: GitHub makes a missing environment by itself, without any rule. As a second net, the release job stops when `prod` has no reviewer.

Each environment holds the name of the Google account that releases to it. Before the rollout and after a switch-off this setting is empty, and the release then ends with a note instead of an error.

## What each release does

**App.** One job runs `npm ci` and `npm run build` and has no Google rights, because it runs code from many npm packages. A second job signs in and uploads the result with Firebase's own tool, in a fixed version. That tool brings many packages too, and the account it runs with can change only the app's files of that one environment. From step 2a the build gets the server's address as `PARAMORPH_API_URL`. Without it the app shows no login.

**Server.**

1. Build the image, start it once, and store it in Artifact Registry under the ID of its commit.
2. Run the migration job with the new image. When it fails, the release stops here.
3. Put the new version online [without visitors](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration), and call `/health` on its own test address.
4. Send the visitors to it. When step 3 failed, they stay on the old version.

Terraform makes the server and the migration job once with Google's sample image. After that it leaves the image of both and the share of visitors alone. Otherwise each change of the setup would undo the last release.

**Infra.** `terraform plan`, then `terraform apply` of exactly that plan. A changed setting of the server makes a new version that gets no visitors yet, so the release then does steps 3 and 4 of the server. A plan that would delete the database fails, unless [the protection was taken away before](google-cloud-platform-setup.md#the-database).

## The way back

| Part | How | Loses |
| --- | --- | --- |
| App | Firebase keeps the old versions, and [the one before is made live again](https://firebase.google.com/docs/hosting/manage-hosting-resources) | Nothing |
| Server | The visitors go back to the version before | Nothing, because database changes are first added and only later removed |
| Setup | A pull request that undoes the change | Depends on the change, and the list shows it |
| Data | The backup of the day before | Everything since then |

The check after an app release opens the address and looks for the ID of the new commit. When it is missing, the workflow makes the version before live again.

## What changes for the weekly release

Nothing in the steps that exist. After the merge into `main` one step is added: the owner approves `infra`, `server` and `app`, in this order. The README of `standards/` in `paramorph-studio` gets that step with pull request 4 of this plan. The `app` fork is still tagged by hand, and the tag has no effect on `prod`.

## How it is tested

In `test`, before `owner/` makes the accounts for `prod`. Until then each release to `prod` is refused by Google:

- a merge with a visible change is online without anybody doing anything,
- a planted server version whose `/health` fails gets no visitors,
- a planted app version without its commit ID is replaced by the one before,
- a workflow on another branch, and one from another repo, are refused by Google,
- once they exist, the accounts of `test` are refused in `prod`.

For `prod`: a release is rejected once, and nothing changes. An older release that is approved after a newer one stops by itself.

## What can go wrong

- **Nobody approves.** GitHub ends a waiting release after 30 days. `prod` stays as it is, and the next merge asks again.
- **A database change works in `test` and fails in `prod`**, because the data differs. The release stops before the new server starts, and the old one goes on.
- **`server` is released while a list of `infra` waits.** Carrying the list out could bring back the older server, so the `infra` release stops.
- **`app` is approved before `server`.** A new screen may then call a route that is missing, and shows its error message. Drawing goes on.
