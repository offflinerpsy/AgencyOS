---
name: agencyos-work-router
description: Route an owner request in ChatGPT Work into direct execution or a durable AgencyOS managed task without making chat history the source of truth.
---

# AgencyOS Work Router

Use when a new owner instruction arrives in ChatGPT Work and the correct client/project/workstream, execution mode, or worker set must be determined.

## Inputs

- owner instruction;
- current owner/client/project HOT Core when available;
- current Work Packet when one exists;
- exact available project-native sources;
- current runtime capabilities and permissions.

## Procedure

1. Resolve the canonical route: `owner -> client -> project -> workstream`.
2. Determine whether the request is **direct** or **managed**.
   - Direct: read-only, current-turn, low-risk, reversible, no durable retry/review needed.
   - Managed: external mutation, independent retry/recovery, multiple stages, long-running work, or meaningful review gate.
3. Identify the smallest authoritative source set required before execution.
4. Record scope, non-goals, exact mutable targets, and forbidden actions.
5. Assign the smallest worker set needed.
6. Parallelize only read-heavy discovery or independent review; serialize writes to the same target.
7. For managed work, create/update a Work Packet and lifecycle task before implementation.
8. Return a compact routing decision to HQ.

## Output

- route;
- `DIRECT | MANAGED`;
- source set;
- worker roles;
- write target(s);
- approval gates;
- evidence contract;
- exact next action.

## Stop conditions

Stop and return `BLOCKED` when:

- client/project identity is materially ambiguous;
- authoritative sources conflict and precedence cannot resolve it;
- required write permission is absent;
- the requested action crosses an explicit production/destructive gate;
- rollback cannot be established for a consequential mutation.
