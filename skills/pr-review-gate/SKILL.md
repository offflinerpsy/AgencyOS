---
name: agencyos-pr-review-gate
description: Independently review a Codex pull request or commit against the originating AgencyOS Work Packet and return an evidence-backed acceptance verdict.
---

# AgencyOS PR Review Gate

Use after a Codex implementation worker has produced a commit or pull request.

## Inputs

- originating Work Packet;
- accepted source receipts;
- PR/commit metadata and diff;
- test/build evidence;
- repository instructions and project-specific acceptance criteria.

## Procedure

1. Verify that the PR/commit corresponds to the exact task/run and allowed branch/scope.
2. Compare changed files and behavior against `In scope`, `Non-goals`, and `Forbidden actions`.
3. Check every acceptance criterion independently.
4. Look for regression risk, incomplete migration, missing tests, unsafe secrets, and undocumented scope expansion.
5. Verify that evidence is host-verifiable where possible; do not trust worker prose alone.
6. Separate blocking defects from non-blocking suggestions.
7. Return a verdict. Do not silently fix the implementation in the reviewer role.

## Output

`ACCEPT | REJECT | BLOCKED`

Then provide:

- failed criteria, if any;
- exact file/diff/evidence references;
- blocking defects;
- non-blocking notes;
- required next action;
- whether runtime/staging verification is still required.

## Acceptance rule

`ACCEPT` requires all blocking criteria to pass. A clean diff without required runtime evidence is not automatically accepted when the task includes runtime behavior.
