# ChatGPT Work Control Plane

## Purpose

ChatGPT Work is an owner-facing orchestration surface over the existing AgencyOS lifecycle. It does not replace AgencyOS v2, SQLite, project repositories, CMS state, Drive/Sheets, or Hermes. Its job is to understand owner intent, gather bounded context, create or update durable work, coordinate specialist workers, and return compact verified status.

## Runtime map

```text
Owner (web/mobile/desktop)
        |
        v
ChatGPT Work HQ
  |     |      |      \
  |     |      |       -> Browser/computer-use observation
  |     |      -> Drive/Sheets/client sources
  |     -> GitHub issues/PRs/repo state
  -> AgencyOS lifecycle / Work Packet
        |
        v
Dispatcher -> Codex worker(s) / typed MCP workers
        |
        v
Evidence -> independent review -> staging/runtime verification
        |
        v
Owner gate -> production
```

## ChatGPT Work responsibilities

Work SHOULD:

- classify owner intent into direct vs managed work;
- resolve client/project/workstream before cross-system action;
- load HOT Core + current Work Packet + exact canonical sources;
- delegate exploration and broad reading to subagents;
- create bounded implementation packets for Codex or typed MCP workers;
- independently review PRs, runtime evidence, and QA reports;
- use scheduled workers for monitoring and event workers where product triggers exist;
- report only material state changes and owner decisions required.

Work MUST NOT:

- become the only place where task state exists;
- use memory/chat history as canonical project truth;
- keep a single infinitely growing technical transcript alive;
- perform production writes merely because a prior run succeeded;
- let multiple writers mutate the same target concurrently;
- substitute browser automation for a safer typed operation.

## Codex contract

Codex receives a task capsule containing:

- TASK_ID / RUN_ID;
- objective;
- exact repository/worktree;
- authoritative source references;
- allowed files/targets;
- forbidden scope;
- acceptance checks;
- evidence requirements;
- required commit/PR behavior;
- exact stop condition.

Codex returns:

- commit/PR reference;
- concise factual diff;
- test/build evidence;
- unresolved blockers;
- any runtime follow-up required;
- no speculative completion claims.

## Browser contract

Use browser/computer-use agents for:

- public-web research and competitor/source inspection;
- visual layout verification;
- authenticated UI workflows only where the environment explicitly supports them and typed tools do not;
- final desktop/mobile evidence capture.

Browser observations are evidence, not write authority.

## State bus

Prefer durable artifacts as the bridge between Work and Codex:

1. AgencyOS task/run state for lifecycle authority.
2. GitHub issue/PR/commit for engineering execution.
3. Work Packet for continuity.
4. Drive/Docs/Sheets for approved business/source material.
5. CMS revision/runtime identifiers for WordPress state.

Do not require owner copy-paste between Work and Codex when a durable reference can carry the state.

## Multi-device rule

The owner-facing route remains stable across web/mobile/desktop. Technical sessions are disposable. A new Work or Codex session must recover from bounded state, not from replaying an old transcript.

## Context-pressure rule

When the main HQ thread accumulates exploration noise, push work down to subagents or start a fresh technical episode from the current Work Packet. Preserve the stable owner route while rotating technical context.

## Review rule

Implementation and acceptance are separate roles.

- Worker produces evidence.
- Reviewer checks evidence against acceptance criteria.
- Reviewer returns ACCEPT, REJECT, or BLOCKED with exact reasons.
- Reviewer does not silently mutate the implementation unless explicitly reassigned as a new worker run.

## WordPress rule

For self-hosted WordPress:

- staging connector is the normal write surface;
- production connector is read-mostly and approval-gated;
- prefer narrow typed abilities (page snapshot, revision, bounded block update, SEO metadata, media reference, publish exact revision, rollback exact revision) over arbitrary WP-CLI;
- use browser for visual QA after typed writes;
- record old/new revision IDs and a rollback reference for every consequential update.
