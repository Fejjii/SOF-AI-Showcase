# Architecture

This page explains each component of SOF AI and how the parts connect. For step-by-step flows see [workflows.md](workflows.md). For the privacy boundary see [security-and-privacy.md](security-and-privacy.md).

**Status: live pilot.** The chat on my website and the phone line use these apps today. They run on infrastructure I set up as staging: there is no separate production environment yet.

## Design principles

1. **Answer only from approved records.** No approved source means a refusal.
2. **Fail closed.** A missing setting, an unreachable store or an unclear permission stops the request.
3. **Separate what is public from what is private** at the level of databases, credentials and processes, not just in application code.
4. **One job per app.** Each deployed app holds only the secrets its job needs.
5. **Postgres is the truth. The vector index only suggests.** Every search hit is re-read from Postgres before it is used.

## Component map

```mermaid
flowchart LR
  subgraph edge["Entry points"]
    tel["Twilio telephony"]
    site["Portfolio website and widget"]
    browser["My browser"]
  end

  subgraph apps["Fly.io apps"]
    phone["Phone agent"]
    chat["Ask Sofien"]
    upload["Upload and admin UI"]
    sync["Sync worker"]
  end

  subgraph priv["Private side"]
    brain[("Brain: Neon Postgres")]
    qpriv[("Qdrant private collection")]
    obj[("S3 encrypted objects")]
  end

  subgraph pub["Public side"]
    pkb[("public_kb: Neon Postgres")]
    qpub[("Qdrant public collection")]
  end

  models["OpenAI models"]

  tel --> phone
  site --> chat
  browser --> upload

  phone --> brain
  phone --> qpriv
  upload --> brain
  upload --> qpriv
  upload --> obj
  upload -.->|"stale mark only"| pkb
  sync --> brain
  sync --> pkb
  sync --> qpub
  chat --> pkb
  chat --> qpub

  phone --> models
  chat --> models
  sync --> models
```

## Components

### Phone agent

A public HTTP and WebSocket host in front of the voice runtime.

| Aspect | Detail |
| --- | --- |
| Inbound | A signed webhook from the telephony provider, then a media stream for audio |
| Authentication | Webhook signature bound to the configured public address. A per-call stream token. Replay protection. |
| Arming | The host can boot healthy but unarmed. An unarmed host does not take calls. Arming is a separate action that I take. |
| Conversation | A realtime voice model handles speech in and speech out |
| Knowledge | One server-side tool. Its only argument is the question text. |
| Answer model | A text model turns permitted facts into a short spoken answer. A cheaper model handles simple turns when routing is confident, within a strict time budget. Otherwise the stronger model answers. |
| Limits | Four-minute call cap, with a spoken wrap-up 15 seconds before the end. No recording. No outbound calls. No tool execution from caller speech. |

**The knowledge tool.** The model cannot pass a record id, a recipient, a purpose or a consent. Those values are bound by the server session. The tool returns one of four results: found, not found, denied or unavailable. Only "found" carries evidence, at most eight current passages. Permission is checked for both the caller and the model provider before any fact leaves the service.

```text
# Illustrative pseudo-code, not product source
lookup(question):
    candidates = search_index(question)          # proposals only
    records    = read_current_from_postgres(candidates)
    permitted  = [r for r in records
                  if consent_covers(r, caller) and consent_covers(r, provider)]
    return found(permitted[:8]) if permitted else not_found()
```

**Retrieval.** Canonical records come from Postgres. Qdrant supplies candidates using semantic embeddings. If the embedding call is slow, the lookup falls back to lexical retrieval so it still fits the tool's time budget.

### The private Brain

| Store | Role |
| --- | --- |
| Neon Postgres | Canonical records, versions, provenance, consents, approvals and audit rows |
| Qdrant | Search index. Rebuildable from Postgres. |
| S3 | Encrypted original uploads and encrypted before/after backups |

A single record envelope is shared by all record types. Each record has one privacy class, and the effective class can only become stricter. My approval is a separate step from admission: only governed admission makes a record active.

Writes follow one order: encrypted backup, Postgres write, encrypted backup, then index sync from an outbox. A failed index sync leaves the record admitted with search pending. Retrying repairs the index without admitting twice.

### Ask Sofien (public chat)

A small stateless HTTP service with one chat route and one health route.

| Aspect | Detail |
| --- | --- |
| Caller | The website's server-side proxy, using a shared key. Requests that carry a browser origin are refused. |
| Response | Server-sent events: a meta event, keep-alive pings, answer chunks, citations, and exactly one done event |
| Knowledge | `public_kb` and the public Qdrant collection only |
| Model | One text model call with a fixed prompt and numbered sources. No tools field exists in the request. |
| Limits | Four concurrent streams, a per-minute rate limit, a daily budget, a 25 second cap per answer |
| Kill switch | One setting turns every chat request into a "disabled" response |
| Logs | Route, status, sizes, codes and timing. Never message text, keys or session ids. |

**Isolation.** The chat package does not import any private runtime module. A test checks the import graph in a fresh interpreter. At startup the service refuses to run if any private Brain setting is present, even an empty one, or if its collection name looks like a private one.

**The answer path.**

```mermaid
flowchart TD
  q["Visitor question"] --> pre{"Pre-checks"}
  pre -->|"unsafe, injection, personal data, off topic"| refuse["Refusal with a code"]
  pre -->|"contact or scheduling"| fixed["Fixed reply, no model call"]
  pre -->|"in scope"| ready{"Projection ready?"}
  ready -->|"no"| unavailable["Unavailable"]
  ready -->|"yes"| search["Semantic search"]
  search --> reread["Re-read published rows from public_kb"]
  reread --> any{"Any approved source?"}
  any -->|"no"| nosource["Refusal: no source"]
  any -->|"yes"| model["Model call with numbered sources"]
  model --> post{"Post-checks on buffered output"}
  post -->|"fails"| refuse
  post -->|"passes"| answer["Answer with citations"]
```

The projection generation is read before retrieval and again after the model call. If it changed in between, the answer is dropped, so a fact withdrawn mid-request is not served.

### Upload and admin UI

A browser app that fronts the existing governed intake path.

| Aspect | Detail |
| --- | --- |
| Sign-in | Password checked against a scrypt hash, then a user-verified passkey. A password alone opens only a short pending session that can do nothing but the passkey step. |
| Session safety | Secure, HttpOnly, SameSite Strict cookies. Exact-origin checks, CSRF tokens and single-use command nonces on every change. Lockout after repeated wrong passwords. |
| Inputs | PDF, DOCX, HTML, text and Markdown. Size and resource limits apply. Scanned or encrypted PDFs are rejected. Chat and email exports can be imported, but message content never reaches the website. |
| Parsing | Local conversion only. No OCR service and no model call. |
| Review | Extracted text and proposed facts, with detected third-party names and contact details redacted |
| Approval | Bound to the exact preview. An edited or stale preview is rejected. |
| Writes | Off by default. Enabled only when two separate switches are both on. |
| Call list | A read-only page with the time, duration and cost of recent calls, read from the telephony provider on demand. No transcripts, nothing stored. |
| Hosting | Scales to zero when idle |

### Sync worker

An internal process with no HTTP service and no public address.

- Polls one status row in `public_kb`.
- When the row is stale, waits briefly for a burst of edits to settle, then runs one sync for the whole burst.
- Reads approved facts from the Brain in read-only sessions.
- Publishes new and changed facts, withdraws removed ones, and updates the public index.
- Marks the projection ready only after a complete run.
- Refreshes on a timer as well, so expired consents are withdrawn even when nothing was written.
- Any failure leaves the chat blocked. The worker retries with capped backoff and exits after repeated failures so the restart is visible.

It is its own app because platform secrets are app-wide. The public chat must never see the writer credential, and the internet-facing upload UI must never hold it either.

### Portfolio website and widget

The website is a separate project: a Next.js static export hosted on Vercel. The chat lives in a panel on the site, with an inline view and a full view.

| Aspect | Detail |
| --- | --- |
| Proxy | A standalone Vercel function on the same site. The browser calls only this function. It calls Ask Sofien with the shared key, which stays in server-side environment variables, and relays the stream. |
| Limits | Its own per-visitor rate limits and daily budget, as a first line. The hard ceiling is Ask Sofien's own caps and the model key's spending cap. |
| Output | Answers are rendered as plain text and labelled as AI-generated. Anything that looks like a phone number is held back. Upstream error text is never relayed. |
| Logs | Hashes, sizes and status codes. Never question text or raw IP addresses. |
| Fallback | A kill switch on the website, and a static FAQ that quotes only the site's own content whenever Ask Sofien is off, over budget or down. |

### Models

| Use | Model type |
| --- | --- |
| Phone conversation | Realtime voice model |
| Phone answers | Text model, with a cheaper routed option for simple turns |
| Public chat answers | Text model, called without stored state |
| Search | Embedding model at 256 dimensions, the same for both collections |

API keys stay server-side. The public chat has its own key with its own spending cap.

## The two data sides

```mermaid
flowchart LR
  subgraph private["Private side"]
    direction TB
    rec["All records, every privacy class"]
    cons["Consents and approvals"]
    orig["Encrypted originals and backups"]
  end

  subgraph gate["Projection"]
    direction TB
    sel["Select facts covered by current consent"]
    guard["Public text guard"]
  end

  subgraph public["Public side"]
    direction TB
    doc["Published facts"]
    status["Status row: ready or stale"]
  end

  private --> sel --> guard --> public
```

Selection rules, in short:

- The fact is active and has provenance.
- A current consent for the recruiter audience covers the record and its class.
- The class is not sensitive or restricted.
- There is no unresolved conflict and no "do not say" tag.
- The text passes a public text guard that keeps contact details, identifiers, links and secrets out.
- Start availability is published only when I confirmed it. Calendar slots are never published.

The website never shows more than the phone agent may say.

## Deployment shape

| App | Reachable from the internet | Holds |
| --- | --- | --- |
| Phone agent | Yes | Brain read access, private index access, model keys, telephony credentials |
| Ask Sofien | Yes, behind a shared key | Public reader, public index read key, its own model key |
| Upload and admin UI | Yes, behind password and passkey | Brain write access, object storage, invalidate-only public role |
| Sync worker | No | Brain read-only login, public writer, public index write key |

Images are built once and released by digest. A deploy names one exact reviewed commit.
