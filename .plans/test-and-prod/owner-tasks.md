# Owner's tasks

Step 1 needs six short tasks and no purchase. Step 2 needs the domain and three sign-ups, each for both environments. Each task gets exact steps when it is due.

## Each yes that is needed

| | Yes to | Costs | Before |
| --- | --- | --- | --- |
| A | Creating `paramorph-test`, and putting the app online in both environments without login | [Step 1](costs-and-limits.md#cost-for-a-month) | Rollout of step 1 |
| B | Creating both databases and servers | [Step 2](costs-and-limits.md#cost-for-a-month), paid by the credits until May 13, 2027 | Rollout of step 2a |
| C | Real AI requests | By use, up to [the AI caps](costs-and-limits.md#caps-what-stops-by-itself) | Rollout of step 2b |
| D | On April 13, 2027: going on after the credits end, and paying by card | [The monthly cost](costs-and-limits.md#cost-for-a-month) and [the caps](costs-and-limits.md#caps-what-stops-by-itself) that hold from then | May 6. Without this yes everything that costs money is switched off, and only the app without login stays in `prod` |

## Before step 1

| | Task | Why only the owner |
| --- | --- | --- |
| 1 | Say yes A | |
| 2 | Open the Firebase console once and accept its terms, if this never happened | Google asks [a person](https://firebase.google.com/docs/projects/terraform/get-started) for it |
| 3 | On the page Billing > Credits, see that the last day is May 13, 2027, and that at least $1,700 are left, plus what the other projects spend. That is enough even when every cap is reached every month | Google shows it only there |
| 4 | Put the days under [Before the credits end](costs-and-limits.md#before-the-credits-end) into the calendar | |
| 5 | Look at the [environment](releases.md#the-environments-on-github) `prod` in `app`, `infra` and `server` on GitHub, and see your name there as the reviewer | The approval rests on it |
| 6 | Add rules to the Claude settings. Refused: `Bash(*approveDeployments*)`, `Bash(*pending_deployments*)` and `Bash(*repos/*/environments*)`. Asked each time: `Bash(*gcloud*)`, `Bash(*terraform*)`, `Bash(*firebase*)`, `Bash(*set-spend-caps*)` and `Bash(*configure-github*)` | Otherwise an AI session could approve a release, remove the approval or change `prod` directly with the owner's sign-in |

## Before step 2a

| | Task | For `test` and `prod` |
| --- | --- | --- |
| 7 | Say yes B | Once for each environment |
| 8 | Choose and buy the domain | Once |
| 9 | Enter the DNS records at the seller of the domain. Each set is shown only when its part is connected, so this comes in three parts: app, emails, server | Both, the emails once |
| 10 | Show Google in Search Console that the domain is yours | Once |
| 11 | Register the app at Google: name, home page, privacy page and the address to return to | Once in each project |
| 12 | Register the app at GitHub, as an OAuth app | Twice, because an OAuth app has one address to return to |
| 13 | Open an account at Resend, add the domain, and make two keys | One account, two keys |
| 14 | Type the three secrets of 11 to 13 into Secret Manager, and in `test` the addresses that may sign up | Both |
| 15 | Name the staff's contact address and read the privacy page | Once |
| 16 | Try each way to sign in | Both |

Tasks 8 to 16 come from the [sign-in plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/owner-tasks.md), which says more about each. New is only that most of them are done twice.

## Order of each rollout

**Step 1**

1. Tasks 1 to 6, and the weekly merge that brings both workflows to `main`. Its releases to `prod` are not approved.
2. `owner/` is applied from the owner's computer: the storage for its own state and the interface for budgets in `paramorph`, and then only the part for `test`: the project, the storage for the state, the accounts for GitHub, the budgets. The owner sees the list first.
3. The names of the release accounts that `owner/` shows go into the GitHub environment `test` of `infra` and `app`.
4. The spend caps for `test`.
5. `test`: the releases of `infra` and then `app` are started by hand, and later ones come by themselves. The checks of [Releases](releases.md#how-it-is-tested).
6. The rest of `owner/` is applied for `prod`, its account names go into `prod` and `prod-preview`, and the spend cap for Cloud Run there is set. The AI cap exists already.
7. `prod`: the releases of `infra` and `app`, each after the owner's approval. The app opens, the geometry engine loads, and a STEP file opens (REL-1).

**Step 2a**, first all of it in `test`, then in `prod`

1. Tasks 7, 8, 10 and 15, and the weekly merge that brings the workflow of `server` to `main`.
2. The domain is connected to the app (task 9 for the app), with the privacy page and still without login. Google wants to see both pages before task 11. Its certificate can take a day.
3. `is_database_enabled = true`: the database, and the secrets. The owner's secrets are still empty.
4. The two database users, with the script.
5. Tasks 11 to 14, and task 9 for the emails.
6. `is_server_enabled = true`: the server with Google's sample image. It comes after the secrets, because a server does not start while one is empty.
7. `api.<domain>` is connected to the server (task 9 for the server).
8. The name of the release account goes into the environment of `server`. Then the first release of `server`, and the app with the server's address.
9. Task 16, and the [checks by hand](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/tests.md#by-hand-once-it-is-online) of the sign-in plan.
10. On the next day: the bill shows the cost of the database and a credit of the same size.
11. Only in `test`: level 2 of the [switch-off](costs-and-limits.md#how-to-switch-everything-off) is practised, and `test` is built again.

**Step 2b**, first in `test`, then in `prod`

1. Yes C.
2. For `prod`: the daily limit for all accounts together exists.
3. The cap for the AI is checked with the script.
4. In `owner/`, `is_ai_enabled = true` gives the server the right to ask the AI.
5. `infra` releases the AI settings, with `PARAMORPH_ALLOW_PAID_REQUESTS` as `yes`.
6. One request. In `test` also the [check after two hours](settings-and-ai.md#how-it-is-tested).
