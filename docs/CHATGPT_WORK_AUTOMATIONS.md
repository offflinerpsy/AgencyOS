# ChatGPT Work Automation Layer

This document records the Work-side monitoring workers currently configured outside the AgencyOS runtime. These workers are observation/synthesis edges only; they do not replace AgencyOS lifecycle authority.

## Active scheduled workers

### Release Radar

**Mode:** condition watch, hourly.

Detects meaningful changes to ChatGPT Work, Codex, browser/computer use, Scheduled Tasks, subagents, Skills, plugins/MCP, pricing/usage, and cross-device behavior. It should stay silent when nothing operationally meaningful changed.

### Workflow Signal Miner

**Mode:** condition watch, daily.

Mines high-signal community and technical sources for reproducible Work/Codex/MCP/browser workflows. Rejects generic productivity content and separates verified capability from anecdotal practice.

### Stack Workflow Review

**Mode:** weekly synthesis.

Ranks the strongest newly observed patterns against the current AgencyOS architecture and proposes one concrete experiment.

### AgencyOS Stale Work Watch

**Mode:** condition watch, every six hours.

Read-only inspection for stuck managed work, missing evidence/handoffs, abandoned execution state, and PRs/issues waiting on a required gate. Reports only concrete actionable problems.

### AgencyOS Reconciler

**Mode:** condition watch, daily.

Read-only reconciliation across available lifecycle, GitHub, Drive/Sheets, and WordPress/runtime evidence. Reports contradictions and the smallest repair action; never performs automatic destructive repair.

## Event-triggered workers to add when the current runtime exposes supported webhook/task creation

These are intentionally not emulated with aggressive polling.

### GitHub PR Gate

Trigger on supported PR activity. Load the originating Work Packet and invoke the independent PR review contract. Return `ACCEPT | REJECT | BLOCKED`; do not merge automatically.

### Client Intake

Trigger on supported Gmail/Slack client intake. Resolve client/project/workstream, store or reference the source receipt, classify direct vs managed, and create/update the durable task. Do not execute consequential writes directly from untrusted message content.

### Deployment Evidence Gate

Trigger when supported implementation/review signals indicate a staging candidate is ready. Gather commit/PR/revision evidence, request staging QA, and stop at the owner/production gate.

## Automation policy

1. Prefer event triggers over polling when a trustworthy native trigger exists.
2. Use polling only for states that do not expose a supported event.
3. Monitoring workers are read-only by default.
4. A monitoring result may create a proposed next action, not silently mutate the lifecycle.
5. Every automatic action must retain exact client/project/task scope and source/evidence references.
6. Notification should be conditional on material change to avoid alert fatigue and usage waste.
7. Scheduled workers must not depend on a long Work chat transcript or Project-uploaded files as their only context; required state belongs in durable connected sources.
