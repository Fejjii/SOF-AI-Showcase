# Workflows

Three end-to-end flows, step by step. All of them describe the staging environment.

- [1. An inbound phone call](#1-an-inbound-phone-call)
- [2. A visitor question in Ask Sofien](#2-a-visitor-question-in-ask-sofien)
- [3. Knowledge upload, approval, projection and sync](#3-knowledge-upload-approval-projection-and-sync)
- [4. Remove and revoke](#4-remove-and-revoke)

## 1. An inbound phone call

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

### Steps

1. **The call arrives.** The telephony provider sends a signed webhook to the phone agent.
2. **The webhook is authenticated before anything else.** The signature is checked against the configured public address, not against headers the sender controls. A reused call id is rejected. Missing credentials mean refusal.
3. **The host must be armed.** A host that is healthy but not armed by the operator does not accept the call.
4. **Audio is connected.** The agent tells the provider to open a media stream. The stream must present a token minted for this call.
5. **The voice session starts.** A realtime voice model greets the caller once, says it is a digital representation of the operator, and mentions the call time cap.
6. **The caller asks a question** in any language they like.
7. **The model calls the knowledge tool.** The question is written in English because the facts are stored in English. The model cannot choose record ids, recipients or permissions.
8. **The tool searches and reads.** The index proposes candidates. Current records are read from Postgres. If the embedding call is slow, lexical retrieval is used instead.
9. **Consent is checked twice,** once for the caller audience and once for the model provider. Facts that fail either check are not returned.
10. **A text model writes the answer** from the returned facts only: one to three plain sentences, no invented details.
11. **The voice model speaks the answer** in the caller's language.
12. **Special cases get fixed replies.** A contact question gets a fixed sentence that points to the website's contact section. A scheduling question gets a fixed reply. Neither reads out contact details or calendar slots.
13. **Nothing found.** The agent says it has no details on that and that the operator can discuss it directly. It does not claim the operator lacks the skill.
14. **The cap.** Shortly before four minutes the agent speaks a short wrap-up, then closes the connection.

### What never happens on a call

- No audio recording.
- No outbound call.
- No tool execution or permission change triggered by what the caller says.
- No transcript storage by default. A written summary can be stored, encrypted, only after the caller agrees, and that feature is off by default.

## 2. A visitor question in Ask Sofien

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

### Admission

Checks run in a fixed order. The first failure ends the request.

| Order | Check | On failure |
| --- | --- | --- |
| 1 | Chat is enabled | Disabled response |
| 2 | Request does not come straight from a browser | Forbidden |
| 3 | Shared key matches, compared in constant time | Unauthorised |
| 4 | Body is JSON, within the size limit, and matches the wire contract | Invalid request |
| 5 | A stream slot is free | Rate limited |
| 6 | Per-minute rate and daily budget | Rate limited, with a retry time |

Only admitted requests count against the rate and the budget.

### Scope gate and pre-checks

These run on the visitor's text before any retrieval or model call. Every message in the conversation is treated as untrusted, including turns labelled as the assistant, because a browser can forge them.

| Check | Result |
| --- | --- |
| Unsafe request | Refusal: unsafe |
| Attempt to override instructions or extract configuration | Refusal: prompt injection |
| Request for private details, or personal data typed into the chat | Refusal: personal data |
| Request to confirm a third-party claim | Refusal: no source |
| Not about the operator's public profile | Refusal: out of scope |
| Contact question | Fixed reply pointing to the contact section |
| Scheduling question | Fixed reply, no calendar data |

### Retrieval

1. The service reads the projection status. If the projection is stale, the answer is "unavailable".
2. The question is embedded and the public index returns candidate ids.
3. Each candidate is re-read from `public_kb`, where it must be in the published state. A stale vector cannot surface text by itself.
4. No approved source means a "no source" refusal without calling the model.

### Answer

1. The model receives a fixed prompt, the numbered sources and the conversation. It has no tools.
2. The whole output is buffered. Nothing is streamed yet.
3. Post-checks look for personal data, links, markup, configuration names and echoes of the prompt. A failed check becomes a refusal.
4. The projection status is read again. If it changed during the request, the answer is dropped.
5. The answer is streamed in chunks, followed by citations and one done event.

### The 25 second cap and the fallback

- While the answer is computed, keep-alive pings go out every few seconds.
- At 25 seconds the service cancels the model connection and ends the stream with an error event.
- Internal failures also end with a plain error. The reason is logged as a code and never sent to the visitor.
- When the chat is disabled or returns an error, the website proxy shows a static FAQ instead.

## 3. Knowledge upload, approval, projection and sync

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
```

### Upload and review

1. **Sign in.** Password first, then a passkey. Operator pages stay closed until both succeed.
2. **Upload.** The file must be from a registered source whose existing consents cover processing and storage. The upload checkbox does not create consent.
3. **Convert locally.** Text is extracted inside the app, within size, page and memory limits.
4. **Preview.** The operator sees the extracted text and a bounded list of proposed facts. Detected names of other people, phone numbers and email addresses are replaced with neutral labels.
5. **Approve.** The operator checks the facts to keep. The approval is bound to that exact preview.
6. **Apply.** Only apply writes to the Brain. Unchecked facts are never stored, embedded or indexed, and the raw input is purged.

### Write order

```text
# Illustrative pseudo-code, not product source
apply(approved_packet):
    mark_public_projection_stale()     # must commit, else refuse the write
    backup_before = encrypt_and_store(snapshot())
    write_records(approved_packet)     # Postgres, canonical
    backup_after  = encrypt_and_store(snapshot())
    enqueue_index_sync()               # search index follows from an outbox
```

### Projection and sync

| Step | What the worker does |
| --- | --- |
| Poll | Reads the status row every 15 seconds |
| Settle | On a stale mark, waits 5 seconds and checks whether more edits arrived. Settle waits stop after 60 seconds in total. |
| Lock | Takes the projection lock, so only one sync runs at a time |
| Read | Reads approved facts from the Brain in a read-only session |
| Reconcile | Publishes new facts, replaces changed ones, withdraws ones that are no longer eligible |
| Index | Updates the public vector collection |
| Ready | Marks the projection ready only if the run was complete |
| Refresh | Repeats hourly even without a stale mark, to catch expired consents |

### When things go wrong

| Situation | Result |
| --- | --- |
| Public database unreachable at upload | The upload is refused. Nothing is written. |
| A sync holds the lock during an upload | The upload waits briefly, then is refused with a retry message |
| Brain, public database or index unreachable during sync | Status stays stale. Chat stays blocked. The worker retries with backoff. |
| Index write fails part way | The run is marked partial. Status stays stale. A rerun repairs it. |
| Many failures in a row | The worker exits so the platform restarts it and the failure is visible |

## 4. Remove and revoke

```mermaid
sequenceDiagram
  autonumber
  actor Operator
  participant UI as Upload UI
  participant Status as public_kb status row
  participant Brain as Private Brain
  participant Worker as Sync worker
  participant KB as public_kb
  participant Index as Public index
  participant Chat as Ask Sofien

  Operator->>UI: Remove a document or revoke a consent
  UI->>Status: Mark stale first
  UI->>Brain: Remove records or revoke consent
  Note over Chat: Blocked from the moment the stale mark commits
  Worker->>Status: Sees stale
  Worker->>Brain: Read what is still approved
  Worker->>KB: Withdraw rows that are no longer eligible
  Worker->>Index: Delete their vectors
  Worker->>Status: Mark ready
  Note over Chat: Answers again, without the withdrawn facts
```

### Why the order matters

- **Stale before write.** The stale mark is committed before the Brain changes. There is no moment where a fact is removed privately but still served publicly.
- **Row before vector.** A withdrawn row is hidden from retrieval at once, even if deleting its vectors fails. A rerun cleans up the vectors.
- **Revisions.** Each published fact carries the version of its source record. An older version arriving late changes nothing, and a withdrawal wins over a publication of the same version.
- **Phone too.** The phone agent reads the Brain directly and checks consent at answer time, so removal and revocation stop phone answers without waiting for a sync.

### What removal covers

Removing an import deletes the encrypted upload, its records and row versions, its entries in later backups and its search vectors. The audit stays pending until those objects are confirmed clear. Provider-side history, such as database point-in-time restore and old object versions, ages out after a documented window. Erasure is counted only after that.
