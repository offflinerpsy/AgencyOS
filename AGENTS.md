# AgencyOS Agent Contract

This file defines the portable agent contract used across ChatGPT Work, Codex, Hermes, browser/computer-use agents, and MCP-connected systems. It extends the existing AgencyOS architecture; it does not redefine the whole repository as a ChatGPT/Codex layer.

## Canonical authority

1. Project-native truth wins: Git, CMS/runtime state, operational DB, approved Drive/Docs/Sheets, and accepted evidence.
2. AgencyOS lifecycle state is authoritative for task/run/lease/review state.
3. HOT Core and Work Packet provide bounded continuity.
4. Chat history and model memory are context aids, never production truth.

## Role split

- ChatGPT Work: owner-facing control plane, research, planning, routing, synthesis, review, and cross-system coordination.
- Codex: implementation worker for repositories, scripts, tests, migrations, and bounded engineering changes.
- MCP/plugins: typed external-system operations; prefer typed abilities over browser clicking.
- Browser/computer use: visual observation, public-web research, authenticated UI work where explicitly allowed, and final visual QA.
- Scheduled/event workers: monitoring and reaction edges; they never become lifecycle authority.
- Reviewer: independent acceptance/rejection from evidence; reviewer must not silently repair the worker's output.

## Execution rules

- One durable outcome per managed task.
- One writer per mutable target unless targets are explicitly partitioned.
- Parallel agents are read-only by default.
- Before a consequential write, resolve exact client/project/workstream, target, environment, permission, and rollback path.
- Production publishing, destructive actions, identity/permission changes, DNS, billing, and irreversible external actions require an explicit approval gate unless a narrower project policy says otherwise.
- Never use a browser click when a safer typed MCP/API operation exists for the same effect.
- Never treat a successful tool call as completion without post-write verification.

## Continuity contract

Every managed run must be recoverable without replaying a long chat. Persist or reference:

- objective and latest exact instruction;
- hard constraints and non-goals;
- canonical source receipts;
- current phase/status;
- accepted decisions;
- produced artifact/evidence receipts;
- blockers/open loops;
- exact next safe action;
- rollback/recovery reference when writes occurred.

## Handoff contract

A handoff is a small executable packet, not a transcript summary. The next agent should be able to continue from the Work Packet plus receipts and canonical sources.

## Context hygiene

Push exploration, large logs, DOM dumps, broad searches, and repetitive verification to subagents/workers. Return to HQ only material deltas, decisions, blockers, evidence, and next action.

## Safety

Never store credentials, cookies, tokens, private keys, or unrestricted cross-client data in prompts, memory files, Work Packets, issues, or handoffs.
