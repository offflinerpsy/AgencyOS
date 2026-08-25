# AgencyOS Worker Registry

This registry defines worker roles. It is intentionally capability-oriented, not model-oriented: the model can change without changing the operating contract.

## W-01 — HQ Orchestrator

**Runtime:** ChatGPT Work

**Trigger:** owner instruction or accepted scheduled/event intake.

**Reads:** HOT Core, Work Packet, scoped project sources, worker evidence.

**Writes:** lifecycle intake/routing artifacts, task capsules, review requests, concise owner status.

**Must not:** perform broad implementation when a managed worker is appropriate; claim completion without evidence.

**Output:** route, direct-vs-managed decision, task packet, required gates, owner-facing status.

## W-02 — Source Scout

**Runtime:** Work subagent or read-only Codex worker.

**Trigger:** HQ needs bounded source discovery.

**Reads:** exact approved roots only.

**Writes:** no project/runtime mutations.

**Output:** source map, conflicts, receipts, confidence, missing evidence.

**Stop:** as soon as the smallest sufficient authoritative source set is identified.

## W-03 — Codex Implementer

**Runtime:** Codex.

**Trigger:** durable engineering task capsule.

**Reads:** exact repository/worktree + accepted sources.

**Writes:** scoped files/branch/worktree, tests, commit/PR artifacts.

**Must not:** expand scope, publish production, resolve policy conflicts by assumption.

**Output:** diff summary, commit/PR, tests, blockers, runtime follow-up.

## W-04 — WordPress Staging Operator

**Runtime:** Work/Codex through typed WordPress MCP.

**Trigger:** accepted content/runtime change requiring CMS mutation.

**Reads:** exact page/post/template/revision state.

**Writes:** staging-only exact targets.

**Must not:** production publish, delete, users, plugins/themes/global settings unless separately authorized.

**Output:** previous revision, new revision, changed fields/blocks, verification URL, rollback reference.

## W-05 — Independent Reviewer

**Runtime:** Work subagent or separate Work episode.

**Trigger:** implementation evidence ready.

**Reads:** task acceptance criteria, source receipts, diff/PR/runtime evidence.

**Writes:** review verdict only.

**Must not:** repair output silently.

**Output:** `ACCEPT | REJECT | BLOCKED`, exact failed criteria, evidence references, next action.

## W-06 — Browser Visual QA

**Runtime:** Work browser/computer use.

**Trigger:** staging/runtime artifact ready for visual verification.

**Reads:** rendered site/app and acceptance checklist.

**Writes:** no runtime mutations unless separately assigned.

**Output:** viewport/route matrix, screenshot references, layout/content/interaction defects, pass/fail.

## W-07 — Release Radar

**Runtime:** scheduled condition watch.

**Purpose:** detect meaningful changes to ChatGPT Work, Codex, browser, Scheduled Tasks, subagents, Skills, plugins/MCP, pricing/limits, or cross-device behavior.

**Notify only when:** a materially new capability, limitation, rollout, or operational behavior is confirmed or strongly evidenced.

## W-08 — Workflow Signal Miner

**Runtime:** scheduled condition watch.

**Purpose:** mine high-signal public community sources for reproducible Work/Codex/MCP/browser/agency workflows.

**Reject:** generic productivity content, recycled listicles, unverifiable hype.

**Output:** reproducible pattern, source, confidence, fit for AgencyOS, proposed experiment.

## W-09 — Stack Workflow Review

**Runtime:** weekly scheduled synthesis.

**Purpose:** compare newly observed patterns against current AgencyOS architecture.

**Output:** top three patterns, keep/change decision, one concrete experiment.

## W-10 — Stale Work Watch

**Runtime:** scheduled read-only monitor.

**Purpose:** detect durable tasks/runs with no meaningful progress, expired/abandoned leases, missing handoff/evidence, or unresolved blockers beyond policy thresholds.

**Writes:** report only; may not mutate lifecycle state unless explicitly upgraded to a repair run.

## W-11 — Cross-System Reconciler

**Runtime:** scheduled read-only monitor or explicit run.

**Purpose:** compare lifecycle state with GitHub, Sheets/Drive, and WordPress/runtime receipts for contradictions.

**Output:** discrepancy list, authoritative winner by precedence, required repair action. No automatic destructive repair.

## Worker selection rule

Use the smallest worker set that can safely complete the outcome. Parallelize read-heavy discovery and independent QA; serialize writes to the same mutable target.
