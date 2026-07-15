# AgencyOS Memory Architecture

## The problem with “just use the chat history”

A real agency route may live for months or years. A model session cannot.

If the transcript becomes the only memory, the system eventually suffers from:

- repeated compression;
- summaries of summaries;
- lost exact instructions and file paths;
- forgotten open loops;
- repeated discovery work;
- huge prompts and unnecessary token cost;
- accidental mixing of clients and projects.

AgencyOS separates human conversation, current execution state, long-term retrieval, and canonical project truth.

## Layer 1 — HOT Core

The HOT Core is a small, revisioned card for the active scope.

Supported scopes include:

- owner;
- client;
- project.

A core card contains bounded rules, verified facts, open loops, and source receipts. It is intentionally small enough to load once at the beginning of a fresh technical session.

Core updates are not silent background mutation. A proposed change includes its type, evidence, confidence, reason, base revision, and idempotency identity before it can be accepted.

## Layer 2 — Continuity Work Packet

The Work Packet owns the current operational state of a route or task:

- objective;
- latest exact instruction;
- phase and status;
- hard constraints;
- decisions;
- verified result;
- artifact receipts;
- open loops;
- next executable action;
- current technical session binding.

The packet exists to answer one question after a restart or compaction:

> What is the next safe action, and what has already been verified?

## Layer 3 — Events and evidence

Append-only events record turn boundaries, task transitions, checkpoints, worker activity, review, and recovery.

Evidence is stored separately from prose summaries. A receipt can include:

- artifact path or external resource reference;
- SHA-256 digest;
- size and media type;
- client/project/task scope;
- producing worker and fencing generation;
- schema/version metadata;
- observation time.

The model can receive a bounded preview and receipt rather than carrying the full artifact inside the conversation.

## Layer 4 — Scoped recall

Long-term retrieval uses exact client/project scope and explicit approved source roots.

The current implementation uses deterministic text extraction plus FTS5/BM25 search. The important property is not the database brand. It is the boundary:

- no global wildcard across clients;
- no fallback to a neighboring client;
- results carry source receipts;
- a stale source cannot outrank current project truth merely because it matches semantically;
- the recall index is rebuildable and is not lifecycle authority.

## Layer 5 — Project truth

Project truth remains in the systems that own the work:

- client operational database;
- Git and repository files;
- current CMS or website state;
- curated vault and SOPs;
- Google Docs/Sheets or other business documents;
- analytics and CRM systems;
- final evidence and deliverables.

If recall conflicts with a current canonical source, the canonical source wins.

## Layer 6 — Cold history

Raw model sessions, message history, archived reports, and old snapshots are preserved for audit and difficult recovery.

They are intentionally cold. The system does not rescan them on every turn and does not treat them as current truth.

## Context-pressure policy

The intended continuity behavior is:

1. Keep the human route stable.
2. Keep the technical context bounded.
3. Persist a checkpoint before a session becomes unreliable.
4. Start a new technical episode from the Work Packet and receipts.
5. Preserve the old session for forensic recovery.

The goal is not an infinite model transcript. The goal is an indefinitely usable owner route.

## Token efficiency

AgencyOS reduces token waste by loading:

- one bounded core at session start;
- the current Work Packet;
- exact scoped recall only when older facts are necessary;
- small artifact/source receipts instead of raw files;
- project-native sources only for the current task.

It avoids full vault scans, old-chat scans, automatic memory Doctors, or background rollups on every message.

## What memory must never contain

- raw credentials;
- tokens or cookies;
- private keys;
- unrestricted cross-client data;
- unverified model speculation presented as fact;
- client content outside the authorized source scope.

Memory should make the system more reliable, not create a second uncontrolled copy of the business.
