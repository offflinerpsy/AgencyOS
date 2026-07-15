# Deployment Model

## Local-first by default

AgencyOS is designed to run close to the agency’s real working environment.

This makes it possible to reuse:

- authenticated browser sessions;
- local repositories and files;
- client-specific tools and databases;
- existing desktop applications;
- subscription-authenticated Codex workflows;
- private network connections between trusted machines.

Local-first does not mean single-machine-only. It means the organization retains control over the state, credentials, and execution boundary.

## Typical topology

### Owner/operator layer

- Slack channels and threads, Teams channels, Google Chat spaces, Telegram topics, or a branded web surface;
- optional WhatsApp, SMS, and email intake/notification edges;
- Plane or a branded web dashboard for visual portfolio control;
- Hermes gateway;
- Codex Desktop/CLI;
- concise status and owner controls.

The reference deployment currently uses Telegram. A typical US B2B deployment is Slack-first, with Teams offered for Microsoft 365 organizations and Google Chat for Google Workspace-first teams. The selected surface is an adapter; it does not change the underlying task, memory, evidence, or project authority model.

### Control plane

- AgencyOS v2 API;
- lifecycle SQLite database;
- dispatcher;
- runtime controls;
- review and evidence registration;
- read-only Doctors.

### Knowledge and project layer

- project repositories;
- client operational databases;
- curated vault/documents;
- scoped recall index;
- HOT core cards;
- continuity Work Packets;
- artifact and source receipts.

### Capability layer

- browser and authenticated admin sessions;
- CMS/site tools;
- analytics and SEO tools;
- document and spreadsheet connectors;
- file and code tooling;
- client-native adapters.

## Windows and Mac cooperation

AgencyOS can run multiple host installations with different project capabilities. A signed private bridge carries requests, responses, status, and handoffs.

Each host remains autonomous:

- no shared remote shell;
- no unrestricted filesystem export;
- no second lifecycle authority;
- no task auto-execution merely because a remote message arrived.

## Model path

The production design uses an explicit approved provider/model path. It avoids silent fallback to a local or lower-trust model.

Model routing can still optimize cost and latency by assigning approved models to appropriate work classes, provided routing remains observable and does not degrade safety-critical reasoning.

## Browser and authentication

Where possible, AgencyOS attaches to an existing dedicated authenticated browser session. Secrets and cookies stay inside the browser/tool boundary.

Owner involvement is reserved for genuine human challenges:

- new consent;
- expired login that cannot refresh;
- CAPTCHA;
- 2FA;
- scope expansion;
- high-impact authorization.

Routine credential reuse and refresh should not require repeated owner prompts.

## Network recovery

The operator can use a model-free proxy recovery path. This matters because an LLM cannot repair its own network connection after the connection to the LLM has already failed.

Recovery controls run outside the model path and can restore the proxy/gateway while leaving the rest of the workstation outside the AI proxy when required.

## Backup and rollback

Before major platform changes, the deployment captures:

- version and configuration snapshot;
- database-consistent backup;
- manifest and hashes;
- dirty-worktree state;
- service/process state;
- tested restore point.

Client project files are not rewritten merely to upgrade AgencyOS.
