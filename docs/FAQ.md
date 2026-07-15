# Frequently Asked Questions

## Is AgencyOS open source?

No. This repository is a public architecture and product showcase. The implementation is proprietary and is delivered as a custom deployment.

## Is this just a wrapper around ChatGPT?

No. The model is one component. AgencyOS also includes routing, project federation, durable task lifecycle, workers, evidence, review, memory, browser/tool capability, observability, pause controls, and recovery.

## Does AgencyOS require Telegram?

No. Telegram is the owner surface used by the current reference installation, not an architectural dependency. AgencyOS can be deployed behind Slack, Microsoft Teams, Google Chat, Telegram, or a branded web interface. WhatsApp, SMS, and email are best used as low-friction intake, approval, and notification channels. Every surface maps into the same canonical client/project/workstream route, so changing the messenger does not duplicate tasks or memory.

## Does every request create a background task?

No. Routine research, read-only work, content, files, and small local edits use the Direct Lane. Managed lifecycle is reserved for work that needs durability, external writes, formal evidence, retry, or parallel execution.

## Does it replace our project management system or CRM?

Not necessarily. AgencyOS prefers bounded integration. Existing systems can remain authoritative while AgencyOS adds conversational intake, routing, automation, memory, and evidence.

## Can different clients share the same agent?

They can share the operator surface while retaining isolated project scopes, sources, tools, databases, and capability policies.

## How does it remember previous work?

Through six separated layers: HOT core, Work Packet, events/evidence, scoped recall, project truth, and cold history. Current source material overrides stale recall or summaries.

## Can it operate websites and authenticated tools?

Yes, when the deployment includes the required browser/tool capability. Credentials remain inside trusted local boundaries, and external writes use exact scope and risk-appropriate verification.

## Can it run while the owner is doing something else?

Yes. Managed workers are independent from the owner chat turn. Direct work remains conversational when that is faster.

## What happens when a worker crashes?

The durable task/run state remains. Leases, fencing, spawn intent, checkpoints, and reconciliation prevent a stale or duplicate worker from silently continuing.

## Can it use more than one computer?

Yes. Trusted hosts can exchange signed requests and handoffs through a private bridge while keeping local execution authority.

## Can we start small?

Yes. A practical deployment can start with one owner surface, one client/project contour, read-only workflows, scoped memory, and a small number of high-value capabilities.

## How do we discuss a deployment?

Use the [AgencyOS deployment discussion](https://github.com/offflinerpsy/AgencyOS/discussions/1) or contact [@offflinerpsy](https://github.com/offflinerpsy).
