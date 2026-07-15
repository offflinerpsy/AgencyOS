# AgencyOS Architecture

## Design objective

AgencyOS is designed to let one owner coordinate many clients and workstreams through a conversational interface without making the conversation itself responsible for memory, task durability, or production authority.

The architecture separates five concerns:

1. **Owner interaction** — where intent enters and status returns.
2. **Routing** — which client, project, workstream, and capability own the request.
3. **Execution** — direct work versus durable managed work.
4. **Truth and memory** — what stores current state and long-term knowledge.
5. **Authority and safety** — who may mutate what, under which evidence contract.

## Authority map

| Component | Reads | May write | Must never own |
|---|---|---|---|
| **Owner surface** | Status and reports | New instructions and controls | Project truth or worker execution |
| **Hermes** | Routes, bounded memory, tools, project sources | Direct-work artifacts and managed intake | Managed task lifecycle |
| **AgencyOS v2 API** | Lifecycle and controls | Transactional lifecycle transitions | Client project truth |
| **AgencyOS v2 SQLite** | Its own projections | Tasks, runs, events, leases, controls, reviews | Raw credentials or all client data |
| **Dispatcher** | Eligible outbox work | Claims, spawn intents, worker registration | Owner conversation or project truth |
| **Codex worker** | Bounded task packet and allowed sources | Evidence and scoped work products | Lifecycle authority |
| **Client adapter/tool** | Exact scoped resource | Typed client operation | Arbitrary cross-client access |
| **Reviewer/supervisor** | Evidence manifest and post-checks | Accept/reject review result | Worker execution |
| **Doctor/watchdog** | Runtime and data health | Reports and safe transport recovery | Task/run/client mutation |

## Owner interaction layer

The owner can operate through:

- a central Command Center in Slack, Teams, Google Chat, Telegram, or a branded web surface;
- a stable channel, space, topic, or thread for each durable workstream;
- Codex Desktop or CLI for direct engineering work;
- WhatsApp, SMS, or email as bounded intake, approval, and notification edges.

The current reference installation uses Telegram and Codex. Channel adapters translate native conversation identifiers into the canonical AgencyOS route; they do not own task state, memory, or project truth.

Plane or a branded web dashboard is the visual projection for portfolio status, tasks, blockers, and delivery progress. It can issue bounded controls, but it does not replace the lifecycle database or project-native sources of truth.

The Command Center is an inbox and orchestrator. It should not become the worker for every task. It can accept multiple requests while previous managed tasks continue independently.

## Stable routes and disposable sessions

A workstream route is stable:

`owner surface → client → project → workstream`

A physical Hermes or Codex session is disposable. It can be rotated, restarted, or replaced without changing the human route.

Continuity is preserved through a revisioned Work Packet, artifact receipts, source receipts, and append-only events. This prevents a long-running Slack thread, Teams channel conversation, Google Chat space, Telegram topic, or web session from becoming dependent on one endlessly compressed model transcript.

## Channel adapter boundary

Every owner surface implements the same small contract:

1. authenticate the sender and organization;
2. normalize the native channel/thread identifier;
3. resolve the canonical client/project/workstream route;
4. deliver bounded text, media, and control intent to Hermes;
5. return concise status, approvals, and artifact links to the originating thread.

The adapter must never become a second lifecycle authority. AgencyOS and project-native sources remain canonical even when the owner switches communication platforms.

## Direct execution

Direct execution remains inside the active workstream route. Hermes coordinates the tools and returns the result to the same route.

Direct is appropriate when:

- the work is read-only;
- the result can be produced in the current turn;
- no independent retry or crash recovery is required;
- local changes are small and reversible;
- the risk does not justify a formal lifecycle.

Direct work can still create durable reports, commits, documents, screenshots, or evidence. “Direct” means there is no unnecessary task/run orchestration, not that the work is undocumented.

## Managed execution

Managed execution is used when work must survive outside the owner turn or must mutate an external client resource.

### Lifecycle

1. Intake normalizes the request and exact scope.
2. A durable task and dispatch event are created.
3. The dispatcher claims eligible work under current runtime controls.
4. A spawn intent and worker identity are persisted.
5. An ephemeral Codex worker receives a bounded task packet.
6. Capability and scope are attested.
7. The worker executes and creates host-verifiable evidence.
8. Completion stops at review.
9. A supervisor validates the evidence and accepts or rejects the task.

### Crash and duplication safety

Managed execution uses deterministic identity, leases, fencing generations, durable spawn intent, heartbeat, reconciliation, and idempotency. A stale worker cannot register evidence or continue writing after authority has been revoked.

## Federated project architecture

AgencyOS does not migrate client systems merely to centralize them.

The central plane stores lifecycle and routing. Project-native systems retain their own authority:

- CMS and websites;
- project repositories;
- client databases;
- documents and spreadsheets;
- analytics and CRM state;
- project-specific evidence.

This limits blast radius, protects existing workflows, and allows each client contour to evolve independently.

## Machine-to-machine bridge

AgencyOS hosts may exchange signed requests through a private durable bridge. The bridge supplies correlation, acknowledgements, deduplication, retries, and audit receipts.

It is transport only. A remote message does not automatically become authorized work. The receiving host evaluates the request under its own local lifecycle, capability, and owner policies.

## Observability

The operating model favors compact, deterministic views:

- health and integrity;
- task and run state;
- active leases and write authority;
- blocked reasons;
- outbox/dead-letter state;
- evidence receipts;
- memory and retrieval health;
- model usage events;
- dispatcher and proxy status.

Human-readable dashboards are projections. SQLite and project-native sources remain authoritative.
