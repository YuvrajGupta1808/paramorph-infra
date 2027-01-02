# Costs and limits

Without AI, step 1 costs about nothing and step 2 about $20 to $22 a month for both environments together. The credits on the billing account pay for it until May 13, 2027. After that day the owner's card does, so the switch-off or a clear yes happens on **May 6, 2027**.

## Cost for a month

Google's list prices for `us-central1`, read on 2027-01-01. An hour's price is multiplied by 730.

| Part | `test` | `prod` |
| --- | --- | --- |
| **Step 1** | | |
| [Firebase Hosting](https://firebase.google.com/pricing), free up to 360 MB a day, then $0.15 a GB | $0 | $0 to $1 |
| [Cloud Storage](https://docs.cloud.google.com/free/docs/free-cloud-features) for Terraform's state, a few MB | $0 | $0 |
| **Step 1 in total** | **$0** | **$0 to $1** |
| **Step 2, in addition** | | |
| [Cloud SQL](https://cloud.google.com/sql/pricing) `db-f1-micro`, $0.0105 an hour | $7.67 | $7.67 |
| Its storage, 10 GB | $1.70 | $1.70 |
| Its backups, estimated at 5 GB | $0.40 | $0.40 |
| [Cloud Run](https://cloud.google.com/run/pricing), free up to 180,000 processor seconds | $0 | $0 |
| [Secret Manager](https://cloud.google.com/secret-manager/pricing), 6 free, then $0.06 each | $0 to $0.36 | $0 to $0.36 |
| [Artifact Registry](https://cloud.google.com/artifact-registry/pricing), 0.5 GB free, then $0.10 a GB | $0 to $0.20 | $0 to $0.20 |
| [Resend](https://resend.com/pricing), free up to 100 emails a day | $0 | $0 |
| **Steps 1 and 2 in total, without AI** | **about $10** | **about $10 to $11** |
| The AI, by use | $20 at most | $300 at most |

- The free amounts of Cloud Run, Secret Manager and Artifact Registry count once for the whole billing account, not for each project. Other projects on the account use them too.
- The AI costs about $0.42 for an account that uses all its 20 credits. That is 20 times $0.021, the estimate of the [plan of the AI client](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#cost) for a usual request. 50 such accounts cost about $21. The price of the model [doubled on January 1, 2027](https://cloud.google.com/vertex-ai/generative-ai/pricing), and the estimate uses the new one.
- The domain comes on top, once a year. Its price depends on the name.
- GitHub's machines are free for public repos.

## The credits

| Point | State |
| --- | --- |
| The billing account is open, and `paramorph` is connected to it | Checked at Google |
| The amount left, and May 13, 2027 as the last day | Told by the owner. Google shows both only on the page Billing > Credits, which has no command |
| They pay for every Google Cloud service | Told by the owner. To be confirmed on the first bill of step 2a, where the database has to show a credit of the same size |
| They pay for the domain, Resend or GitHub | No, unless the domain is bought through Google Cloud and the bill shows a credit |
| Google warns before they end | Not found in Google's pages, so this plan does not count on it |

## Caps: what stops by itself

A [spend cap](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) pauses one service in one project for the rest of the month. It counts the list price before credits, so it also works while the credits pay.

| Service | `test` | `prod` |
| --- | --- | --- |
| AI | $20 | $300, exists already. $25 from May 6, if `prod` goes on |
| Cloud Run | $5 | $20 |

The cap on Cloud Run matters: two copies that are kept busy all month would cost about $133. When it is reached, login and AI stop, and drawing goes on.

Google says that a cap reacts fast but not at once, so a little more can be spent.

**No cap exists for the database, the storage and Firebase Hosting.** The database has a fixed price, and its storage stops at 20 GB, which is $3.40. Firebase Hosting could cost more when very many people or a robot load the app: 1,000 GB are $150. Only a warning covers that.

So the most that one month can cost is about $37 for `test` and about $333 for `prod`, plus the traffic of the app.

## Warnings

| Warning | Comes by email when | Set by |
| --- | --- | --- |
| A cap gets close | 50%, 80% and 100% of each cap | Google, with the cap |
| `test` costs more than planned | 50%, 90% and 100% of $40, before credits | Terraform |
| `prod` costs more than planned | 50%, 90% and 100% of $60, before credits | Terraform |
| **Real money is spent** | $0.50 and more in a month after credits, in any project of the account | Exists already. Its name says $100, but its amount is $1. It gets a name that fits |
| The credits end | On the days [below](#before-the-credits-end) | The owner's calendar |

Warnings only inform. The figures behind them can be a day old.

## Before the credits end

| Day in 2027 | What happens |
| --- | --- |
| April 13 | The owner decides for each environment: switch off, or go on and pay by card |
| April 22 | Without a yes to going on, also when there is no answer yet: the app tells people that the login of `prod` ends on May 6, two weeks ahead |
| April 29 | Without a yes to going on: step 3 of [level 2](#how-to-switch-everything-off) reaches `prod` with that week's merge. It deletes nothing |
| **May 6** | The switch-off below. In `prod` its step 4 goes out with a merge of `develop` into `main` on that day. Without a clear yes to paying, everything that costs money goes |
| May 11 | Check: the cost of the last three days is $0 in both projects |
| May 13 | The credits end |
| May 14 | Check that the card was not charged, and again when the bill of May is there |

A week lies between the switch-off and the end, because Google's cost figures come late.

**The other projects on the same billing account are not part of this.** They go on and are charged to the card from that day, unless the owner switches them off too.

## How to switch everything off

Three levels. Each can be undone, except where it says so.

| Level | What goes | What stays | Cost after it |
| --- | --- | --- | --- |
| 1. AI off | The AI | App, login, database | About $10 to $11 for each environment |
| 2. Only the app stays (recommended for `prod`) | AI, login, server, database, secrets | The app without login | $0 |
| 3. All off (recommended for `test`) | Everything | Nothing | $0 |

**Level 1.** In `owner/`, set `is_ai_enabled = false` for the environment and apply it. This takes away the server's right to ask the AI, without a release.

**Level 2.**

1. Remove the setting `PARAMORPH_API_URL` of the app and start its release by hand. The login disappears, and drawing goes on.
2. Only if `prod` will come back: export the database to a file on the owner's computer, and try it by loading it into a database there. It holds people's email addresses, so it is encrypted, and deleted after 30 days. The database of the trial is deleted right after it. A backup at Google does not help, because it is out of reach after step 7.
3. Set `is_deletion_allowed = true` and release it. Nothing is deleted yet. This has to be a release of its own, because Terraform looks at the protection that was there before. In `prod` it goes out [a week before](#before-the-credits-end), and a late yes to going on sets it back.
4. Empty the name of the release account in the [GitHub environment](releases.md#the-environments-on-github) of `server`. Then set `is_server_enabled = false` and `is_database_enabled = false` and release it. **This deletes the database, its backups and the secrets for good.**
5. In `owner/`, remove the connection of `api.<domain>` and the right to ask the AI.
6. Look at what is left: no Cloud SQL, no Cloud Run, no secrets and no images.
7. Copy Terraform's state to the owner's computer, because its storage needs billing. Empty the name of the release account of `infra` on GitHub, in `test` or in both `prod` and `prod-preview`, because its releases need that storage too. Then disconnect the project from the billing account. Nothing in it can cost money any more.

For step 7 the order matters when both projects go: first `paramorph-test`, in `owner/`, which would otherwise connect it again. Then the state of `owner/` is copied to the owner's computer, because it is stored in `paramorph`. Last comes `paramorph`, in Google's web page.

Firebase [then falls back to its free plan](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans), which includes the app's files and the own domain. **Its limit is strict:** above 10 GB in a month, which is about 1,600 first visits, Google [switches the app off until the next month](https://firebase.google.com/docs/hosting/usage-quotas-pricing). If the month is already above that on the day of step 7, this can happen at once. So the traffic of the month is checked first, and a busy app keeps its billing and the warnings instead.

**Level 3.** Level 2 up to step 6. Then the names of the release accounts of `test` are emptied in all three repos, and the whole project `paramorph-test` is shut down. Google removes it for good after 30 days, and its ID [can never be used again](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects). A later `test` would get a new address and new registrations at Google and GitHub.

**Stopping the database is not enough.** A stopped one still costs $2.10 for storage and backups, and [$0.01 an hour for its unused address](https://cloud.google.com/sql/pricing), which is $7.30. That is $9.40 instead of $9.77.

**In an emergency**, disconnecting the project from billing stops everything in minutes. Google warns that data can then be [lost for good](https://docs.cloud.google.com/billing/docs/how-to/modify-project), so it is not the normal way.

Level 2 is practised once on `test`, before `prod` has a database. After it, `test` is connected and built again, `is_deletion_allowed` goes back to `false`, the owner types its secrets once more, and the script for the database users runs again. Two things are not proven until then: that the app stays online on its own domain after step 7, as Google's pages say, and that new versions of it can still be released.

## Larger sizes, when they are needed

| Change | Instead of | More for a month | When |
| --- | --- | --- | --- |
| Database with one processor and 3.75 GB | `db-f1-micro`, which Google [advises against for production](https://docs.cloud.google.com/sql/docs/postgres/instance-settings) | $41.64 | Login becomes slow, or many people depend on it |
| [Load balancer](https://cloud.google.com/load-balancing/pricing) in front of the server | The direct connection of the domain | About $18 | The same |

Both only for `prod`. The credits would pay for them until May 13, and after that the card.
