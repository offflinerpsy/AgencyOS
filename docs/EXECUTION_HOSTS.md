# AgencyOS Execution Hosts

## Objective

Use one owner-facing ChatGPT Work control plane while allowing multiple physical execution hosts without making any host the source of project truth.

## Host roles

### MacBook — primary execution host

Use for:

- primary Codex runtime;
- long-running repository implementation;
- local tests/builds;
- MCP clients that require a local runtime;
- task packets requiring a stable engineering workstation.

The MacBook is the default Codex target unless a project packet explicitly selects another compatible host.

### Windows — secondary project/browser host

Use for:

- current Windows-native project work;
- authenticated browser/admin UI workflows;
- local tools that do not depend on the blocked Codex/OpenAI API path;
- evidence capture and bounded secondary execution.

Do not dispatch Codex/API-dependent work to Windows while its Codex API path is unavailable.

## Private transport

MacBook and Windows may communicate over the existing private Tailscale network. Tailscale is transport only; it does not grant AgencyOS authority by itself.

A remote command or file operation still requires:

1. an authenticated remote-control/MCP bridge visible to the active ChatGPT/AgencyOS runtime;
2. exact host identity;
3. a bounded task packet;
4. allowed paths/commands;
5. evidence and review appropriate to the task.

Do not store Tailscale auth keys, machine credentials, cookies, SSH private keys, or reusable secrets in the repository.

## Routing policy

```text
Owner -> ChatGPT Work HQ
             |
             v
       AgencyOS task packet
             |
        host affinity
        /          \
       v            v
   MacBook        Windows
 primary Codex   browser/secondary
       \            /
        v          v
      Git/Drive/AgencyOS evidence
             |
             v
           review
```

## Failover

- If MacBook is unavailable, durable work remains queued; do not silently move Codex work to an incompatible Windows path.
- If Windows is unavailable, browser/UI tasks can be deferred or moved to supported cloud/desktop browser execution when the exact login and authorization boundary permits it.
- No failover changes project truth. Git, AgencyOS lifecycle state, Drive/Sheets, CMS revisions, and accepted evidence remain canonical.

## ChatGPT remote-access boundary

ChatGPT Work can only control a physical host when an authorized remote tool/plugin/MCP bridge for that host is actually connected in the active runtime. Tailscale reachability alone is not equivalent to tool access.
