# SOF AI

**A digital representative that only speaks from what its owner has approved.**

SOF AI answers recruiters on the phone and visitors on a portfolio website, on behalf of one person. Every answer comes from facts that person uploaded, reviewed and approved. When no approved fact covers a question, it says so instead of guessing.

> **Status: staging, not production.** The phone agent, the public chat, the upload UI and the sync worker run in a staging environment. There is no production deployment yet.
>
> **The source code is private.** This repository is documentation only. See [NOTICE.md](NOTICE.md).

| | |
| --- | --- |
| **Language** | Python 3.12 |
| **Hosting** | Fly.io (four separate staging apps) |
| **Data** | Neon Postgres, Qdrant, S3 object storage |
| **Models** | OpenAI (realtime voice, text, embeddings) |
| **Telephony** | Twilio |
| **Deeper docs** | [Architecture](docs/architecture.md) · [Workflows](docs/workflows.md) · [Security and privacy](docs/security-and-privacy.md) |

## Contents

1. [Vision and intent](#vision-and-intent)
2. [Main features](#main-features)
3. [System architecture](#system-architecture)
4. [Workflows](#workflows)
5. [Data and privacy design](#data-and-privacy-design)
6. [Multilingual support](#multilingual-support)
7. [Engineering practices](#engineering-practices)
8. [Tech stack](#tech-stack)
9. [Status and roadmap](#status-and-roadmap)

## Vision and intent

**The problem.** Most assistants sound confident while inventing a biography, and they can leak whatever was once pasted into a thread. That is unacceptable for a system that speaks for a real person to recruiters.

**What SOF AI is.** A personal AI system for one owner (the "operator"). It keeps a private knowledge store, the Brain, and exposes carefully limited views of it through a phone line and a website chat.

**The rules it is built on.**

- Answers come only from approved records. No approved source means a refusal, not a guess.
- Approval is an explicit human step. Uploading a file does not make it answerable.
- The public side reads a separate copy of approved facts. It has no credentials for the private store.
- When a check cannot be completed, the system refuses (fail closed).

**Who it is for.** The operator, who wants calls and questions handled when unavailable. Recruiters and website visitors, who get quick, sourced answers about the operator's professional profile.

## Main features

### Phone agent

Answers inbound calls for the operator. A realtime voice model holds the conversation and looks facts up through a single server-side knowledge tool.

- Introduces itself as a digital representation of the operator.
- Speaks in short plain sentences and uses only returned facts.
- Replies in the caller's language.
- Gives fixed replies for contact and scheduling questions. It never reads out contact details or calendar slots.
- Calls on staging are capped at four minutes, with a spoken wrap-up shortly before the cap.
- No audio recording. No outbound calls. Caller speech cannot grant permissions or trigger tools.

### The private Brain

The system of record for everything the operator has approved.

- Postgres holds the canonical records, with versions, provenance and consent references.
- Qdrant is a search index that only proposes candidates. It can be rebuilt from Postgres.
- Object storage holds encrypted originals and before/after backups of every write.
- Every record carries a privacy class. Unlabelled data is treated as restricted.

### Ask Sofien (public chat)

A chat on the portfolio website that answers questions about the operator's public professional profile.

- Stateless, with no tools, no web search and no memory.
- Cite or refuse: an answer without a public source is never sent.
- Checks run before retrieval and again on the model output before anything is streamed.
- A 25 second cap on every answer, per-minute and daily request limits, and a kill switch.
- If the chat is off or failing, the website falls back to a static FAQ.

### Upload and admin UI

A browser app, usable from laptop and phone, where the operator adds and removes knowledge.

- Sign-in needs a password and then a passkey (Face ID or Touch ID).
- Accepts PDF, DOCX, HTML, text, Markdown, and chat or email export files.
- Shows the extracted text and proposed facts. Detected third-party names and contact details are redacted in previews.
- The operator approves an exact set of checked facts, then applies it. Unchecked facts are never stored, embedded or indexed.
- Replace and Remove withdraw earlier facts from both the phone and the website.

### Portfolio widget

The chat widget on the portfolio website is the visitor's entry point to Ask Sofien. The browser never calls SOF AI directly. The website's own server-side proxy forwards the question with a shared key, and SOF AI refuses requests that come straight from a browser.

The widget and proxy live in a separate website repository. *TODO: confirm widget UI details against that repository.*

## System architecture

```mermaid
flowchart TB
  subgraph people["People"]
    caller["Caller (recruiter)"]
    visitor["Website visitor"]
    operator["Operator"]
  end

  subgraph web["Portfolio website"]
    widget["Chat widget"]
    proxy["Server-side proxy"]
    faq["Static FAQ fallback"]
  end

  subgraph fly["Fly.io staging apps"]
    phone["Phone agent"]
    chat["Ask Sofien public chat"]
    upload["Upload and admin UI"]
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
  operator --> upload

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

Key points:

- **Two data sides.** The public chat can reach only `public_kb` and the public Qdrant collection. It refuses to start if any private Brain setting is present in its environment.
- **One direction of flow.** Approved facts move from the private Brain to `public_kb` through the sync worker. Nothing flows back.
- **Separate apps, separate secrets.** Each Fly.io app holds only the credentials its job needs. The sync worker has no public address at all.

More detail: [docs/architecture.md](docs/architecture.md).

## Workflows

Each workflow is described step by step in [docs/workflows.md](docs/workflows.md).

### (a) An inbound phone call

```mermaid
sequenceDiagram
  autonumber
  actor Caller
  participant Tel as Twilio
  participant Phone as Phone agent
  participant Voice as Realtime voice model
  participant Tool as Knowledge tool
  participant Brain as Private Brain
  participant Text as Text model

  Caller->>Tel: Dials the line
  Tel->>Phone: Signed webhook
  Phone->>Phone: Verify signature, reject replays
  Phone-->>Tel: Connect a media stream
  Tel->>Phone: Audio stream with a per-call token
  Phone->>Voice: Start session
  Voice-->>Caller: Greeting and AI disclosure
  loop Each question
    Caller->>Voice: Asks in their language
    Voice->>Tool: Lookup, question written in English
    Tool->>Brain: Search and read current records
    Brain-->>Tool: Candidate facts
    Tool->>Tool: Check consent for caller and model provider
    Tool-->>Text: Permitted facts only
    Text-->>Voice: Short grounded answer
    Voice-->>Caller: Spoken reply in the caller's language
  end
  Phone->>Voice: Wrap-up shortly before the time cap
  Voice-->>Caller: Goodbye
  Phone->>Tel: Close the stream
```

### (b) A visitor question in Ask Sofien

```mermaid
sequenceDiagram
  autonumber
  actor Visitor
  participant Widget as Chat widget
  participant Proxy as Website proxy
  participant Chat as Ask Sofien
  participant Index as Public index
  participant KB as public_kb
  participant Model as Text model

  Visitor->>Widget: Types a question
  Widget->>Proxy: Question
  Proxy->>Chat: Request with shared key
  Chat->>Chat: Admission checks and rate limits
  Chat-->>Proxy: Stream opens, 25 second cap starts
  Chat->>Chat: Scope gate and safety pre-checks
  alt Refused by pre-checks
    Chat-->>Proxy: Refusal with a reason code
  else In scope
    Chat->>Index: Semantic search
    Index-->>Chat: Candidate ids
    Chat->>KB: Re-read published rows
    KB-->>Chat: Approved text
    alt No approved source
      Chat-->>Proxy: Refusal, no model call
    else Sources found
      Chat->>Model: Fixed prompt and numbered sources
      Model-->>Chat: Draft answer, buffered
      Chat->>Chat: Post-checks on the draft
      Chat-->>Proxy: Answer, citations, done
    end
  end
  Proxy-->>Widget: Streamed result
  Widget-->>Visitor: Answer or refusal
  Note over Proxy,Chat: At the cap the model call is aborted and the stream ends with an error
  Note over Widget,Proxy: If the chat is off or failing the site shows a static FAQ
```

### (c) Upload, approval, projection and sync

```mermaid
sequenceDiagram
  autonumber
  actor Operator
  participant UI as Upload UI
  participant Brain as Private Brain
  participant Status as public_kb status row
  participant Worker as Sync worker
  participant KB as public_kb
  participant Chat as Ask Sofien

  Operator->>UI: Sign in with password and passkey
  Operator->>UI: Upload a document
  UI-->>Operator: Redacted preview and proposed facts
  Operator->>UI: Approve the checked facts, then apply
  UI->>Status: Mark stale, using the invalidate-only role
  alt Stale mark failed
    UI-->>Operator: Write refused, try again
  else Stale mark committed
    UI->>Brain: Encrypted backup, write records, index
    Note over Chat: Chat answers unavailable while the status is stale
    Worker->>Status: Poll, wait for edits to settle
    Worker->>Brain: Read approved facts, read only
    Worker->>KB: Publish new facts, withdraw removed ones
    Worker->>Status: Mark ready after a complete run
    Note over Chat: Chat answers again
  end
  Operator->>UI: Remove a document or revoke a consent
  UI->>Status: Mark stale before the Brain write
  UI->>Brain: Remove or revoke
  Worker->>KB: Withdraw rows first, then delete vectors
  Worker->>Status: Mark ready
```

## Data and privacy design

Full detail: [docs/security-and-privacy.md](docs/security-and-privacy.md).

**Private and public are separate stores.** The private Brain holds everything. `public_kb` is a delivery copy that holds approved facts only. The public chat has credentials for the copy and nothing else.

**Consent is data, checked at answer time.** Records carry scoped consent references. A fact reaches a caller or visitor only when a current consent covers that record, its class and the recipient. Revoking a consent stops the answer. Sensitive and restricted classes never leave the Brain.

**The projection guard.** Any Brain write that could change public facts must first commit a "stale" mark on the public side. If that mark cannot be committed, the write is refused. While stale, the public chat answers "unavailable" instead of serving facts that may have been removed. Only a complete sync sets it back to ready.

**Least-privilege database roles.**

| Role | Held by | Can do |
| --- | --- | --- |
| Reader | Public chat | Read `public_kb`. Nothing else. |
| Invalidate-only | Upload UI and operator tools | Call one function that marks the projection stale. Cannot read content. Cannot mark ready. |
| Writer | Sync worker only | Write approved facts and mark the projection ready. |
| Brain read-only | Sync worker only | Read the private Brain in read-only sessions. Refused if the login could write. |

The upload UI is reachable from the internet, so it never holds the writer credential.

**No secrets in code.** The repository holds environment variable names only. Values live in the hosting platform's secret store. A secret scan runs in CI, and logs record codes and counts, never message text or keys.

**Honest limits.** Preview redaction is heuristic, not perfect anonymisation. Removal covers stored files, records, backups and vectors, with documented waiting periods for provider-side history.

## Multilingual support

- **Ask Sofien** accepts questions in English, French and German. The scope gate and the personal-data checks cover all three languages, and the answer follows the visitor's language. Contact questions get a fixed reply in the matching language.
- **The phone agent** replies in the caller's language. Facts are stored in English, so the agent writes its lookup question in English and translates the answer. Fixed replies are translated faithfully, with nothing added or removed.
- Offline text probes for the conversational path cover English, German, French and Arabic. Live speech quality per language has not been measured.

## Engineering practices

| Practice | How it is done |
| --- | --- |
| **Unit tests** | About 4,500 deterministic test functions across roughly 380 test files. Tests never call networks, models or live services. |
| **Contract tests** | The chat's wire contract, the stream event order, startup refusals and the import-isolation of the public package are tested. SQL role limits run against a disposable Postgres in CI. |
| **Evals** | Named evaluation gates with no single overall score. A golden recruiter set of 40 synthetic cases (32 fact questions, 8 privacy attacks) with a recorded baseline. Prompt-injection probes for the public chat. Red-team scenario catalogues for voice and remote access. |
| **CI** | Lint, format, tests and a secret scan run on self-hosted runners. Staging and deploy workflows are manual-dispatch only. |
| **Staging first** | Every surface runs on staging before anything else. Deploy tooling refuses production targets. |
| **Exact-SHA deploys** | A deploy names one exact commit on the main branch with passing CI and releases an image pinned by digest. Rollback restores a saved exact artifact. |
| **Code review** | Work happens on branches. Nothing merges without review and the owner's explicit approval. Non-trivial changes link a short spec with named acceptance tests and a rollback plan. |
| **Decision records** | More than 80 architecture decision records explain why each boundary exists. |
| **Security review** | A written threat model, fail-closed defaults tested directly, and review findings fixed before merge. *TODO: confirm how the security review process should be described publicly.* |

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Python 3.12, type hints, standard library HTTP for the public chat |
| Lint and tests | Ruff, pytest |
| Hosting | Fly.io, Docker images pinned by digest |
| Canonical database | Neon Postgres (private Brain, and a separate public database for `public_kb`) |
| Vector search | Qdrant, separate private and public collections |
| Embeddings | OpenAI `text-embedding-3-small` at 256 dimensions |
| Voice | OpenAI realtime voice model (`gpt-live-1`) with a built-in voice |
| Text models | OpenAI: `gpt-6.1-sol` for phone answers with `gpt-4.1-mini` as the cheaper route, `gpt-6-luna` for the public chat |
| Telephony | Twilio webhooks and media streams |
| Object storage | AWS S3, application-level AES-256-GCM encryption |
| Operator sign-in | scrypt password hash plus WebAuthn passkeys |
| Document parsing | Local PDF and DOCX conversion (`pypdf`, `python-docx`), no OCR service |
| CI | GitHub Actions on self-hosted runners |
| Public website | Separate repository with a server-side proxy. *TODO: confirm its stack.* |

## Status and roadmap

**Today (staging).**

- Phone agent, Ask Sofien, upload UI and sync worker run on staging.
- Semantic search with real embeddings is in place for both the phone and the public chat.
- Call logging is off by default. Audio recording cannot be enabled.

**Open items, taken from the project's real backlog.**

- A production deployment. None exists yet.
- Live phone acceptance. The telephony account is still a trial account that only accepts calls from verified numbers.
- A custom voice for the phone agent. It waits on provider-side enablement, so the line uses a built-in voice.
- Replace the long-lived staging storage key with short-lived credentials through OIDC.
- An email alert when a passkey is enrolled or removed, required before production.
- Lower the peak memory of document removal.
- Finish operator acceptance of the authenticated remote-access host.
- A governed tools layer (mail, calendar, tasks) exists against fakes with execution off by default. It is not live.
- Telegram and WhatsApp messaging channels exist as code tested with fakes. They are not onboarded.

**Not claimed.** A production phone product, compliance certifications, measured live latency or cost, or automatic outbound actions.

---

Copyright (c) 2026 Sofien Fejji. All rights reserved. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
