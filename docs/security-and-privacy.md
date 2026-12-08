# Security and privacy

SOF AI speaks for a real person, so privacy is a design constraint and not a feature added later. This page explains the boundaries and how they are enforced.

- [Threats the design addresses](#threats-the-design-addresses)
- [The private and public boundary](#the-private-and-public-boundary)
- [Consent](#consent)
- [The projection guard](#the-projection-guard)
- [Least-privilege database roles](#least-privilege-database-roles)
- [Public chat defences](#public-chat-defences)
- [Phone agent defences](#phone-agent-defences)
- [My own access](#my-own-access)
- [Secrets](#secrets)
- [Logging](#logging)
- [Known limits](#known-limits)

## Threats the design addresses

| Threat | Main defence |
| --- | --- |
| The assistant invents facts about me | Cite or refuse. No approved source means no answer. |
| Private data leaks to a caller or visitor | Separate stores and credentials. Consent checked per record at answer time. |
| A removed or revoked fact is still served | Projection guard: stale mark first, chat blocked until a complete sync |
| A visitor tries to override the chat's instructions | Pre-checks, a fixed prompt with no tools, buffered post-checks |
| A compromised public app reaches the private store | The public chat has no private credentials and refuses to start if any are present |
| A compromised upload UI rewrites public content | It holds an invalidate-only role that cannot read or write public content |
| Forged telephony webhooks | Signature verification, replay protection, per-call stream tokens |
| Stolen password for the upload app | A passkey is always required as a second factor |
| Secrets in the repository | Names only in code, a secret scan in CI |

## The private and public boundary

```mermaid
flowchart LR
  subgraph private["Private side"]
    brain[("Private Brain")]
    objects[("Encrypted objects")]
  end

  subgraph public["Public side"]
    pkb[("public_kb")]
    pidx[("Public index")]
  end

  phone["Phone agent"] -->|"read, consent checked"| brain
  upload["Upload UI"] -->|"write"| brain
  upload --> objects
  upload -.->|"stale mark only"| pkb
  worker["Sync worker"] -->|"read only"| brain
  worker -->|"write approved facts"| pkb
  worker --> pidx
  chat["Ask Sofien"] -->|"read only"| pkb
  chat --> pidx
  chat -.-x|"no credentials"| brain
```

**What is on each side.**

| | Private Brain | `public_kb` |
| --- | --- | --- |
| Contents | All records, every privacy class, consents, audit rows | Approved facts only |
| Database | Its own Neon Postgres database | A separate Neon Postgres database |
| Vector collection | Private | Separate, public |
| Who writes | Upload app and my admin tools | Sync worker only |
| Who reads | Phone agent, sync worker (read only) | Public chat |

**How the boundary is enforced.**

- The public chat package does not import private runtime modules. A test checks the import graph.
- The public chat refuses to start when any private Brain setting exists in its environment, even an empty one.
- A collection name that looks like a private one is refused.
- The public vector index only proposes ids. Text is always re-read from `public_kb`, where the row must be published and the projection ready.
- The sync worker refuses to start if it is given a Brain writer, an upload UI setting or the invalidate-only credential.

## Consent

- Each record carries scoped consent references. They are resolved deterministically per request.
- A consent names a purpose, a recipient and the classes it covers. It can be limited to specific records or fields.
- A fact is shared only when a current consent covers the record, its class and the recipient. For the phone, the model provider must be covered as well.
- Sensitive and restricted classes are never shared, whatever consent exists.
- Unlabelled data is treated as restricted.
- Revoking a consent is an in-place status change. The answer stops on the phone at the next lookup and on the website after the next sync.
- An expired consent is picked up by the worker's hourly refresh.
- Approval happens once, in the authenticated upload review. Facts approved for callers are the same facts the website may show. The website never shows more than the phone may say.
- Source content cannot authorise anything. Text inside an uploaded document or a caller's speech is data, not permission.

## The projection guard

The guard answers one question: how do you make sure a withdrawn fact is not served from a copy?

```mermaid
stateDiagram-v2
  [*] --> Ready
  Ready --> Stale: Brain write that may change public facts
  Stale --> Stale: More writes, or a failed or partial sync
  Stale --> Ready: Complete sync
  Ready --> Stale: Sync starts, including the hourly refresh
```

Rules:

1. Every Brain write that can change public facts commits a stale mark on the public side **first**.
2. If the stale mark cannot be committed, the Brain write is refused. A writer with no guard configured is refused too.
3. While stale, the public chat answers "unavailable". It does not serve possibly outdated facts.
4. Only a complete sync marks the projection ready. A failed or partial sync leaves it stale.
5. The chat reads the status before retrieval and after the model call. A change in between drops the answer.

The trade-off is deliberate: the chat is briefly unavailable after each change, in exchange for never serving a fact after its approval was withdrawn.

## Least-privilege database roles

Four roles exist on the data path between the Brain and the public chat. None of them can log in by default. I grant each to exactly one login.

| Role | Held by | Granted | Not granted |
| --- | --- | --- | --- |
| **Reader** | Public chat | Read `public_kb` | Any write. Any access to the Brain. |
| **Invalidate-only** | Upload app, my admin tools | Execute one function that marks the projection stale | Reading or writing any table. Marking ready. |
| **Writer** | Sync worker | Write public facts. Set the ready flag. | Winding the generation counter back |
| **Brain read-only** | Sync worker | Read the Brain | Any write. Checked at every connection. |

Why two roles instead of one writer:

- The upload UI is reachable from the internet. If it were compromised, the attacker could mark the projection stale, which only blocks the chat. They could not publish content or mark it ready.
- Only the internal worker, which has no public address, can publish.

The stale-mark function runs with a fixed search path and takes no arguments, so it cannot be redirected to do anything else. Role limits are tested against a real Postgres in CI.

The worker's Brain login is checked at every open. It is refused if it is a superuser, can create roles or databases, or holds any insert, update or delete right. Its sessions are forced read-only as well.

## Public chat defences

| Layer | Defence |
| --- | --- |
| Network | Only the website proxy may call, with a shared key of enforced minimum length. Direct browser calls are refused. |
| Input | Strict request contract with size and length limits. Unknown fields are rejected. |
| Abuse | Concurrent stream limit, per-minute rate, daily budget, and a separate spending cap on the model key |
| Scope | A scope gate refuses off-topic, unsafe and personal-data requests before retrieval |
| Injection | Every conversation turn is treated as untrusted. Pre-checks cover several languages and encoded payloads. |
| Model | Fixed prompt, numbered sources, no tools, no stored state at the provider |
| Output | Fully buffered and checked before streaming: no personal data, links, markup or configuration names |
| Grounding | An answer with no citation is turned into a refusal |
| Time | 25 second cap that aborts the model connection |
| Off switch | One setting disables the chat. The website shows a static FAQ. |

## Phone agent defences

- Webhook signatures are verified before any processing and bound to the configured public address.
- Call ids are claimed once. Replays are rejected, across restarts when the durable store is enabled.
- The audio stream needs a token minted for that authenticated call.
- The host does not take calls until I arm it. Kill and approval controls sit on a local-only control port.
- The model has one knowledge tool with one text argument. Identity, purpose and consent are bound by the server.
- Recording cannot be turned on. Outbound calling is refused by the runtime.
- Caller speech cannot grant permissions, confirm tools or change the Brain.
- A call log exists but is off by default. When enabled it stores an encrypted summary only after the caller agrees.

## My own access

- **Two factors.** A password, stored only as a scrypt hash, then a user-verified passkey bound to the app's origin. A passkey cannot be phished and needs no shared seed on the server.
- **Lockout.** Repeated wrong passwords from one address lock it with increasing delays. A global cap limits distributed guessing.
- **No downgrade.** If the passkey store is unreachable, sign-in is refused.
- **Session hygiene.** Sessions rotate on sign-in and expire after 30 minutes. Removing a passkey revokes live sessions.
- **Request integrity.** Exact-origin check, CSRF token and a single-use nonce on every change.
- **Audit.** Credential changes are written to an append-only audit trail in the same transaction.
- **Writes off by default.** Two separate switches must both be on before the UI can write.

## Secrets

- The repository contains environment variable **names** only. Values live in the hosting platform's secret store.
- Each app has its own secrets. Secrets are not copied between apps.
- A secret scan runs in CI and tests scan tracked files for credential shapes.
- Deploy tooling refuses to proceed when a staged secret has not been applied, so a machine never boots with missing credentials by accident.
- A temporary long-lived storage key on staging has a hard expiry date in code. The plan is short-lived credentials through OIDC.

## Logging

| Component | Logged | Never logged |
| --- | --- | --- |
| Public chat | Route, status, sizes, reason codes, timing | Message text, keys, session ids |
| Sync worker | Status, generation, counts | Fact text, record ids, connection strings, keys |
| Upload UI | Auth failures with time, path and method | Passwords, secrets, source text |
| Phone agent | Call state and reason codes | Audio, transcripts by default |

## Known limits

Stated plainly, because a showcase should not overclaim.

- **Redaction is heuristic.** Previews replace many detected third-party names and contact details. A name that never appears as a participant or header may not be detected.
- **Erasure has waiting periods.** Database point-in-time restore and old object versions keep data until their windows age out.
- **Rate limits are per process.** They reset when the machine restarts. The model key's spending cap is the hard budget.
- **Pilot on staging infrastructure.** The chat on my website and the phone line are live as a pilot, on apps I set up as staging. There is no separate production environment. No compliance certification is claimed.
- **Live quality is unmeasured.** Latency, cost and speech quality on real calls have not been formally measured.
