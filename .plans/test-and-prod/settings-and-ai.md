# Settings and AI

Both environments run the same code. Only the values in this file differ.

## Settings that differ

The full list of the login settings, and what each one is, stays in the [sign-in plan](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/.plans/sign-in-and-credits/infra.md#settings-of-the-server).

| Setting | `test` | `prod` |
| --- | --- | --- |
| `PARAMORPH_AI_ADDRESS` | The address below, with the project `paramorph-test` | The address below, with the project `paramorph` |
| `PARAMORPH_AI_COMPANY` | The name that the app shows | The same |
| `PARAMORPH_AI_KEY_SOURCE` | `host` | `host` |
| `PARAMORPH_AI_MODEL` | The model that is being tried. At Google the name starts with `google/` | The model that was tried |
| `PARAMORPH_ALLOW_PAID_REQUESTS` | `yes` from step 2b | `yes` from step 2b |
| `PARAMORPH_API_URL`, built into the app | `https://api.test.<domain>` | `https://api.<domain>` |
| `PARAMORPH_APP_URL` | `https://test.<domain>` | `https://<domain>` |
| `PARAMORPH_GITHUB_CLIENT_ID`, `PARAMORPH_GOOGLE_CLIENT_ID` | Registered for `test` | Registered for `prod` |
| `PARAMORPH_PASSWORD_EMAILS_PER_DAY` | 5 | 30 |
| `PARAMORPH_SIGN_UP_ALLOWED_ADDRESSES` | The owner's list, a secret | Empty: everybody may sign up |
| `PARAMORPH_SIGN_UP_EMAILS_PER_DAY` | 5 | 40 |

`PARAMORPH_AI_ADDRESS`, `PARAMORPH_AI_KEY` and `PARAMORPH_AI_MODEL` come from the [AI client](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#settings) of `core`, `PARAMORPH_AI_COMPANY` and `PARAMORPH_ALLOW_PAID_REQUESTS` from the plan of `server`.

Four names are new and provisional, until the plan that owns them takes them over:

- `PARAMORPH_AI_KEY_SOURCE`, for `server`. It is `fixed` or `host`, and [The AI](#the-ai) says what each does.
- `PARAMORPH_SIGN_UP_ALLOWED_ADDRESSES`, for the sign-in plan. When it holds addresses, only they can get an account, in all three ways of signing in.
- The two limits for emails, for the sign-in plan. Today they are the fixed numbers 50 and 30, counted in each database. Resend's [free plan](https://resend.com/pricing) allows 100 emails a day for both environments together, and two times 80 is more than that. With the numbers above, 20 stay free for security warnings, as the sign-in plan wants.

## Secrets

Six for each environment, and one more in `test`, each with its own value:

| Secret | Who makes the value |
| --- | --- |
| `PARAMORPH_DATABASE_CONNECTION` | Terraform |
| `PARAMORPH_DATABASE_MIGRATIONS_CONNECTION` | Terraform |
| `PARAMORPH_EMAIL_API_KEY` | The owner, at Resend |
| `PARAMORPH_GITHUB_CLIENT_SECRET` | The owner, at GitHub |
| `PARAMORPH_GOOGLE_CLIENT_SECRET` | The owner, at Google |
| `PARAMORPH_KEY_CERTIFICATE` | Terraform: one PEM text with the certificate and its private key |
| `PARAMORPH_SIGN_UP_ALLOWED_ADDRESSES`, only in `test` | The owner: the addresses that may sign up |

The owner types these values into Secret Manager. They never go through a chat, an issue, a file or GitHub. GitHub holds no secret for Google at all.

## The AI

Google Cloud offers an [OpenAI-compatible address](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/migrate/openai/overview), and the model [planned for the first paid requests](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#cost) is on its list:

```text
https://aiplatform.googleapis.com/v1/projects/<project>/locations/global/endpoints/openapi
```

**The key is not a fixed text there.** Google's page asks for a [token that ends after one hour](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/migrate/openai/auth-and-credentials). A server that reads a key once at its start would stop getting answers after that hour.

| Option | For | Against |
| --- | --- | --- |
| 1. The server gets a fresh token from the machine it runs on (recommended) | No AI key exists, so none can leak. The existing [cap](costs-and-limits.md#caps-what-stops-by-itself) covers it | The server needs a small part that fetches and renews the token |
| 2. Google's other AI address, which takes a fixed key | The simplest code | It is another product with [prepaid money of its own](https://ai.google.dev/gemini-api/docs/billing), and the cap does not cover it. One more secret |
| 3. A fixed Google Cloud key at the address above | Simple code | Google's page does not say that it works there, and recommends such keys [for testing only](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/start/api-keys) |

`core` is ready for option 1: its AI client asks an `IAiKeySource` [before each request](https://github.com/YuvrajGupta1808/paramorph-core/blob/develop/.plans/ai-client.md#the-key-can-change-while-the-program-runs). `PARAMORPH_AI_KEY_SOURCE` tells the server which one to use:

| Value | Key | Used |
| --- | --- | --- |
| `fixed` | `PARAMORPH_AI_KEY`, which is then required | On one computer, and for companies with a fixed key |
| `host` | A token of the server's own account at the host, renewed before it ends. `PARAMORPH_AI_KEY` is then not needed | `test` and `prod` |

The second one is a new part in `server` (pull request 11). Already [pull request 9](README.md#pull-requests-in-order) needs one change in the plan of `server`, where a missing AI setting, or `PARAMORPH_ALLOW_PAID_REQUESTS` without `yes`, stops the start. That is right on one computer. Online it would stop every release of the server until the AI is switched on. So online the server starts without them, and only the AI answers that it is not available. This holds for every later change of the server.

No part names an AI company. The address and the model are settings, so another company needs changed settings and a key, and no new code.

If another company is used later, it becomes one more secret, and a limit has to be set at that company, because Google's cap does not cover it.

## How it is tested

- A test with made-up values goes through both environments and fails when `test` has an address, a project or a secret of `prod`.
- In `server`, with a fake clock: the token is renewed before it ends, and the next request uses the new one.
- In `server`, when no token can be had: it is tried a limited number of times, then the AI answers that it is not available.
- In `test`, one copy of the server is kept running for two hours, with one AI request at the start and one at the end. Without that, Google stops an unused copy after some minutes, and the second request would get a new token in any case.

## What can go wrong

- **The AI limit of the month is reached.** Google refuses each new request until the first day of the next month, or until the owner lifts the cap. The server answers that the AI is not available, the credit comes back, and drawing goes on.
- **One person uses up the whole month in a day.** The cap does not count by day. The sign-in plan already asks the AI plan for a limit for all accounts together for each day, and step 2b does not start in `prod` without it.
- **The token cannot be renewed.** The server tries a limited number of times, then answers that the AI is not available, and the credit comes back.
- **A secret is missing.** The new server version does not start, gets no visitors, and names the setting in its log.
