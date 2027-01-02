# Test and prod on Google Cloud

- Issue: none
- Status: Active. This is a plan only. Nothing of Paramorph runs at Google yet; the project `paramorph`, its AI cap and a budget alert for the whole billing account exist. Each step that creates or costs something needs its own yes from the owner
- Started: 2027-01-01

## Goal

Paramorph runs twice at Google: in `test`, where the owner tries things, and in `prod`, which is shared with other people. A change reaches `test` by itself and `prod` only after the owner approves it.

## What runs where

| | `test` | `prod` |
| --- | --- | --- |
| Google project | New, proposed ID `paramorph-test` | The existing `paramorph` |
| Gets a new version | At every merge into `develop` | At the weekly merge into `main`, after the owner's approval |
| Address in step 1 | `paramorph-test.web.app` | `paramorph.web.app` |
| Address in step 2 | `test.<domain>` and `api.test.<domain>` | `<domain>` and `api.<domain>` |
| Database, secrets, accounts | Its own | Its own |
| AI limit and cost for a month | [Costs and limits](costs-and-limits.md#cost-for-a-month) | [Costs and limits](costs-and-limits.md#cost-for-a-month) |

A mistake in `test` cannot reach the data, the secrets or the server of `prod`. What the two share is the billing account with its free amounts, the domain, and the 100 free emails a day, which a fault in `test` could use up.

## The two steps

| Step | What goes online | What it needs |
| --- | --- | --- |
| 1 | The app without login, in both environments | No domain and no database |
| 2a | Login, credits and the database | The domain, the sign-ups, and pull requests 3 to 9 of the sign-in plan: `identity`, `server`, the login screens and the privacy page |
| 2b | Paramorph's own AI | Login, so that credits are counted, and the AI code of `core`, `server` and `app`, part of which is on hold today |

## The plan, by area

| File | Answers |
| --- | --- |
| [Google Cloud Platform setup](google-cloud-platform-setup.md) | Which products run, how the Terraform files are laid out, and what each part may do |
| [Releases](releases.md) | How a merge reaches `test`, how the owner approves `prod`, and the way back |
| [Settings and AI](settings-and-ai.md) | The settings that differ between the two, the secrets, and how the server reaches the AI |
| [Costs and limits](costs-and-limits.md) | Cost for a month, warnings, caps, and how to switch everything off before the credits end |
| [Owner's tasks](owner-tasks.md) | What only the owner can do, and each yes that is needed |

## What this builds on

The [Google Cloud Platform setup of the sign-in plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/infra.md) describes one environment. This plan takes over its products, region and prices, and replaces its rights, its budget alert at $15, its order of the rollout, and its pull requests 10 to 13. The sign-in plan keeps `identity`, `server`, the screens, the names of the login settings and the run on one computer.

Links to plans in other repos go to `develop`. They work once the pull request with that plan is merged.

## Out of scope

- Login, credits and the screens: the sign-in plan.
- The AI loop and its client: the [core plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/core-and-ai.md).
- Saving projects online, and the checker as an online service. Both add storage or a program, and get a plan of their own.
- The other projects on the same billing account.

## Pull requests, in order

Only a step named "Rollout" creates something at Google, and it starts only after the owner's yes. The files for step 2 therefore arrive switched off, because a merge into `develop` goes online by itself from the first rollout on.

- [ ] 1. `paramorph-studio`: the Terraform job in the shared CI, as the [sign-in plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/infra.md#the-shared-ci) describes it. Whichever plan gets there first makes it. With it, the shared `.gitignore` gets `*.tfstate*`, `*.tfplan` and `.terraform/`. Both have to be on `main` of studio before 2
- [ ] 2. `paramorph-infra`: the files for step 1, for the owner's part and both environments, with tests
- [ ] 3. `paramorph-infra`: the script that sets the spend caps, and the page that says how to switch everything off
- [ ] 4. `paramorph-studio`: the [GitHub environments](releases.md#the-environments-on-github) of `app`, `infra` and `server`, in `standards/github-settings/` and `configure-github.sh`, and the new step of the weekly sync. They have to exist before 5 and 6, because GitHub makes a missing one by itself and without an approval
- [ ] 5. `paramorph-infra`: its release workflow
- [ ] 6. `paramorph-app`: `firebase.json` and its release workflow
- [ ] 7. **Rollout of step 1**, `test` first, then `prod`. Before it, the weekly merge brings 5 and 6 to `main`, because GitHub starts a workflow by hand only when `main` has it
- [ ] 8. `paramorph-infra`: the files for step 2, with every part switched off in both environments
- [ ] 9. `paramorph-server`: its release workflow, after the sign-in plan's pull request 7 has made the program and its container image. With it, online the server also starts while the AI is off ([Settings and AI](settings-and-ai.md#the-ai))
- [ ] 10. **Rollout of step 2a**, after the weekly merge of 9, `test` first. The switch-off is practised on `test` before `prod` starts
- [ ] 11. `paramorph-server`: the part that renews the AI token ([Settings and AI](settings-and-ai.md#the-ai))
- [ ] 12. **Rollout of step 2b**, `test` first
- [ ] 13. `paramorph-app`: a line that tells people when the login ends. Due by April 22, 2027, unless the owner has said yes to going on
- [ ] 14. This folder moves to the archive here, and [its page in `paramorph-studio`](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/test-and-prod.md) to the archive there

The exact order inside each rollout is in [Owner's tasks](owner-tasks.md#order-of-each-rollout).

## Done when

- A merge into `develop` of `app`, `server` or `infra` is online in `test` without anybody doing anything.
- A merge into `main` changes nothing in `prod` until the owner approves it, and then it is online.
- A planted broken release in `test` leaves or brings back the version before it ([REL-6](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#rel-putting-it-online)).
- The account that releases to `test` is refused when it tries to change `prod`.
- `test` was switched off and built again from the files, and the steps were written down as they really went.
- Each warning in [Costs and limits](costs-and-limits.md#warnings) has an owner who gets the email.

## Decisions

Decided by the owner on 2027-01-01:

- Two environments in two Google projects, with `paramorph` as `prod`.
- `develop` goes to `test` by itself, and `prod` waits for an approval.
- The app first without login, then login, database and AI.
- Terraform in this repo.
- The AI is reached through an OpenAI-compatible address, with the address, key and model as settings, and no AI company is named in the code.

Decided in this plan:

- **Step 1 uses Google's free `web.app` addresses.** A domain is needed only for the cookies of the login, so step 1 does not wait for one.
- **One domain for both environments.** A second domain would separate them more strictly in the browser and costs a second yearly fee. [Security](google-cloud-platform-setup.md#what-one-domain-means-for-security) says what protects `prod` instead.
- **The smallest database in both**, although Google advises against it for production. Changing it is one line and a short restart ([costs](costs-and-limits.md#larger-sizes-when-they-are-needed)).
- **The owner's own rights stay out of CI.** Billing, projects and the sign-in of GitHub are set up from the owner's computer, so a stolen CI job of `test` cannot raise a limit, give itself more rights or reach `prod`.
- **Each environment builds its own version.** The app has the server's address built into it, so one build cannot serve both.
- **The name is "Google Cloud Platform setup"**, as the owner asked on 2027-01-01.
- **The switch-off is done by hand on a fixed day**, not by a program. Google warns that a program that removes billing [can delete things for good](https://docs.cloud.google.com/billing/docs/how-to/disable-billing-with-notifications), and `prod` holds other people's accounts.

Checked by a separate plan checker on 2027-01-01. All of its 24 points are worked in, and so are the 12 of a second, shorter check of the changes.
