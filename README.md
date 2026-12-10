# SOF AI

An AI assistant for recruiters that answers by phone and website chat using only facts Sofien has approved.

![Original showcase banner](screenshots/00-banner.png)

[Try the chat](https://www.sofienfejji.com/ask/#ask) · [Find the phone number](https://www.sofienfejji.com/contact/#contact)

## What it is

SOF AI answers questions about Sofien Fejji’s work through a real-time phone agent and a chat on his portfolio site. Both channels use facts he uploaded and approved and can answer in English, French or German.

## The problem

Recruiters need quick, reliable answers when Sofien is unavailable. A guess about his career could mislead them, so SOF AI says when it has no approved fact to answer with.

## Key features

| Feature | What it does |
| --- | --- |
| Real-time phone agent | Speaks English, French and German. Its knowledge tool takes only the caller’s question, and the server controls what can be shared. |
| Website chat | Searches published facts and answers from numbered sources. If no published fact matches, it declines without calling the model. |
| Document upload and approval | Converts PDF and Word documents locally and previews the extracted facts for Sofien to approve. |
| Hybrid phone search | Combines approved-record retrieval with semantic matches and falls back to keyword search if the index is unavailable. |
| Publishing and withdrawal | A sync worker publishes approved facts to a separate store. The chat stays blocked after removals or consent changes until a full sync completes. |

## Results / highlights

- **8,655 automated tests passed on main.** Focused suites passed 204 Brain and database tests, 68 passkey tests, 44 parser sandbox tests and 24 public-facts tests. Some tests also appear in the main suite.
- **2 live channels and 3 answer languages.** The phone and website share one approval process. The simulated phone set included 20 English, 8 French and 8 German questions. All lookups use the English knowledge base.
- **256-dimensional semantic search.** In the site’s comparison, 64 dimensions ranked a certification first for a question about languages. At 256 dimensions, all five languages ranked first.
- **4-minute cap per call and 200 questions per day on the chat.** The provider’s spending cap is the hard limit.
- **262 synthetic questions across 31 families.** Internal terms appeared in 0 answers and 6 of 6 gates passed. The benchmark exercises routing and evidence rules without a model call.
- **14 website prompt-injection probes were refused** in tests with fake models.

## How it works

### Add and publish facts

1. **Upload.** Sofien adds a document in the upload app.
2. **Preview.** The app shows the facts it extracted.
3. **Approve.** Sofien selects the facts that can be shared and approves them.
4. **Brain.** Approved facts enter the knowledge base.
5. **Publish.** A worker syncs them to the website's own store.

### Take a call

1. **Caller asks.** A recruiter calls a normal phone number.
2. **Voice session.** A real-time voice model listens and speaks.
3. **Lookup.** The knowledge tool looks up approved facts related to the question.
4. **Answer.** The agent replies in the caller’s language and says when it has no matching fact.

When the lookup shares a fact with a caller, it writes an audit line with metadata only.

### Answer on the website

1. **Visitor asks.** A visitor asks a question in the portfolio chat.
2. **Checks.** The chat checks for prompt injection, personal data and scope.
3. **Search.** The chat searches the published facts by meaning.
4. **Answer.** The model uses only numbered sources.
5. **Checks again.** Links and personal data are screened before anything is shown.

If no published fact matches, the chat says so and the model is never called.

## Architecture

```mermaid
flowchart LR
  subgraph group0["Phone"]
    recruiter["Recruiter<br/>Phone call"]
    twilio["Twilio<br/>Phone line<br/>Signed webhooks"]
    voice["Voice app<br/>Fly.io<br/>4-minute call cap"]
    realtime["Voice model<br/>OpenAI live voice<br/>Caller's language"]
    lookup["Knowledge lookup<br/>Question in,<br/>approved facts out"]
    audit[("Audit log<br/>Metadata only")]
  end
  subgraph group1["Knowledge base"]
    upload["Upload app<br/>Password + passkey"]
    preview["Preview<br/>I review and approve"]
    brain[("Brain<br/>Knowledge base<br/>Postgres, Qdrant, S3")]
    embed["Embeddings<br/>text-embedding-3-small<br/>256 dimensions"]
    sync["Sync worker<br/>Republishes after<br/>every change"]
    publickb[("Public facts<br/>Separate Postgres,<br/>own Qdrant collection")]
  end
  subgraph group2["Website"]
    visitor["Site visitor<br/>Chat on this site"]
    proxy["Website proxy<br/>Vercel<br/>Rate limits, FAQ fallback"]
    ask["Ask Sofien<br/>Fly.io<br/>Checks before and after"]
    chatmodel["Chat model<br/>OpenAI<br/>Sources only"]
  end

  recruiter --> twilio
  twilio --> voice
  voice --> realtime
  realtime -->|"asks"| lookup
  lookup -->|"hybrid search"| brain
  lookup -->|"logs"| audit
  upload --> preview
  preview -->|"approved"| brain
  brain -->|"indexes"| embed
  brain -->|"marks stale"| sync
  sync -->|"publishes"| publickb
  visitor --> proxy
  proxy --> ask
  ask -->|"semantic search"| publickb
  ask -->|"sources"| chatmodel
```

- **Phone.** Twilio streams calls to the Fly.io voice app, which runs an OpenAI real-time voice session. The knowledge lookup searches the Brain and logs metadata when it shares a fact.
- **Knowledge base.** Postgres holds facts, data classes and consent. Qdrant holds the semantic index built with OpenAI embeddings. S3 holds source files and backups.
- **Approval and sync.** The upload app previews extracted facts for approval. The sync worker republishes approved facts to a separate Postgres database and Qdrant collection after changes.
- **Website.** The Vercel proxy applies rate limits and offers an FAQ fallback. Ask Sofien searches the public facts and supplies sources to the chat model. If semantic search is unavailable, the chat declines to answer.

## Security and human control

- The upload app requires a password and a passkey. Sofien explicitly approves each fact that can be shared.
- Sensitive facts stay private, and unclassified data is treated as restricted. Each app has a least-privilege database role. The public chat uses separate credentials and refuses to start if given a Brain credential.
- After a removal or consent change, the website chat stays blocked until a full re-sync completes.
- The website chat checks for prompt injection, personal data and scope before the model call. It screens links and personal data before displaying the answer.
- Twilio webhooks are signature-checked, and the audio stream uses a per-call token. Caller numbers are kept as keyed hashes. Recording is blocked, transcript logging is off, and the audit log stores metadata only.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Voice and AI | OpenAI live voice sessions, OpenAI Responses API, text-embedding-3-small, Twilio |
| Backend | Python, pytest, Docker |
| Data | Neon Postgres, Qdrant Cloud, AWS S3 |
| Deploy | Fly.io, Vercel, GitHub Actions (self-hosted runners) |

## Status / honest scope

SOF AI is a live pilot in active development. Recruiters can call or use the website chat. Telegram and WhatsApp are in development. The phone language results come from simulated questions. The source code is private.

## About

A personal project designed, built and run end to end by [Sofien Fejji](https://sofienfejji.com).
