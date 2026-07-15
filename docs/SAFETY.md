# Safety, Write Control, and Recovery

## Risk-proportional control

AgencyOS does not apply the same ceremony to every action.

| Work type | Typical control |
|---|---|
| Read-only question or research | Direct execution and source citation |
| Local reversible file edit | Diff, tests, and local rollback |
| External reversible write | Exact scope, capability, backup, lease, post-check, evidence |
| Broad/destructive/high-impact action | Explicit owner approval and elevated gate |

## Exact scope

Managed work is bound to concrete identifiers:

- client;
- project;
- workstream;
- resource type;
- target reference;
- target scope;
- operation profile;
- allowed capabilities.

Ambiguous or broad targets fail closed. A client task cannot be relabeled as internal work merely to make it dispatchable.

## Lease and fencing

A worker may act only while it owns a current lease and fencing generation.

The system rejects:

- stale heartbeat;
- evidence from an old worker generation;
- duplicate completion;
- completion after cancellation or hard revoke;
- write attempts after lease expiry.

## Capability attestation

The system proves that the chosen route can perform the exact required operation before granting write authority. Browser access, authenticated CMS access, file operations, analytics, document connectors, and other capabilities are tested within their own bounded contracts.

Capability is not inferred from a prompt or from the fact that a tool name exists.

## Backup and rollback

External changes require a restorable backup appropriate to the resource. A screenshot is not a backup. A metadata note is not a backup.

Rollback evidence is bound to the same task, run, resource, and target scope. Post-checks confirm both the intended change and forbidden-target invariants.

## Evidence and review

“The model says success” is never sufficient.

Evidence must be produced or verified by the host, registered under the current fence, and match the expected schema, hash, size, and allowed root/resource.

The reviewer is separate from the worker execution contract. Review can reject technically successful work when the client outcome, scope, visual result, or evidence is insufficient.

## Runtime controls

AgencyOS supports global, client, project, and task controls.

- **active** — normal work;
- **stop new** — intake remains durable, but no new claims;
- **drain** — active work may heartbeat and reach a safe boundary;
- **hard revoke** — active write authority and affected leases are revoked;
- **pause/cancel** — scoped operational stop.

Control generation prevents a stale resume request from undoing a newer hard stop.

## Secrets

Credentials belong to trusted local storage and adapter/tool boundaries.

They must not appear in:

- model prompts;
- command-line arguments;
- task packets;
- stdout/stderr logs;
- evidence manifests;
- public reports;
- bridge payloads.

The model proposes a typed intent. A trusted local component applies the appropriate credential reference and performs the operation.

## Watchdogs and Doctors

Health tooling may inspect, report, and safely repair transport. It must not silently rewrite task, run, client, or write-authority state.

Lifecycle repair belongs to explicit reconciliation boundaries with tests and evidence.

## Failure behavior

When a dependency is unavailable, AgencyOS prefers a specific, recoverable state:

- authentication expired;
- capability unavailable;
- browser session unavailable;
- no compatible managed consumer;
- lease stale;
- evidence invalid;
- external timeout;
- owner action required.

A stable blocker is more valuable than a fake completion or infinite retry loop.
