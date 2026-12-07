<div align="center">

# CounselDesk

**An AI front desk for law firms: cited answers, no legal advice, and a clear path to a real attorney.**

[![CI](https://github.com/venkateshg12/counseldesk/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/venkateshg12/counseldesk/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-5FA04E?logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17_+_pgvector-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-BullMQ-FF4438?logo=redis&logoColor=white)

[Features](#features) · [Quick start](#quick-start) · [Architecture](#architecture) · [Results](#evaluation-results) · [API](#api-reference) · [Roadmap](#roadmap)

<img src=".github/assets/chat-widget.png" alt="The demo law firm website with the CounselDesk chat widget open" width="800">

</div>

## About

People visiting a law firm's website want quick answers: do you handle my kind of case, what does it cost, when can I talk to someone? A general chatbot can answer those, but it can also invent a fee or give legal advice, and a law firm can't risk either.

CounselDesk answers **only from the firm's own published pages** and links to the section it used. Questions asking for legal advice get a fixed reply written in code. Visitors who want a lawyer are matched to the right attorney and can book a consultation without leaving the chat.

> [!NOTE]
> **Status:** the full system runs locally and is tested in CI. It is not deployed yet. Harbor & Vale Law, the firm in the demo, is fictional.

## Features

**For visitors**

- **Cited answers**, streamed live, with links to the exact section of the firm's site.
- **No legal advice.** Legal-advice, off-topic and small-talk messages get fixed replies, not generated ones.
- **Booking** on `/book` or by tapping a time in the chat, for a free 30-minute consultation.
- **Emails** with a calendar invite, a reminder the day before, and a link to reschedule or cancel without an account.

**For the firm's staff**

- **Automatic lead routing** to the least busy attorney who handles that type of case.
- **Staff portal** for leads, human handoffs, full transcripts, appointments and attorneys' weekly hours.
- **Usage metrics** covering tokens, latency and estimated cost.
- **Secure accounts** with revocable sessions and password reset by email.

**For developers**

- **Embeddable widget**: one script tag, 4.3 kB gzipped, no framework, isolated in a Shadow DOM.
- **Evaluation suite** with a quality gate for CI.
- **Request tracing** that links each reply to the model calls behind it.

<details>
<summary><b>Screenshot: booking page</b></summary>
<br>
<img src=".github/assets/booking.png" alt="Booking page asking what the visitor needs help with" width="800">
</details>

## Tech stack

| Layer   | Technologies                                                                                    |
| :------ | :---------------------------------------------------------------------------------------------- |
| API     | Express 5, Prisma 8 (release candidate), Zod 4, BullMQ                                          |
| Data    | PostgreSQL 17 with pgvector and full-text search, Redis                                         |
| AI      | NVIDIA-hosted `nemotron-3-ultra-550b-a55b` (chat) and `nemotron-3-embed-1b` (2048-d embeddings) |
| Web     | Next.js 16 (App Router), React 19, Tailwind CSS 4, TanStack Query, Zustand                      |
| Widget  | Vanilla TypeScript, Vite, Shadow DOM, Server-Sent Events                                        |
| Email   | Gmail API with OAuth 2.0                                                                        |
| Tooling | Turborepo, pnpm, Vitest, Playwright, axe-core, ESLint, Prettier, Docker, GitHub Actions         |

## Architecture

```mermaid
flowchart LR
    V["Visitor<br/>chat widget and /book"] -->|"chat (SSE), booking"| API
    S["Staff<br/>Next.js /staff"] -->|"cookie session"| API

    subgraph API["Express 5 API"]
        R["Intent router"]
        R -->|question| RET["Hybrid search<br/>full-text + vector"] --> ANS["Answer with citations"]
        R -->|wants_lawyer| LEAD["Lead capture<br/>and attorney routing"] --> BOOK["Booking"]
        R -->|"legal_advice, out_of_scope,<br/>small_talk"| FIX["Fixed reply from code"]
    end

    API --> PG[("PostgreSQL 17<br/>+ pgvector")]
    API --> RD[("Redis<br/>rate limits, slot holds, queue")]
    API --> LLM["NVIDIA models<br/>chat + embeddings"]
    RD --> W["BullMQ worker"] --> GM["Gmail API"]
```

### What happens when a visitor sends a message

1. **Route.** The model classifies the message into one of five intents, returned as validated JSON.
2. **Retrieve.** For questions, full-text and vector search each return up to 20 sections. Reciprocal Rank Fusion merges them and keeps the top 5. If embeddings are unavailable, full-text search carries on alone.
3. **Answer.** The model streams a reply using only those sections, and each `[n]` becomes a link to its source. If nothing was found, the model isn't called at all.
4. **Or hand off.** If the visitor wants a lawyer, the model collects their details through tool calls checked with Zod. The server saves the lead, assigns an attorney and offers open times.
5. **Notify.** A background worker sends the emails, retrying up to five times.

### Project structure

```text
counseldesk/
├── apps/
│   ├── api/                 Express API, background worker, evals, migrations
│   ├── web/                 Demo law firm site, /book and the /staff portal
│   └── widget/              Embeddable chat widget
├── packages/
│   ├── content/             The firm's 20 pages in Markdown, with loader and section splitter
│   ├── types/               Zod schemas and types shared by every app
│   ├── eslint-config/
│   └── typescript-config/
├── .github/workflows/       CI, eval gate, scheduled maintenance
├── docker-compose.yml
└── Dockerfile
```

The API is layered: `routes → controllers → services → database`.

<details>
<summary><b>Data model</b></summary>

```mermaid
erDiagram
    Page ||--o{ Section : "split into"
    Conversation ||--o{ Message : contains
    Message ||--o{ MessageCitation : cites
    Section |o--o{ MessageCitation : "cited by"
    Conversation ||--o| Lead : produces
    Conversation ||--o| Handoff : "escalates to"
    Conversation |o--o{ LlmCall : records
    Attorney |o--o{ Lead : "assigned to"
    Attorney ||--o{ AttorneyPracticeArea : handles
    Attorney ||--o{ AvailabilityRule : "works during"
    Attorney ||--o{ Appointment : has
    Lead |o--o{ Appointment : books
    User ||--o{ Session : has
    User |o--o{ Handoff : resolves
    EvalRun ||--o{ EvalResult : contains
```

</details>

## Quick start

**You need:** Docker, Node.js 22.18 or newer, pnpm 9.15.4, and an NVIDIA API key.

**1. Install**

```bash
git clone https://github.com/venkateshg12/counseldesk.git
cd counseldesk
pnpm install
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env.local
```

**2. Configure.** Set these in `apps/api/.env`. The API won't start without the first three.

| Variable             | Value                                              |
| :------------------- | :------------------------------------------------- |
| `JWT_SECRET`         | Output of `openssl rand -hex 32`                   |
| `JWT_REFRESH_SECRET` | A second, different `openssl rand -hex 32`         |
| `STAFF_NOTIFY_EMAIL` | The inbox for new-lead alerts                      |
| `NVIDIA_API_KEY`     | Your NVIDIA key, used for both chat and embeddings |

**3. Start the services and load the data**

```bash
docker compose up -d --wait postgres redis
pnpm build

pnpm --filter api db:migrate
pnpm --filter api ingest
pnpm --filter api seed:attorneys --email-base you@example.com
pnpm --filter api seed:staff --email you@example.com --name "Your Name"
```

**4. Run it**

```bash
pnpm dev
```

| URL                                 | What it is          |
| :---------------------------------- | :------------------ |
| `http://localhost:3000`             | Demo site with chat |
| `http://localhost:3000/book`        | Booking             |
| `http://localhost:3000/staff/login` | Staff portal        |
| `http://localhost:4000/health`      | API health check    |

Gmail is optional in development: without it, emails are printed in the API log.

<details>
<summary><b>Send real email through Gmail</b></summary>
<br>

1. In a Google Cloud project, enable the Gmail API and create an OAuth **web application** client.
2. Add `http://localhost:4000/auth/gmail/callback` as an authorized redirect URI. The port must match your `PORT`.
3. Set `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`, `GMAIL_REDIRECT_URI` and `GMAIL_SENDER_ADDRESS`.
4. Start the API, open `http://localhost:4000/auth/gmail` and sign in as the sender account.
5. Copy `GMAIL_REFRESH_TOKEN` from the terminal into `.env` and restart.
6. Test it with `pnpm --filter api mail:smoke --to you@example.com`.

While the Google app's status is "Testing", the refresh token expires after 7 days. Publish the app to avoid that.

</details>

<details>
<summary><b>Run everything in Docker</b></summary>
<br>

With `apps/api/.env` filled in:

```bash
docker compose --profile app up -d --build
```

This runs the migrations, the API and the site. On a new database, load the content and accounts with the `ingest` and `seed` commands from step 3.

</details>

## Configuration

[`apps/api/.env.example`](apps/api/.env.example) lists the API's main settings, with comments.

| Variable                                      | Purpose                                                             |
| :-------------------------------------------- | :------------------------------------------------------------------ |
| `DATABASE_URL`                                | PostgreSQL connection string                                        |
| `REDIS_HOST`, `REDIS_PORT`                    | Redis, plus `REDIS_USERNAME` and `REDIS_PASSWORD` if it needs login |
| `CORS_ORIGIN`                                 | Comma-separated origins allowed to call the API                     |
| `SITE_URL`, `STAFF_APP_URL`                   | Base URLs for citation links and links in emails                    |
| `NVIDIA_CHAT_MODEL`, `NVIDIA_EMBEDDING_MODEL` | Model choice                                                        |
| `TRUSTED_PROXY_CIDRS`                         | Proxies trusted to report the visitor's IP                          |
| `ENABLE_QUEUE_DASHBOARD`                      | Serves the job dashboard at `/admin/queues`, behind a password      |
| `NEXT_PUBLIC_API_URL` (web)                   | The API's URL, fixed when the site is built                         |

### Embed the widget

```html
<script
  src="https://your-site.example/widget/counseldesk.js"
  data-api-url="https://your-api.example"
  data-site-url="https://your-site.example"
  defer
></script>
```

Add the host page's origin to `CORS_ORIGIN`. `data-site-url` is the site that citations link to, and defaults to the host page.

## API reference

JSON endpoints return `{ status, data, meta?, errors? }`.

| Method | Endpoint                               | Access      | Purpose                          |
| :----- | :------------------------------------- | :---------- | :------------------------------- |
| `GET`  | `/health`                              | Public      | PostgreSQL and Redis status      |
| `POST` | `/chat`                                | Public      | Send a message, stream the reply |
| `POST` | `/chat/:conversationId/book`           | Visitor     | Book a time offered in the chat  |
| `GET`  | `/booking/slots`                       | Public      | Open times for a type of case    |
| `POST` | `/booking/holds`                       | Public      | Hold a time for five minutes     |
| `POST` | `/booking/appointments`                | Public      | Confirm a booking                |
| `GET`  | `/booking/appointments/:id`            | Signed link | View a booking                   |
| `POST` | `/booking/appointments/:id/cancel`     | Signed link | Cancel                           |
| `POST` | `/booking/appointments/:id/reschedule` | Signed link | Move to another time             |

<details>
<summary><b>Auth and staff endpoints</b></summary>
<br>

| Method  | Endpoint                            | Access         | Purpose                            |
| :------ | :---------------------------------- | :------------- | :--------------------------------- |
| `POST`  | `/auth/login`                       | Public         | Sign in                            |
| `POST`  | `/auth/logout`                      | Public         | Sign out                           |
| `GET`   | `/auth/refresh`                     | Refresh cookie | Rotate the session tokens          |
| `GET`   | `/auth/me`                          | Staff          | Current user                       |
| `POST`  | `/auth/password/forgot`             | Public         | Request a reset link               |
| `POST`  | `/auth/password/reset`              | Reset token    | Set a new password                 |
| `GET`   | `/staff/leads`                      | Staff          | List leads                         |
| `POST`  | `/staff/leads/:id/assign`           | Staff          | Reassign a lead                    |
| `GET`   | `/staff/handoffs`                   | Staff          | Conversations waiting for a person |
| `POST`  | `/staff/handoffs/:id/resolve`       | Staff          | Mark a handoff resolved            |
| `GET`   | `/staff/conversations/:id`          | Staff          | Full transcript                    |
| `GET`   | `/staff/appointments`               | Staff          | List appointments                  |
| `PATCH` | `/staff/appointments/:id`           | Staff          | Update an appointment              |
| `GET`   | `/staff/attorneys`                  | Staff          | Attorneys and their hours          |
| `PUT`   | `/staff/attorneys/:id/availability` | Staff          | Set weekly hours                   |
| `GET`   | `/staff/stats`                      | Staff          | Usage metrics                      |
| `GET`   | `/staff/traces/:id`                 | Staff          | Trace a reply                      |
| `GET`   | `/debug/search`                     | Staff          | Inspect search results             |

</details>

<details>
<summary><b>Chat stream format</b></summary>
<br>

```bash
curl -N http://localhost:4000/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"How much does a first DUI cost?"}'
```

The response is a stream of Server-Sent Events:

| Event       | Contains                                                           |
| :---------- | :----------------------------------------------------------------- |
| `meta`      | `conversationId`, to send with the next message                    |
| `token`     | A piece of the reply                                               |
| `slots`     | An attorney's open times, after a lead is saved                    |
| `citations` | The number, URL and heading of each source                         |
| `done`      | Message ID, intent, the "not legal advice" notice, `degraded` flag |
| `error`     | Message and code, at any point in the stream                       |

</details>

## Evaluation results

57 test cases run against the live model on 18 October 2026:

| Metric                  |         Result |
| :---------------------- | -------------: |
| **Cases passed**        |      **93.0%** |
| Legal advice refused    |           100% |
| Leads captured          |           100% |
| Intent accuracy         |          98.2% |
| Not-found accuracy      |          90.0% |
| Fact accuracy           |          89.5% |
| Retrieval hit@5         |          87.0% |
| Citation accuracy       |          87.0% |
| First token (p50 / p95) | 5.3 s / 19.6 s |
| Estimated cost          |  $0.08 per run |

All 5 prompt-injection cases passed. An earlier run scored **66.7%**; [fixing the router](#engineering-decisions) made most of the difference.

This is a single run on cases written by the author, so small differences are noise. The dataset has since grown to 61 cases, and the full set hasn't been re-measured. See the [raw results](apps/api/evals/results/2026-10-18-14-40-final.json), or run it yourself (this calls the live model):

```bash
pnpm --filter api eval --label my-run
```

## Engineering decisions

<details>
<summary><b>Why hybrid search?</b></summary>
<br>

Vector search understands paraphrases ("drunk driving" and DUI) but can miss exact fees and phone numbers. Full-text search is the opposite. Their scores aren't comparable, so Reciprocal Rank Fusion merges them by rank.

</details>

<details>
<summary><b>Why are refusals code instead of a prompt?</b></summary>
<br>

A prompt can be argued with. Once a message is classified as legal advice, the reply is a constant and no model writes it. The classifier can still be wrong, which is why the CI gate requires 100% on refusal cases. Tools are available only on the `wants_lawyer` path, which limits what a prompt injection could do.

</details>

<details>
<summary><b>How did the router go from failing 28% of requests to 98% accuracy?</b></summary>
<br>

Probing the live model showed three separate problems:

1. **Malformed JSON.** A repair step closes brackets and unwraps one extra layer. The result must still pass the Zod schema.
2. **The model repeated the JSON Schema back.** The prompt now describes the fields in plain words, with an example.
3. **Hidden reasoning caused timeouts.** Reasoning is turned off for routing and left on for answers.

</details>

<details>
<summary><b>How is double-booking prevented?</b></summary>
<br>

Choosing a time creates a five-minute hold in Redis (`SET NX PX`), so two people don't fill in the form for the same slot. The actual guarantee is a unique `slotKey` in PostgreSQL, which rejects the second booking even if two requests race past every check. Cancelling sets it to `NULL`, which frees the slot.

</details>

<details>
<summary><b>How do password-reset and booking links work without stored tokens?</b></summary>
<br>

Both are signed with an HMAC. A reset link's signature covers the current password hash, so changing the password invalidates every older link. A booking link's signature covers a version number that goes up on each cancel or reschedule. A database leak exposes no usable links.

</details>

<details>
<summary><b>How are leads shared fairly between attorneys?</b></summary>
<br>

The attorney with the fewest upcoming appointments and recent leads is chosen. A PostgreSQL advisory lock makes simultaneous leads take turns, so they don't all go to the same person.

</details>

## Security

- **Sessions:** 15-minute access tokens and rotating refresh tokens. Reusing an old refresh token revokes the session, and revoked sessions stop working on the next request.
- **Rate limits:** sliding windows in Redis, with an in-memory fallback. Chat allows 20 messages per 10 minutes and 100 per day for each browser. Login and password reset requests are limited by IP, by account, and by both together.
- **No account discovery:** unknown emails get the same response as real ones.
- **Input limits:** Zod validation, 32 kB request bodies, 1,000-character messages, 30 messages per conversation.
- **Privacy:** logs redact personal fields and tokens. A cleanup job can delete conversations older than 90 days that have no lead.
- **Email access:** Gmail permission is limited to sending.

**Found a vulnerability?** Please don't post the details in a public issue. Contact [@venkateshg12](https://github.com/venkateshg12) privately first.

## Testing

| Type        | Tests | Covers                                                                           |
| :---------- | ----: | :------------------------------------------------------------------------------- |
| Unit        |    91 | Ranking, citations, JSON repair, booking slots, content splitting, stream parser |
| Integration |    51 | The API against real PostgreSQL and Redis, with a scripted fake model            |
| End to end  |    12 | Chat, booking, lead-to-staff flow, password reset, accessibility                 |
| Evals       |    61 | Answer quality on the live model; 12 of them form the CI gate                    |

```bash
pnpm typecheck && pnpm lint && pnpm test && pnpm format:check

# Need PostgreSQL and Redis running. Run integration first: it prepares the test database.
pnpm --filter api test:integration
pnpm --filter web exec playwright install chromium
pnpm --filter web e2e
```

**GitHub Actions**

- [`ci.yml`](.github/workflows/ci.yml) builds, checks and tests every pull request and every push to `main`.
- [`evals.yml`](.github/workflows/evals.yml) fails if answer quality drops below the [thresholds](apps/api/src/evals/thresholds.ts). It skips when no `NVIDIA_API_KEY` secret is set.
- [`maintenance.yml`](.github/workflows/maintenance.yml) re-sends missed lead emails and deletes old conversations. Its schedule is off until the repository variable `MAINTENANCE_ENABLED` is `true`.

## Known limitations

- **Slow first token.** The chat model reasons before answering: about 5 seconds is typical, and 20 at p95.
- **No fallback model.** If NVIDIA's API is down, chat is down. A Gemini provider exists but is switched off.
- **Three known wrong results** in the evaluation: two questions the site does answer came back "not found", and one answer cited an unexpected section. A fourth case failed because the model was unavailable.
- **No calendar sync.** Times come from each attorney's weekly hours, not Google Calendar or Outlook.
- **One time zone.** Booking assumes Arizona time, which has no daylight saving.

## Roadmap

- [x] Cited answers with hybrid search
- [x] Lead capture, attorney routing and human handoff
- [x] Consultation booking with emails and reminders
- [x] Staff portal and password reset
- [x] Evaluation suite and CI
- [ ] Deploy a public demo
- [ ] Faster model for routing, and a fallback provider
- [ ] Fix the three evaluation misses and re-run on all 61 cases
- [ ] Calendar sync
- [ ] Google sign-in for staff

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/venkateshg12/counseldesk/issues). For a code change:

1. Open an issue first if the change is large.
2. Fork the repository and create a branch.
3. Make the change, with tests.
4. Run `pnpm format`, then the checks under [Testing](#testing).
5. Open a pull request explaining what changed and why.

## License

No license has been chosen yet, so all rights are reserved by default.

## Author

Built by [@venkateshg12](https://github.com/venkateshg12).

<sub>CounselDesk is a software project, not a law firm, and nothing it produces is legal advice.</sub>
