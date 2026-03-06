# OpenClaw Multi-Agent & Workflow Support Analysis

> Generated: 2026-03-06

## Overview

OpenClaw is a self-hosted personal AI assistant platform built in TypeScript. It implements a **custom multi-agent runtime** (derived from Anthropic's pi-mono) without relying on external orchestration frameworks (LangChain, LangGraph, CrewAI, etc.).

---

## Multi-Agent Support: Natively Supported

### 1. Multiple Isolated Agents

Each agent has fully isolated:
- **Workspace**: `~/.openclaw/workspace-<agentId>`
- **Auth profiles**: Independent authentication per agent
- **Sessions**: Isolated session storage
- **Config overrides**: Model, tools, sandbox, skills per agent

**Config schema**: `src/config/zod-schema.agents.ts`

```json
{
  "agents": {
    "list": [
      { "id": "main", "workspace": "~/.openclaw/workspace" },
      { "id": "family", "workspace": "~/.openclaw/workspace-family" },
      { "id": "support", "workspace": "~/.openclaw/workspace-support" }
    ]
  }
}
```

### 2. Sub-Agent Spawning

Agents can dynamically spawn isolated sub-agents via `sessions_spawn` tool.

**Key files:**
- `src/agents/tools/sessions-spawn-tool.ts` — Spawn logic
- `src/agents/subagent-registry.ts` — Lifecycle management
- `src/agents/subagent-announce.ts` — Result announcement

**Features:**
- Parallel execution in dedicated sessions
- Configurable timeout (default 60 min), model, thinking level
- Results automatically announced back to parent
- Cross-agent spawning via allowlist
- Async execution with auto-archive

### 3. Concurrency Control & Message Queue

- **Lane-based queuing**: Serializes per session
- **Global concurrency cap**: 4 main agents, 8 sub-agents (configurable)
- **Queue modes**: `steer`, `followup`, `collect`, `steer-backlog`, `interrupt`

**Docs**: `docs/concepts/agent-loop.md`, `docs/concepts/queue.md`

### 4. Message Routing & Agent Bindings

Different channels/groups route to different agents via bindings:

```json
{
  "bindings": [
    { "agentId": "family", "match": { "channel": "whatsapp", "peer": { "kind": "group" } } }
  ]
}
```

### 5. Per-Agent Tool Policy & Sandboxing

- Tool allow/deny rules per agent
- Docker container-level isolation per agent
- Session-scoped vs agent-scoped vs shared sandbox modes

**Docs**: `docs/tools/multi-agent-sandbox-tools.md`

---

## Workflow Support: Skill-Chain Orchestration

OpenClaw is **not** a DAG workflow engine, but supports workflows through **skill chaining**.

### PR Workflow Example (`.agents/skills/PR_WORKFLOW.md`)

Three-step sequential workflow:
1. **`review-pr`** — Code review, security checks, test analysis
2. **`prepare-pr`** — Rebase, fix findings, run gates
3. **`merge-pr`** — Verify and merge

Maintainer checkpoints between steps with structured output.

### Skills System (54+ Built-in Skills)

Located in `skills/`, covering GitHub, Slack, Discord, Notion, Spotify, and more. Agents invoke skills as needed.

---

## Capability Matrix

| Capability | Status | Notes |
|-----------|--------|-------|
| Multiple parallel agents | Supported | Sub-agent spawn + concurrency control |
| Inter-agent communication | Supported | `sessions_send` + result announcement |
| Message routing to agents | Supported | Channel/group-based bindings |
| Agent isolation (workspace/sandbox) | Supported | Independent workspace + Docker sandbox |
| Per-agent tool policies | Supported | Allow/deny configuration |
| Sequential workflows (skill chains) | Supported | PR workflow and similar patterns |
| DAG/graph workflow engine | Not supported | No declarative DAG orchestrator |
| Visual workflow editor | Not supported | No GUI workflow builder |
| Conditional branching/loops | Not supported | No declarative flow control |

---

## Key Architecture Files

| File | Purpose |
|------|---------|
| `src/agents/agent-scope.ts` | Agent scope resolution & workspace mapping |
| `src/agents/subagent-registry.ts` | Sub-agent lifecycle & run tracking |
| `src/agents/subagent-announce.ts` | Result announcement & formatting |
| `src/agents/pi-embedded-runner.ts` | Embedded pi-mono runtime |
| `src/agents/openclaw-tools.ts` | Tool factory & creation |
| `src/agents/tools/sessions-spawn-tool.ts` | Sub-agent spawning |
| `src/config/zod-schema.agents.ts` | Agent config validation |
| `src/config/types.agents.ts` | Agent type definitions |

---

## Conclusion

OpenClaw provides **robust multi-agent orchestration** natively: parallel execution, routing, isolation, and inter-agent communication. Its workflow model is skill-chain-based rather than DAG-based, making it well-suited for personal assistant use cases but not a replacement for general-purpose workflow engines like LangGraph or Temporal.
