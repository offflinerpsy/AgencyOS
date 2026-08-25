---
name: agencyos-wordpress-staging-gate
description: Apply and verify a bounded WordPress change on staging through typed MCP abilities, preserving revision evidence and rollback before any production promotion.
disable-model-invocation: true
---

# AgencyOS WordPress Staging Gate

Use when an accepted task requires a WordPress content, media, SEO/schema, or bounded template mutation.

## Preconditions

- exact client/site/environment resolved;
- exact WordPress object/target identified;
- accepted source packet and current baseline available;
- staging write permission confirmed;
- production mutation is not part of this run unless separately approved;
- rollback mechanism/revision path established.

## Preferred capability order

1. Narrow typed WordPress MCP ability.
2. Bounded project-specific adapter/API.
3. Bounded WP-CLI only when no safer typed ability exists.
4. Browser UI write only as an explicitly authorized fallback.

## Procedure

1. Read the current object snapshot and revision identifier.
2. Compare current state with the accepted baseline; stop on unexplained drift.
3. Perform the smallest bounded staging mutation required.
4. Read the object again after the write.
5. Record previous revision, new revision, changed fields/blocks, warnings, and rollback reference.
6. Open the rendered staging URL and perform required functional/visual checks.
7. Send evidence to an independent reviewer.
8. Stop at `REVIEW` or `OWNER_GATE`; never infer production approval.

## Output

- site/environment;
- object type + ID;
- previous revision ID;
- new revision ID;
- factual changed-field/block summary;
- verification URL;
- visual/runtime QA evidence;
- warnings/drift;
- rollback reference;
- `READY_FOR_REVIEW | BLOCKED`.

## Hard stops

Return `BLOCKED` without writing when:

- target or environment is ambiguous;
- current state drift conflicts with the accepted baseline;
- a required ability is broader/destructive beyond task scope;
- rollback/revision evidence cannot be obtained for a consequential update;
- the task would modify production, users, roles, credentials, plugins/themes, DNS, billing, or global settings without the required explicit gate.
