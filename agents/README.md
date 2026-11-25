---
title: Agents
type: reference
tags: [conventions, agents]
status: accepted
created: 2026-08-25
updated: 2026-11-25
---

# Agents

Standards for working with AI agents in repositories and home sessions: how to create an
`AGENTS.md`, the shared interaction protocol, which MCP servers are
accepted / candidate / rejected, and how agent skills are formatted,
inventoried, and promoted.

| File | Purpose |
|---|---|
| [`01-agents-md.md`](01-agents-md.md) | How to create an `AGENTS.md`: workflow, required sections, rationale |
| [`AGENTS.md.template`](AGENTS.md.template) | Copyable starting point - fill placeholders, rename to `AGENTS.md` |
| [`examples/home-assistant.md`](examples/home-assistant.md) | Home-directory `AGENTS.md` example for a personal assistant and sysadmin; not auto-loaded from the repository |
| [`02-mcp-servers.md`](02-mcp-servers.md) | Accepted / candidate / rejected MCP servers |
| [`03-agent-skills.md`](03-agent-skills.md) | Skill format, inventory (own + adopted), promotion path |
| [`04-agent-communication-protocol.md`](04-agent-communication-protocol.md) | Shared task-control and communication protocol for agents: goal retention, clarification, scope, density, completion |
| [`05-agent-workspace-hygiene.md`](05-agent-workspace-hygiene.md) | Where agent artifacts may live and when they must disappear: production/workspace/diagnostic zones, session scratch root, manifest, ban on artifacts beside production data, mount points and placeholder directories, user home directories, cleanup contract, cleanup safety, diagnostics vs backups |

Improvements to the generic parts flow back into this repository first
(rule of origin).
