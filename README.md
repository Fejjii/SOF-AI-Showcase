<p align="center"><img src="screenshots/00-banner.png" alt="SOF AI: Recruiters call. My AI answers." width="100%"></p>

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
<img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-realtime%20voice%20%7C%20Responses%20%7C%20embeddings-412991?logo=openai&logoColor=white">
<img alt="Twilio" src="https://img.shields.io/badge/Twilio-voice-F22F46?logo=twilio&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white">
<img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-vector%20search-DC244C">
<img alt="AWS S3" src="https://img.shields.io/badge/AWS-S3-FF9900?logo=amazonaws&logoColor=white">
<img alt="Fly.io" src="https://img.shields.io/badge/Fly.io-4%20apps-8B5CF6?logo=flydotio&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
<img alt="LLM engineering" src="https://img.shields.io/badge/LLM-voice%20agent%20%7C%20RAG%20%7C%20evals%20%7C%20guardrails-8B5CF6">
<img alt="GitHub Actions" src="https://img.shields.io/badge/CI-GitHub%20Actions%20(self--hosted)-2088FF?logo=githubactions&logoColor=white">
</p>

<p align="center"><b>My own AI assistant for recruiters, on the phone and in the chat on my website.<br>It answers only from facts I approved, and says so when it has none.</b></p>

<p align="center"><a href="https://www.sofienfejji.com/ask/#ask"><b>👉 Try the chat</b></a> &nbsp;·&nbsp; <a href="https://www.sofienfejji.com/contact/#contact"><b>Call my AI agent</b></a> (the number is in the Contact section of my website)</p>

> [!NOTE]
> This is the **public showcase** of SOF AI. The source code is private. **Code access is available on request** for interviews and technical reviews: reach out on LinkedIn.

---

## What it is

Recruiters want straight answers when it suits them, and I cannot take every call. A general chatbot would guess, and a wrong guess about my career costs more than no answer. So I built SOF AI: an assistant that speaks for me on two channels, a phone line with a real-time voice agent and the chat on my website, in English, French or German.

I built the control first. Both channels answer only from facts I uploaded and approved. When no approved fact matches, they say so instead of guessing. The website chat never touches my private knowledge base: it reads a separate copy that holds approved facts only.

This page is about **how it is engineered**: the architecture, the AI layer, the privacy boundary, and how it is tested and deployed.

| | What to look at |
| --- | --- |
| 🔒 **Privacy by design** | Two separate stores with separate credentials. A fact reaches the website only after my approval and a sync, and a removal blocks the chat until the copy is clean again |
| 🧠 **AI engineering** | A real-time voice agent with one narrow tool, a stateless website chat with no tools, semantic search with a keyword fallback, checks before and after every model call |
| ✅ **Testing** | 7,770 automated tests on every merge, mutation testing on the publishing rules, prompt-injection probes and a synthetic recruiter benchmark |
| ⚙️ **Operations** | Four small apps on Fly.io, each with only the secrets its job needs. Deploys name an exact commit with green CI. CI runs on my own machine |

## Status

**Live pilot.** The chat on [www.sofienfejji.com](https://www.sofienfejji.com) answers visitors, and the phone line takes calls, capped at four minutes per call. All four apps still run on infrastructure I set up as staging: there is no separate production environment yet.

## Architecture

```mermaid
flowchart TB
  subgraph people["People"]
    caller["Recruiter on the phone"]
    visitor["Website visitor"]
    me["Me"]
  end

  subgraph web["My website (Vercel)"]
    widget["Chat panel"]
    proxy["Server-side proxy"]
    faq["Static FAQ fallback"]
  end

  subgraph fly["Fly.io apps"]
    phone["Phone agent"]
    chat["Ask Sofien public chat"]
    upload["Upload and admin app"]
    sync["Sync worker (internal only)"]
  end

  subgraph openai["OpenAI models"]
    voice["Realtime voice model"]
    text["Text models"]
    embed["Embedding model"]
  end

  subgraph private["Private data"]
    brain[("Neon Postgres: private Brain")]
    qbrain[("Qdrant: private collection")]
    s3[("S3: encrypted originals and backups")]
  end

  subgraph public["Public data"]
    pkb[("Neon Postgres: public_kb, approved facts only")]
    qpub[("Qdrant: public collection")]
  end

  telephony["Twilio telephony"]

  caller --> telephony --> phone
  visitor --> widget --> proxy --> chat
  proxy -.-> faq
  me --> upload

  phone --> voice
  phone --> text
  phone --> embed
  phone -->|"read"| brain
  phone -->|"search"| qbrain

  chat --> text
  chat --> embed
  chat -->|"read only"| pkb
  chat -->|"search"| qpub

  upload -->|"write"| brain
  upload --> qbrain
  upload --> s3
  upload -->|"mark stale only"| pkb

  sync -->|"read only"| brain
  sync -->|"write approved facts"| pkb
  sync --> qpub
  sync --> embed
```

- **Two data sides.** The phone reads my private knowledge base, the Brain. The website chat can reach only `public_kb` and the public Qdrant collection, and it refuses to start if it is given any Brain setting.
- **One direction of flow.** Approved facts move from the Brain to `public_kb` through the sync worker. Nothing flows back. A test keeps the website from ever showing more than the phone may say.
- **Postgres is the truth, the index only suggests.** Every search hit is re-read from Postgres before it is used, so a stale vector cannot surface text on its own.
- **One job per app.** Each Fly.io app holds only the credentials its job needs. The sync worker has no public address at all.
- **Fail closed.** A missing setting, an unreachable store or an unclear permission stops the request instead of guessing.

More detail: [architecture](docs/architecture.md) · [workflows](docs/workflows.md) · [security and privacy](docs/security-and-privacy.md)

## Tech stack

| Area | Technology |
| --- | --- |
| Backend | Python 3.12, standard-library HTTP for the public chat, Ruff, pytest |
| Voice | OpenAI realtime voice model (`gpt-live-1`) with a built-in voice, Twilio webhooks and media streams |
| Text models | OpenAI Responses API: `gpt-6.1-sol` for phone answers with `gpt-4.1-mini` as the lighter route, `gpt-6-luna` for the website chat |
| Search | OpenAI `text-embedding-3-small` at 256 dimensions, Qdrant with separate private and public collections |
| Data | Neon Postgres (the Brain, and a separate database for `public_kb`), AWS S3 with application-level AES-256-GCM encryption |
| Sign-in | scrypt password hash plus WebAuthn passkeys |
| Documents | Local PDF and Word conversion (`pypdf`, `python-docx`), no OCR service and no model call |
| Hosting | Fly.io (four apps), Docker images pinned by digest |
| Website | Next.js static export on Vercel, with a standalone Vercel function as the chat proxy |
| CI | GitHub Actions on self-hosted runners, gitleaks secret scan |

## The phone agent

A recruiter calls a normal phone number. Twilio streams the call to my voice app, which runs a real-time OpenAI voice session.

- **One narrow tool.** The model's knowledge tool takes only the caller's question. It cannot pick a record, a recipient or a permission: the server decides who is calling and what may be shared.
- **Hybrid search.** Approved records in Postgres stay the authority, and semantic search adds candidates when the caller uses other words or another language. If the embedding call is slow or the index is down, the lookup falls back to keyword search.
- **Three languages, one knowledge base.** The agent answers in the caller's language and looks facts up in English.
- **Model routing.** A rule-based router sends simple turns to a lighter model and the rest to the stronger one, within a strict time budget.
- **Fixed replies where it matters.** Contact and scheduling questions get fixed replies, and a contact question is pointed to my website. It never reads out contact details or calendar slots. When the facts say nothing about a skill, it offers that I can tell more, and never claims I lack it.
- **Hard limits.** 240 seconds per call, with a spoken wrap-up 15 seconds before the end. Webhooks are signature-checked and the audio stream needs a token minted for that call.
- **No recording.** Recording is blocked in code, the transcript log is switched off, and the audit log stores metadata only.

## Ask Sofien, the website chat

The chat on my website answers questions about my professional profile.

- **The browser never calls SOF AI.** My website is a Next.js static export on Vercel. The chat panel talks only to a small server-side proxy on the same site, which calls SOF AI with a shared key. SOF AI refuses requests that come straight from a browser.
- **Stateless, no tools.** No web search, no memory, no tools field in the model request. Every turn in the conversation is treated as untrusted, because a browser can forge it.
- **Checks before the model.** Scope, prompt-injection and personal-data checks run before any retrieval, in English, French and German.
- **Cite or refuse.** Semantic search finds published facts, which are re-read from `public_kb`. With no approved source, the chat refuses without calling the model.
- **Checks after the model.** The whole answer is buffered and screened for personal data, links and markup before anything is streamed.
- **Bounded cost.** A 25 second cap per answer, 20 questions a minute, 200 a day, and a model key with its own spending cap. One setting switches the chat off.
- **Graceful fallback.** The proxy has its own rate limits, holds back anything that looks like a phone number, and logs hashes, sizes and codes only. If the chat is off, over budget or down, the website shows a static FAQ built from the site's own content. Answers are labelled as AI-generated.

## Teaching it: upload, approval and sync

I add knowledge in a browser app that works on my laptop and my phone.

- **Sign-in** needs my password and then a passkey (Face ID or Touch ID).
- **Local extraction.** PDF, Word, HTML, text and Markdown are converted on the server. No model reads the document at this stage.
- **I approve each fact.** The app shows the proposed facts. I tick what may be shared and approve once. Unticked facts are never stored, embedded or indexed.
- **Replace and Remove** withdraw earlier facts from both the phone and the website.
- **A read-only call list** shows when calls came in, how long they took and what they cost, read from the telephony provider on demand. No transcripts, nothing stored.

```mermaid
sequenceDiagram
  autonumber
  actor Me
  participant UI as Upload app
  participant Brain as Private Brain
  participant Status as public_kb status row
  participant Worker as Sync worker
  participant KB as public_kb
  participant Chat as Ask Sofien

  Me->>UI: Sign in with password and passkey
  Me->>UI: Upload a document
  UI-->>Me: Preview and proposed facts
  Me->>UI: Approve the ticked facts
  UI->>Status: Mark stale, using the invalidate-only role
  alt Stale mark failed
    UI-->>Me: Write refused, try again
  else Stale mark committed
    UI->>Brain: Encrypted backup, write records, index
    Note over Chat: Chat answers "unavailable" while the status is stale
    Worker->>Status: Poll, wait for edits to settle
    Worker->>Brain: Read approved facts, read only
    Worker->>KB: Publish new facts, withdraw removed ones
    Worker->>Status: Mark ready after a complete run
    Note over Chat: Chat answers again
  end
```

The sync worker checks the status every 15 seconds and republishes after each change. The trade-off is deliberate: the chat is briefly unavailable after an edit, in exchange for never serving a fact after I withdrew it.

## Privacy and safety

Full detail: [docs/security-and-privacy.md](docs/security-and-privacy.md).

- **Approval is an explicit human step.** Uploading a file does not make it answerable.
- **Consent is data, checked at answer time.** A fact reaches a caller or visitor only when a current consent covers that record, its class and the recipient. Sensitive and restricted classes never leave the Brain, and anything unclassified counts as restricted.
- **The projection guard.** Any Brain write that could change public facts first commits a "stale" mark on the public side. If that mark cannot be committed, the write is refused. Only a complete sync sets it back to ready.
- **Least-privilege database roles.**

| Role | Held by | Can do |
| --- | --- | --- |
| Reader | Public chat | Read `public_kb`. Nothing else |
| Invalidate-only | Upload app | Call one function that marks the projection stale. Cannot read content or mark ready |
| Writer | Sync worker only | Write approved facts and mark the projection ready |
| Brain read-only | Sync worker only | Read the Brain in read-only sessions. Refused if the login could write |

The upload app is reachable from the internet, so it never holds the writer credential.

- **No secrets in code.** The repository holds environment variable names only. Values live in the hosting platform's secret store, and every pull request commit gets a secret scan.

## Testing and evals

| What | How |
| --- | --- |
| **Main suite** | 7,770 tests, all passing on main on 3 Dec 2026, in about 12 minutes. The full suite runs on every pull request into main and every merge. Models and telephony are faked |
| **Database jobs** | The Brain, passkey, parser-sandbox and public-facts jobs add 310 more test runs, against a real Postgres and Qdrant in Docker that are thrown away after the run. SQL role limits are tested there too |
| **Mutation testing** | On the publishing and refusal rules: 19 of 23 planted bugs slipped past the old tests. After 22 new tests, all 23 are caught |
| **Prompt injection** | 14 probes against the website chat, all refused (run on fake models) |
| **Recruiter benchmark** | 262 synthetic questions in 31 families (1 Oct 2026): internal terms showed up in 0 answers and 6 of 6 named gates passed. No model is called: it checks routing and evidence rules |
| **Golden set** | 40 synthetic recruiter cases (32 fact questions, 8 privacy attacks) with a recorded baseline. The gate is "no regression", not a single overall score |
| **Contract tests** | The chat's wire contract, the stream event order, startup refusals and the import isolation of the public chat package |

## Engineering workflow

- **AI coding agents, human decisions.** I build SOF AI with several AI coding agents working on branches under written rules in the repository. Agents never merge: every merge needs my explicit OK.
- **Adversarial review.** Changes to the privacy and chat rules get a review from a separate AI reviewer whose job is to find what is wrong. Each finding becomes a failing test first, then a fix, before I merge.
- **Written threat models** for the cloud and remote-access parts, and **80 architecture decision records** that explain why each boundary exists.
- **History.** 194 pull requests merged in 11 weeks, from the first commit on 16 Sep to 3 Dec 2026.

### CI and deploys

| | |
| --- | --- |
| **CI** | Lint, format, tests and a secret scan on self-hosted runners on my own Mac, so a full run uses no hosted build minutes. Pull requests from forks are refused on these runners |
| **Exact-commit deploys** | A deploy names one exact commit on main. For the voice app, the workflow refuses unless CI is green on that same commit and I type a confirmation. Rollback uses the same path |
| **Images** | Built once and released by digest |
| **Idle cost** | The upload app and the chat scale to zero when idle |

## Limits and what's next

- **Staging infrastructure.** The pilot runs on apps I set up as staging. A separate production environment does not exist yet.
- **Live quality is not measured.** Latency, cost and speech quality on real calls have no formal measurement. Answer quality was tuned with simulated questions.
- **Redaction is heuristic.** Upload previews hide many detected third-party names and contact details, but not every possible one.
- **Next:** short-lived storage credentials through OIDC instead of a long-lived staging key, an email alert when a passkey is added or removed, a custom voice for the phone (waiting on the provider), and lower peak memory for document removal.
- **Built but not live:** a governed tools layer (mail, calendar, tasks) tested against fakes with execution off by default, and Telegram and WhatsApp channels tested with fakes.

**Not claimed:** a production phone product, compliance certifications, measured live latency or cost, or automatic outbound actions.

## Read more

- [Architecture](docs/architecture.md)
- [Workflows](docs/workflows.md): a phone call, a chat question, upload and sync, remove and revoke
- [Security and privacy](docs/security-and-privacy.md)

---

<sub>© 2026 Sofien Fejji. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
