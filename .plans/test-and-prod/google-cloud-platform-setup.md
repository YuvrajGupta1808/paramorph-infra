# Google Cloud Platform setup

Both environments are made from the same Terraform files with different values, so `test` shows what `prod` will do.

## Today

Checked at Google on 2027-01-01, by reading only:

- The project `paramorph` exists and is connected to the billing account. It holds no storage, no service accounts and no Firebase, and the owner is its only user.
- It has a monthly [cap](costs-and-limits.md#caps-what-stops-by-itself) on Google's AI service, and nothing of Paramorph runs there.
- No project for `test` exists.
- The Google account belongs to no organization, so rules for several projects at once are not available.

## What runs in each environment

| Part | Product | From step | Settings |
| --- | --- | --- | --- |
| The app's files | Firebase Hosting | 1 | One site for each project |
| The server | Cloud Run | 2a | 0 to 2 copies, 1 processor, 512 MB |
| The database changes at a release | Cloud Run job | 2a | Runs once for each release |
| The database | Cloud SQL, PostgreSQL 17, edition Enterprise, `db-f1-micro` | 2a | 10 GB, grows to 20 GB at most, daily backup, 7 kept |
| Secrets | Secret Manager | 2a | [Settings and AI](settings-and-ai.md#secrets) |
| The server's releases | Artifact Registry | 2a | The newest 5 are kept |
| The AI | Google Cloud's AI service | 2b | [Settings and AI](settings-and-ai.md#the-ai) |
| Terraform's notes about what it made (the state) | Cloud Storage | 1 | Private, old versions kept |

Everything that has a region is in `us-central1`. Emails go through Resend, which is not a Google product.

## The files

```text
owner/                  Run by the owner only, from the owner's computer
modules/environment/    One environment: server, migration job, database, secrets, stored images
environments/test/      Calls the module with the values of test
environments/prod/      Calls the module with the values of prod
scripts/                Spend caps, database users
tests/                  Terraform's own tests, with made-up providers
```

In step 1 the module is still empty, so the release of `infra` shows an empty list. It is run anyway, to prove that the sign-in and the approval work.

`owner/` holds what is above a single environment, or what a CI job must never be able to change:

- the project `paramorph-test` and its link to the billing account. `paramorph` is only read, so Terraform can never delete it,
- which of Google's services (APIs) are switched on in each project,
- the storage for the state, one in each project, and in `prod` a second one for release lists,
- the Firebase site of each project,
- every account in the table below, and every right that counts for a whole project,
- the [budgets](costs-and-limits.md#warnings),
- from step 2a, the connection of the domain to the app and the server,
- from step 2b, the right of the server to ask the AI.

Its own state gets a separate storage in `paramorph`, which no account of GitHub may open. The first run makes this storage and switches on the interface for budgets there. Until then the state is a file on the owner's computer, which [`.gitignore` keeps out of git](README.md#pull-requests-in-order). Everything else for `prod` is applied only after the checks in `test`.

The ID of the billing account comes from an environment variable and is not in git, because this repo is public.

Two things cannot be Terraform files:

| What | Why | How instead |
| --- | --- | --- |
| The spend caps | Version 8.12 of Google's Terraform provider has no such setting (checked in both the normal and the beta version) | `scripts/set-spend-caps.sh` calls [Google's interface for caps](https://docs.cloud.google.com/billing/docs/how-to/budget-api-spend-cap) with values from a file in git. With `--check` it only compares. It uses the interface for budgets in `paramorph` |
| The two database users | A user that is made the usual way gets [administrator rights](https://docs.cloud.google.com/sql/docs/postgres/users) | `scripts/create-database-users.sh` runs `create-users.sql` of `identity`. It takes the passwords from Secret Manager and never shows them |

## Who may do what

| Account | In each environment | May |
| --- | --- | --- |
| The owner | Both | Everything |
| `infra-release` | One each | Change the server, the database, the secrets, the stored images and who may use each of them. Start programs as `server` and `server-migrations`, write the state of its environment, and read the stored release list. It cannot change rights for the whole project, so it cannot give itself more, raise a limit or touch billing |
| `infra-preview` | `prod` only | Read, to list what a release would change, and store that list |
| `app-release` | One each | Upload the app to Firebase Hosting, and see the names of the project's API keys, which Firebase's tool needs |
| `server-release` | One each | Store an image, start the migration job, and put a new version of the server online. For that it may start programs as `server` and `server-migrations`, so what it releases can read their secrets |
| `server` | One each | Open the database as `server_app`, read its own secrets, ask the AI |
| `server-migrations` | One each | Open the database as `server_migrations`, read that one secret |

- GitHub signs in to Google [without a stored key](https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines) (Workload Identity Federation). Google checks three things in the sign-in: the number of the repo, the branch, and the GitHub environment. `test` accepts only `develop`. `prod` and `prod-preview` accept only `main`. The number is used and not the name, because somebody else could later take over a deleted name.
- `infra-release` can read and change everything that the setup makes in its environment, with its data and secrets. So a merge into `develop` of this repo can do that in `test`, and an approved release can do it in `prod`.
- Pull requests get no Google rights at all. CI checks them with made-up providers.

## The database

- It has a public address, but no network is allowed in. The server reaches it through [Google's own connection](https://docs.cloud.google.com/sql/docs/postgres/connect-run).
- It is protected against deletion in both environments, and so are the server and the migration job. One setting, `is_deletion_allowed`, takes the protection away. It works only when it was released before the change that deletes, so no single merge can delete the database.
- The database passwords and the certificate for the cookies are made by Terraform in a way that never writes them into its state.

## The addresses

Step 2a connects `<domain>` to Firebase Hosting, and `api.<domain>` directly to Cloud Run. Google calls the second one a [preview that it does not recommend for production](https://docs.cloud.google.com/run/docs/mapping-custom-domains), because it can be slow. The recommended load balancer [costs more](costs-and-limits.md#larger-sizes-when-they-are-needed). The app itself does not depend on it, only login, credits and the AI.

The free addresses of step 1 cannot carry the login. The [sign-in plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/infra.md#why-the-server-has-its-own-address) gives the reasons.

## What one domain means for security

A browser treats `test.<domain>` and `<domain>` as the same site. So the cookie setting `SameSite=Lax` does not protect `prod` from a page in `test`. What does:

- The cookies start with `__Host-`, so each belongs to exactly one address, and `test` cannot set one for `prod`.
- The `prod` server accepts changes only from the exact address in its own `PARAMORPH_APP_URL`, and only with its own anti-forgery token.
- Only merged code runs in `test`.

Anybody who finds the address of `test` can open it. Signing up there works only for [the addresses that the owner lists](settings-and-ai.md#secrets). It is kept out of search engines with the header `X-Robots-Tag: noindex`. Both environments share one `firebase.json`, so the release to `test` adds this header to its copy. No real person's data belongs in `test`, and its AI limit is small.

## How it is tested

`terraform test` runs in CI with made-up providers, without a Google account and without cost. It fails when:

- the database lets in a network, or has no protection against deletion while `is_deletion_allowed` is off,
- a secret has a value in the files,
- more than two copies of the server may run,
- the database has another size than `db-f1-micro`, or its storage may grow above 20 GB. A larger size changes this test in the same pull request,
- `test` and `prod` name the same project, database, secret or account,
- the rights of a GitHub account accept another repo, branch or environment,
- a part of step 2 is made while its switch is off.

What these tests cannot show is whether Google accepts the setup. That is tried in `test`, before `prod`.

## What can go wrong

- **The project ID `paramorph-test` is taken.** IDs are unique in all of Google, and this is known only when it is created. Then it gets a short ending, and the address changes with it.
- **Google refuses one more project on the billing account.** Five are connected today, and Google's pages name no number. Then the owner asks Google for more, which [usually takes two working days](https://support.google.com/cloud/answer/6330231), or disconnects a project that is not used.
- **Somebody changes the setup with the owner's own sign-in.** That account may do everything in both projects, without GitHub and without an approval. An AI session on the owner's Mac can use it too. [Task 6](owner-tasks.md#before-step-1) makes such a session ask first, and does not make it impossible.
- **Somebody changes a setting by hand in Google's web page.** The next release shows the difference in its list and sets it back.
- **The state is lost.** Its storage keeps old versions. Without any, each part has to be imported again by hand.
