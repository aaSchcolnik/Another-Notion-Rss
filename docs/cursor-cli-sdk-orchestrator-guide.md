# Cursor CLI & SDK Orchestrator Guide

> **Purpose:** Everything you need to delegate work from an external AI orchestrator (Claude, Codex, Grok, custom agents, etc.) to Cursor's coding agent via the **CLI** or **TypeScript SDK**.
>
> **Last updated:** July 2026 — based on official Cursor docs, CLI changelog, and community reports.

---

## Table of Contents

1. [Mental Model](#1-mental-model)
2. [Prerequisites: Install & Auth](#2-prerequisites-install--auth)
3. [Billing & API Keys](#3-billing--api-keys)
4. [CLI Overview for Orchestrators](#4-cli-overview-for-orchestrators)
5. [Headless / Print Mode (Primary Orchestration Path)](#5-headless--print-mode-primary-orchestration-path)
6. [Output Formats & Parsing](#6-output-formats--parsing)
7. [Model Selection](#7-model-selection)
8. [Sessions, Resume & Multi-Turn Delegation](#8-sessions-resume--multi-turn-delegation)
9. [Modes, Worktrees & Cloud Handoff](#9-modes-worktrees--cloud-handoff)
10. [Permissions, Sandbox & Unattended Runs](#10-permissions-sandbox--unattended-runs)
11. [Subagents (Delegation Inside Cursor)](#11-subagents-delegation-inside-cursor)
12. [ACP — Agent Client Protocol](#12-acp--agent-client-protocol)
13. [MCP, Rules, Skills & Hooks](#13-mcp-rules-skills--hooks)
14. [TypeScript SDK](#14-typescript-sdk)
15. [Cloud Agents REST API](#15-cloud-agents-rest-api)
16. [Orchestration Patterns](#16-orchestration-patterns)
17. [Reference: CLI Commands & Flags](#17-reference-cli-commands--flags)
18. [Limitations & Gotchas](#18-limitations--gotchas)
19. [Official Documentation Index](#19-official-documentation-index)

---

## 1. Mental Model

### What Cursor CLI is

- The CLI binary is **`agent`** (installed to `~/.local/bin/agent`), not the desktop `cursor` app.
- It runs the **same coding agent** as the Cursor IDE: file edits, shell, search, MCP tools, rules, subagents, sandbox.
- An external orchestrator does **not** talk to Cursor's models directly. It **invokes** Cursor's agent, which then uses Cursor's model routing and tool harness.

### The delegation flow

```
Your orchestrator (Claude / Codex / custom)
        │
        ▼
  Invoke Cursor (shell, SDK, API, or ACP)
        │
        ▼
  Cursor agent runs with selected model + tools
        │
        ▼
  Result returned (text, JSON, stream, PR, artifacts)
        │
        ▼
  Orchestrator continues with parsed output
```

### What "delegate to Grok 4.5" actually means

You are **not** routing your orchestrator to xAI's API. You are telling Cursor's agent to use **Grok 4.5 as its model** inside Cursor's harness:

```bash
agent -p --model "grok-4.5" "Investigate flaky auth tests"
```

Grok 4.5 is a Cursor first-party model (jointly trained with SpaceXAI). It draws from the **first-party usage pool**, not the third-party API pool. **Not available in the EU** per Cursor docs.

### Integration tiers (simple → advanced)

| Tier | Mechanism | Best for |
|------|-----------|----------|
| 1 | `agent -p` shell invocation | Occasional one-shot delegation |
| 2 | `agent -p` + `--resume` | Multi-turn delegated workflows |
| 3 | Custom subagents (`.cursor/agents/`) | Specialist roles with pinned models |
| 4 | `agent acp` (JSON-RPC over stdio) | Streaming, permissions, custom clients |
| 5 | `@cursor/sdk` (TypeScript) | Production orchestrators, agent pools |
| 6 | Cloud Agents REST API | Async, PR-generating, webhook-driven work |
| 7 | MCP orchestrator servers | Tool-based delegation from within agent chats |

---

## 2. Prerequisites: Install & Auth

### Installation

```bash
# macOS, Linux, WSL
curl https://cursor.com/install -fsS | bash

# Windows (PowerShell)
irm 'https://cursor.com/install?win32=true' | iex

# Verify & update
agent --version
agent update
```

Add `~/.local/bin` to your `PATH` if needed.

### Authentication (pick one)

#### Option A: Browser login (interactive / local dev)

```bash
agent login
agent status

# Headless login (SSH, containers)
NO_OPEN_BROWSER=1 agent login
# Open the printed URL in a browser on another device
```

#### Option B: API key (automation / orchestrators)

```bash
# Generate key: cursor.com/dashboard → API Keys
# (Some flows also use Dashboard → Integrations)

export CURSOR_API_KEY="your_key_here"

agent --api-key "$CURSOR_API_KEY" -p "your task"
```

API keys authenticate as your Cursor account. Usage bills against your **existing subscription pools** — not a separate API product.

### Auth status check

```bash
agent status          # text
agent status --format json
agent about
```

---

## 3. Billing & API Keys

### Cursor API key ≠ provider API key

| Key type | Where | Billing |
|----------|-------|---------|
| **Cursor user API key** | Dashboard → API Keys | Your Cursor subscription usage pools |
| **BYOK** (OpenAI, Anthropic, etc.) | Settings → Models | Billed by the provider directly |
| **Service account API key** | Team settings | Team/org account |

### Subscription usage pools (individual plans)

Two separate pools, reset monthly:

| Pool | Models | Pro included |
|------|--------|--------------|
| **First-party** | Auto, Composer 2.5, Grok 4.5 | Generous included usage |
| **API** | Specific third-party models (Claude, GPT, etc.) | $20/mo (Pro), $70 (Pro Plus), $400 (Ultra) |

When you exceed included usage → **on-demand usage** on the same Cursor billing account.

### What requires a paid plan

- **CLI with `agent login`** — tied to your Cursor account (paid plans have agent limits; Free is limited)
- **Cursor user API key** — available on paid accounts; Cloud Agents API is beta on **all plans**
- **SDK** — available to all users; bills same as CLI/Cloud Agents

### SDK key restrictions

- User API keys and service account keys: **supported**
- Team Admin API keys: **not yet supported** in SDK

---

## 4. CLI Overview for Orchestrators

### Interactive vs headless

| Mode | Command | Use case |
|------|---------|----------|
| Interactive | `agent` or `agent "prompt"` | Human-in-the-loop |
| Headless | `agent -p "prompt"` | Orchestrator / CI / scripts |

### Agent modes

| Mode | Flag / command | Behavior |
|------|----------------|----------|
| **Agent** | default | Full tool access (read, write, shell, MCP) |
| **Plan** | `--plan`, `--mode=plan` | Design approach before coding; read-only planning |
| **Ask** | `--mode=ask` | Read-only exploration, no file edits |

```bash
agent -p --mode=ask "Explain the auth flow" --trust
agent -p --plan "Design a migration strategy for the database layer"
```

### Cloud Agent handoff (async)

In interactive mode, prefix a message with `&` to push work to a Cloud Agent:

```bash
agent
& refactor the auth module and add comprehensive tests
# Continue locally; pick up at cursor.com/agents
```

---

## 5. Headless / Print Mode (Primary Orchestration Path)

This is the **simplest and most portable** way for any orchestrator to delegate work.

### Basic invocation

```bash
export CURSOR_API_KEY="..."

agent -p \
  --workspace /path/to/repo \
  --model "composer-2.5" \
  --trust \
  --force \
  --output-format json \
  "Fix the failing test in tests/auth/login.test.ts"
```

### Critical flags for orchestrators

| Flag | Purpose |
|------|---------|
| `-p` / `--print` | Non-interactive; prints result and exits |
| `--workspace <path>` | Pin repository root |
| `--model <id>` | Select model (run `agent models` for IDs) |
| `--trust` | Skip workspace trust prompt (headless only) |
| `--force` / `--yolo` | Auto-approve tool/shell commands (required for unattended) |
| `--output-format text\|json\|stream-json` | Control response shape |
| `--stream-partial-output` | Character-level streaming (with `stream-json`) |
| `--resume <chatId>` | Continue a prior session |
| `--continue` | Resume most recent session |
| `--api-key` / `CURSOR_API_KEY` | Auth for automation |
| `--approve-mcps` | Auto-approve MCP servers |
| `--sandbox enabled\|disabled` | Control command sandboxing |
| `--worktree [name]` | Run in isolated git worktree |
| `--add-dir <path>` | Multi-root workspace (repeatable) |

### Minimal orchestrator shell wrapper

```bash
#!/usr/bin/env bash
set -euo pipefail

REPO="${1:?repo path}"
TASK="${2:?task prompt}"
MODEL="${3:-}"  # optional; omit for account default

ARGS=(
  -p
  --workspace "$REPO"
  --trust
  --force
  --output-format json
)

[[ -n "$MODEL" ]] && ARGS+=(--model "$MODEL")

RESULT=$(agent "${ARGS[@]}" "$TASK")
echo "$RESULT"

# Extract final text (requires jq)
echo "$RESULT" | jq -r '.result'
```

### Codex / Claude orchestrator prompt pattern

When your orchestrator has shell access, instruct it:

> "To delegate coding work to Cursor, run:
> `agent -p --workspace $REPO --trust --force --output-format json --model <model> "<task>"`
> Parse the JSON `result` field and `session_id` for follow-ups."

---

## 6. Output Formats & Parsing

### `text` (default)

Final assistant message only. Cleanest for simple pipelines.

```bash
agent -p --output-format text "Summarize README.md"
```

Example output:
```
The command to rebase onto main is `git rebase --onto main HEAD~3`.
```

### `json`

Single JSON object on success. Best for orchestrators.

```json
{
  "type": "result",
  "subtype": "success",
  "is_error": false,
  "duration_ms": 5234,
  "duration_api_ms": 5234,
  "result": "<full assistant text>",
  "session_id": "c6b62c6f-7ead-4fd6-9922-e952131177ff",
  "request_id": "10e11780-df2f-45dc-a1ff-4540af32e9c0"
}
```

```bash
RESULT=$(agent -p --output-format json "your task")
SESSION=$(echo "$RESULT" | jq -r '.session_id')
TEXT=$(echo "$RESULT" | jq -r '.result')
```

On failure: non-zero exit code, error on stderr, no well-formed JSON.

### `stream-json`

NDJSON event stream. One JSON object per line.

**Key event types:**

| Event | When |
|-------|------|
| `system` / `init` | Session start; includes `model`, `session_id`, `cwd` |
| `user` | Your prompt |
| `assistant` | Complete message segments |
| `tool_call` / `started` | Tool invocation begins |
| `tool_call` / `completed` | Tool result |
| `result` / `success` | Terminal event with full `result` |

**Streaming partial output** (`--stream-partial-output`):

Only `assistant` events with `timestamp_ms` present and `model_call_id` absent contain **new** text deltas. Skip duplicates (pre-tool-call flushes and final flushes).

```bash
agent -p \
  --output-format stream-json \
  --stream-partial-output \
  --trust --force \
  "Analyze project structure" | while IFS= read -r line; do
    type=$(echo "$line" | jq -r '.type')
    case "$type" in
      assistant)
        ts=$(echo "$line" | jq -r '.timestamp_ms // empty')
        mcid=$(echo "$line" | jq -r '.model_call_id // empty')
        if [[ -n "$ts" && -z "$mcid" ]]; then
          echo "$line" | jq -r '.message.content[0].text'
        fi
        ;;
      result) echo "$line" | jq -r '.result' ;;
    esac
  done
```

---

## 7. Model Selection

### Discover available models

```bash
agent models
agent --list-models
```

Model availability is **account-specific**. Do not hardcode slugs — always discover at runtime.

### Select a model

```bash
# CLI
agent -p --model "grok-4.5" "task"
agent -p --model "claude-4.6-sonnet-medium" "task"
agent -p --model "composer-2.5" "task"

# Interactive shortcuts (not for headless)
# /grok, /opus, /composer, /fast
```

### Model pools

| Model family | Usage pool |
|--------------|------------|
| Auto, Composer 2.5, Grok 4.5 | First-party pool |
| Claude, GPT, Gemini, etc. | API pool (token-priced) |

### Subagent model pinning

In `.cursor/agents/my-agent.md`:

```markdown
---
name: grok-investigator
description: Deep codebase analysis. Use for complex investigations.
model: grok-4.5
---
You are a specialist investigator...
```

Model field options: `inherit` (parent's model) or a specific model ID. Supports parameter syntax:

```markdown
model: claude-opus-4-8[effort=high,context=300k]
model: composer-2.5[fast=false]
```

### Known limitations

- CLI model list is a **subset** of IDE models (some models intentionally CLI-excluded, e.g. certain Haiku variants).
- Subagents have had bugs falling back to Composer instead of configured model — pinning `model:` in frontmatter is the reliable fix.
- `auto` model had regression issues in some CLI versions; prefer explicit model IDs for orchestrators.
- Grok 4.5: not available in EU.

---

## 8. Sessions, Resume & Multi-Turn Delegation

### Why sessions matter for orchestrators

Each `agent -p` call can return a `session_id`. Your orchestrator can chain turns without re-sending full context.

### Resume a session

```bash
# First delegation
RESULT=$(agent -p --output-format json "Analyze auth module")
SESSION=$(echo "$RESULT" | jq -r '.session_id')

# Follow-up delegation
agent -p --resume="$SESSION" --trust --force --output-format json \
  "Now implement the fix you proposed"

# Or resume latest
agent --continue -p "continue where you left off"
agent resume
agent ls    # list prior chats
```

### Create empty chat (for explicit session management)

```bash
agent create-chat   # returns chat ID
```

### Orchestrator multi-turn pattern

```
Turn 1: Orchestrator → agent -p "investigate X"     → parse result + session_id
Turn 2: Orchestrator → agent -p --resume=ID "fix"   → parse result
Turn 3: Orchestrator → agent -p --resume=ID "test"  → done
```

---

## 9. Modes, Worktrees & Cloud Handoff

### Git worktrees (isolated branches per task)

Run the agent in a separate worktree so the orchestrator's main checkout stays clean:

```bash
agent -p --worktree auth-fix \
  --workspace ~/src/my-app \
  --trust --force \
  "Fix flaky auth test and open a PR"

# Worktrees live under ~/.cursor/worktrees/<repo>/<name>/
```

| Flag | Purpose |
|------|---------|
| `--worktree [name]` | Create/use named worktree |
| `--worktree-base <ref>` | Base branch (default: HEAD) |
| `--skip-worktree-setup` | Skip `.cursor/worktrees.json` setup scripts |

### Multi-root workspaces

```bash
agent --add-dir /path/to/frontend --add-dir /path/to/backend -p "coordinate API changes"
```

### Cloud handoff (async, long-running)

| Method | How |
|--------|-----|
| Interactive `&` prefix | `& refactor auth and add tests` |
| Cloud Agents API | `POST /v1/agents` (see Section 15) |
| SDK cloud runtime | `Agent.create({ cloud: { ... } })` |

Cloud agents run on Cursor VMs, can auto-create PRs, survive orchestrator disconnect.

---

## 10. Permissions, Sandbox & Unattended Runs

### The unattended run checklist

For orchestrators running without human approval:

```bash
agent -p \
  --trust \          # skip workspace trust
  --force \          # auto-approve commands (alias: --yolo)
  --approve-mcps \   # auto-approve MCP servers
  "task"
```

### Auto-review mode (middle ground)

Between allowlist and "run everything":

```bash
agent --auto-review -p "task"
# Or: /auto-review in interactive, or permissions.json allow/block rules
```

Auto-review flow: allowlisted → sandboxed → classifier decides → or asks approval.

### Sandbox

```bash
agent --sandbox enabled -p "task"
agent sandbox enable
agent sandbox run --network ls   # run one command in sandbox
```

### Sudo in CLI

Commands needing `sudo` show a masked password prompt (interactive). For headless orchestrators, avoid sudo-dependent tasks or pre-configure passwordless sudo for specific commands.

### Credential store for containers

```bash
export AGENT_CLI_CREDENTIAL_STORE=file
# Stores credentials in owner-only file (no macOS Keychain)
```

---

## 11. Subagents (Delegation Inside Cursor)

Subagents let the **Cursor parent agent** delegate to specialists. Your external orchestrator delegates *to Cursor*; Cursor then may delegate internally.

### Built-in subagents (automatic)

| Subagent | Purpose |
|----------|---------|
| `explore` | Codebase search and analysis |
| `bash` | Shell command sequences |
| `browser` | Browser automation via MCP |

### Custom subagents

**File location (precedence: project > user):**

| Scope | Path |
|-------|------|
| Project | `.cursor/agents/`, `.claude/agents/`, `.codex/agents/` |
| User | `~/.cursor/agents/`, `~/.claude/agents/`, `~/.codex/agents/` |

**Format:**

```markdown
---
name: security-auditor
description: Security specialist. Use when implementing auth or handling sensitive data.
model: grok-4.5
readonly: true
is_background: false
---

You are a security expert auditing code for vulnerabilities.
When invoked:
1. Identify security-sensitive code paths
2. Check for injection, XSS, auth bypass
3. Report findings by severity
```

### Invoking subagents from CLI

```bash
# Explicit invocation in prompt
agent -p --trust --force \
  "Use /security-auditor to review the payment module"

agent -p "Have the verifier subagent confirm tests pass"
```

### Parallel subagents

```
agent -p "Review API changes and update docs in parallel"
```

The agent sends multiple Task tool calls in one message. Requires CLI version with Task tool (fixed ~June 2026; run `agent update`).

### Foreground vs background

| Mode | `is_background` | Behavior |
|------|-----------------|----------|
| Foreground | `false` (default) | Blocks until complete; returns result |
| Background | `true` | Returns immediately; runs independently |

Background output: `~/.cursor/subagents/`

### Resume subagents

```bash
agent -p "Resume agent abc123 and analyze remaining test failures"
```

### Cloud subagents (desktop)

- `/in-cloud` — next task runs as cloud subagent on its own VM/branch
- `/babysit` — cloud agent iterates on a PR remotely

---

## 12. ACP — Agent Client Protocol

For orchestrators needing **bidirectional** communication (streaming, permissions, multi-turn without re-spawning).

### Start ACP server

```bash
agent acp
# Or pre-authenticated:
agent --api-key "$CURSOR_API_KEY" acp
```

### Transport

- **stdio** JSON-RPC 2.0
- Newline-delimited JSON (one message per line)
- Client writes to stdin; server writes to stdout; logs on stderr

### Session flow

```
1. initialize
2. authenticate (methodId: "cursor_login", or pre-auth via API key)
3. session/new  (or session/load)
4. session/prompt
5. Handle session/update (streaming)
6. Handle session/request_permission → respond allow-once | allow-always | reject-once
7. Optionally session/cancel
```

### Modes via ACP

- `agent` — full tool access
- `plan` — read-only planning
- `ask` — Q&A, no edits

### Cursor extension methods

| Method | Type | Purpose |
|--------|------|---------|
| `cursor/ask_question` | Blocking | Multiple-choice questions |
| `cursor/create_plan` | Blocking | Plan approval |
| `cursor/update_todos` | Notification | Todo updates |
| `cursor/task` | Notification | Subagent task completion |
| `cursor/generate_image` | Notification | Image generation |

### Minimal Node.js ACP client

```javascript
import { spawn } from "node:child_process";
import readline from "node:readline";

const agent = spawn("agent", ["acp"], {
  stdio: ["pipe", "pipe", "inherit"],
  env: { ...process.env, CURSOR_API_KEY: process.env.CURSOR_API_KEY },
});

let nextId = 1;
const pending = new Map();

function send(method, params) {
  const id = nextId++;
  agent.stdin.write(JSON.stringify({ jsonrpc: "2.0", id, method, params }) + "\n");
  return new Promise((resolve, reject) => pending.set(id, { resolve, reject }));
}

function respond(id, result) {
  agent.stdin.write(JSON.stringify({ jsonrpc: "2.0", id, result }) + "\n");
}

const rl = readline.createInterface({ input: agent.stdout });
rl.on("line", (line) => {
  const msg = JSON.parse(line);

  if (msg.id && (msg.result || msg.error)) {
    const waiter = pending.get(msg.id);
    if (!waiter) return;
    pending.delete(msg.id);
    msg.error ? waiter.reject(msg.error) : waiter.resolve(msg.result);
    return;
  }

  if (msg.method === "session/update") {
    const update = msg.params?.update;
    if (update?.sessionUpdate === "agent_message_chunk" && update.content?.text) {
      process.stdout.write(update.content.text);
    }
    return;
  }

  if (msg.method === "session/request_permission") {
    respond(msg.id, { outcome: { outcome: "selected", optionId: "allow-once" } });
  }
});

const init = async () => {
  await send("initialize", {
    protocolVersion: 1,
    clientCapabilities: { fs: { readTextFile: false, writeTextFile: false }, terminal: false },
    clientInfo: { name: "orchestrator-acp-client", version: "1.0.0" },
  });
  await send("authenticate", { methodId: "cursor_login" });
  const { sessionId } = await send("session/new", { cwd: process.cwd(), mcpServers: [] });
  const result = await send("session/prompt", {
    sessionId,
    prompt: [{ type: "text", text: "Say hello in one sentence." }],
  });
  console.log(`\n[stopReason=${result.stopReason}]`);
};

init().finally(() => { agent.stdin.end(); agent.kill(); });
```

### When to use ACP vs `-p`

| Need | Use |
|------|-----|
| One-shot task, parse final result | `agent -p` |
| Real-time streaming to orchestrator UI | ACP or `stream-json` |
| Permission gating per tool call | ACP |
| Simplest integration from any language | `agent -p` (shell) |
| Custom IDE/editor integration | ACP |

---

## 13. MCP, Rules, Skills & Hooks

### MCP (Model Context Protocol)

CLI auto-detects `.cursor/mcp.json` and `~/.cursor/mcp.json`.

```bash
agent mcp list
agent mcp list-tools <server>
agent mcp login <server>
agent mcp enable <server>
agent mcp disable <server>
```

For unattended runs: `--approve-mcps`

**Cloud agents:** MCP from team dashboard config, not local session MCP.

### Rules

- `.cursor/rules/` — project rules (auto-loaded)
- `AGENTS.md`, `CLAUDE.md` at project root — also applied

### Skills

- `.cursor/skills/` or skill directories
- `/skill-name` in interactive CLI
- `user-invocable: false` in frontmatter hides from `/` menu but model can still use

### Hooks

`.cursor/hooks.json` — observe/control agent loop:

- Session start/end
- Pre/post tool use
- Subagent lifecycle
- Stop hooks with follow-up loops

Hooks are file-based only (no programmatic per-run callback). Useful for logging, guardrails, and orchestration policy.

### Permissions

`permissions.json` — allow/block rules for tools, combined with `--force`, `--auto-review`, and team policies.

---

## 14. TypeScript SDK

For production orchestrators beyond shell wrappers.

### Install

```bash
npm install @cursor/sdk
```

### Quick start (local)

```typescript
import { Agent } from "@cursor/sdk";

const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2.5" },
  local: { cwd: process.cwd() },
});

const run = await agent.send("Summarize this repository");
const result = await run.wait();
console.log(result.text);
```

### Runtimes

| Runtime | Config key | Where it runs |
|---------|------------|---------------|
| **Local** | `local: { cwd }` | Agent loop in your Node process; files on disk |
| **Cloud** | `cloud: { repos, ... }` | Cursor-hosted VM; survives disconnect |

> "Local" means local agent loop, not local model. All inference goes through Cursor's hosted models.

### Cloud agent

```typescript
const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "grok-4.5" },
  cloud: {
    repos: [{ url: "https://github.com/you/repo", startingRef: "main" }],
    autoCreatePR: true,
    envVars: { DEPLOY_TOKEN: "short-lived-secret" },
  },
});

const run = await agent.send("Add README with setup instructions");
for await (const event of run.stream()) {
  console.log(event);
}
const result = await run.wait();
console.log(result.git);  // branches, PR URLs
```

### Per-run overrides

```typescript
// Model override (sticky after send)
await agent.send("Quick task", {
  model: { id: "grok-4.5" },
});

// Per-run cloud env vars (cloud only)
await agent.send("Deploy", {
  cloud: { envVars: { TOKEN: "rotated-token" } },
});

// Per-run custom tools (local only)
await agent.send("Check status", {
  local: {
    customTools: {
      get_status: {
        description: "Get deployment status",
        inputSchema: { type: "object", properties: { svc: { type: "string" } } },
        async execute({ svc }) {
          return `Service ${svc} is healthy.`;
        },
      },
    },
  },
});
```

### Subagents via SDK

```typescript
const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2.5" },
  local: { cwd: process.cwd() },
  agents: {
    "grok-reviewer": {
      description: "Deep review on Grok 4.5",
      prompt: "Review code for correctness and edge cases.",
      model: { id: "grok-4.5" },
    },
    "test-writer": {
      description: "Writes tests for code changes.",
      prompt: "Write comprehensive tests.",
      model: "inherit",
    },
  },
});

await agent.send("Have grok-reviewer audit src/auth/").then((r) => r.wait());
```

Also picks up `.cursor/agents/*.md` from the repo. Inline definitions override file-based.

### Dispatcher pattern (agent pool)

```typescript
import { Agent, type SDKAgent } from "@cursor/sdk";

const agents = new Map<string, SDKAgent>();

async function getAgent(key: string, savedId?: string): Promise<SDKAgent> {
  const existing = agents.get(key);
  if (existing) return existing;

  const agent = savedId
    ? await Agent.resume(savedId, { apiKey: process.env.CURSOR_API_KEY! })
    : await Agent.create({
        apiKey: process.env.CURSOR_API_KEY!,
        model: { id: "composer-2.5" },
        local: { cwd: process.cwd() },
      });

  agents.set(key, agent);
  return agent;
}

async function delegate(repoKey: string, prompt: string) {
  const agent = await getAgent(repoKey);
  const run = await agent.send(prompt);
  return run.wait();
}
```

Route by repo, ticket, user, etc. Use `Agent.resume()` after process restarts.

### Resume & persistence

```typescript
// Capture ID from first call
const agent = await Agent.create({ ... });
const id = agent.agentId;  // "agent-..." local, "bc-..." cloud

// Later
const resumed = await Agent.resume(id, { apiKey: process.env.CURSOR_API_KEY! });
```

Local stores: SQLite (default) or JSONL (`JsonlLocalAgentStore`).

### One-shot helper

```typescript
import { Agent } from "@cursor/sdk";

const result = await Agent.prompt({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2.5" },
  local: { cwd: process.cwd() },
  prompt: "Fix the typo in README.md",
});
// Creates, runs, disposes — no second turn
```

### Discover models

```typescript
import { Cursor } from "@cursor/sdk";

const models = await Cursor.models.list({ apiKey: process.env.CURSOR_API_KEY! });
```

### Stream events (SDKMessage types)

| Type | Content |
|------|---------|
| `system` | Init metadata, model, tools |
| `user` | Prompt |
| `assistant` | Model text + tool calls |
| `tool_use` | Tool invocation (running → completed) |
| `status` | Cloud lifecycle (CREATING, RUNNING, etc.) |
| `usage` | Token counts per turn |
| `result` | Final outcome |

### SDK vs CLI for orchestrators

| Factor | CLI (`agent -p`) | SDK |
|--------|------------------|-----|
| Language | Any (shell out) | TypeScript (Python SDK also exists) |
| Setup | Just `agent` binary | `npm install @cursor/sdk` |
| Multi-turn | `--resume` | `Agent.resume()`, `agent.send()` |
| Streaming | `stream-json` | `run.stream()`, `onDelta` |
| Subagents | `.cursor/agents/` files | Inline `agents: {}` + files |
| Cloud PRs | Cloud API or `&` handoff | `cloud: { autoCreatePR: true }` |
| Custom tools | MCP only | `local.customTools` (local only) |
| Agent pools | Manual session management | Dispatcher pattern built-in |

---

## 15. Cloud Agents REST API

For async, fire-and-forget delegation. Public beta.

### Auth

```bash
# Basic auth (API key as username, empty password)
curl https://api.cursor.com/v1/me -u "$CURSOR_API_KEY:"

# Or Bearer
curl https://api.cursor.com/v1/me -H "Authorization: Bearer $CURSOR_API_KEY"
```

Generate key: Dashboard → API Keys. User keys or service account keys.

### Create an agent

```bash
curl -X POST https://api.cursor.com/v1/agents \
  -u "$CURSOR_API_KEY:" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": { "text": "Fix flaky auth tests in tests/auth/" },
    "model": { "id": "grok-4.5" },
    "repos": [{
      "url": "https://github.com/you/repo",
      "startingRef": "main"
    }],
    "autoCreatePR": true,
    "customSubagents": [{
      "name": "grok-investigator",
      "description": "Deep analysis specialist",
      "prompt": "Investigate root cause and report with evidence.",
      "model": "grok-4.5"
    }]
  }'
```

### Key request fields

| Field | Purpose |
|-------|---------|
| `prompt.text` | Task instruction (required) |
| `prompt.images` | Up to 5 images (base64 or URL) |
| `model.id` | Model from `GET /v1/models` |
| `model.params` | Per-model options (reasoning effort, fast, etc.) |
| `repos[]` | GitHub repos to clone |
| `repos[].prUrl` | Work on existing PR |
| `workOnCurrentBranch` | Push to existing branch vs new `cursor/...` branch |
| `autoCreatePR` | Open PR when done |
| `envVars` | Session-scoped secrets (encrypted, deleted with agent) |
| `mcpServers[]` | Inline MCP definitions |
| `customSubagents[]` | Named subagents with own prompts/models |
| `mode` | `agent` (default) or `plan` |
| `agentId` | Client-supplied ID for idempotent creates |

### List models

```bash
curl https://api.cursor.com/v1/models -u "$CURSOR_API_KEY:"
```

### Poll status & usage

```bash
# Agent status
curl https://api.cursor.com/v1/agents/bc-<id> -u "$CURSOR_API_KEY:"

# Per-run token usage
curl https://api.cursor.com/v1/agents/bc-<id>/usage -u "$CURSOR_API_KEY:"
```

### Orchestrator async pattern

```
1. POST /v1/agents → get agent.id + agent.url
2. Poll GET /v1/agents/{id} until terminal status
3. Fetch PR link from response git.branches[]
4. Optionally GET /usage for cost tracking
```

---

## 16. Orchestration Patterns

### Pattern 1: Shell delegate (simplest)

**Orchestrator:** Claude Code, Codex, or any agent with shell access.

```
Orchestrator decides task needs Cursor
  → runs: agent -p --trust --force --output-format json --model <id> "<task>"
  → parses JSON result + session_id
  → continues planning with result text
```

**Pros:** Zero dependencies, any language, works today.
**Cons:** Process-per-call overhead; limited streaming control.

### Pattern 2: Multi-turn shell delegate

```
Turn 1: agent -p ... "investigate"  → session_id
Turn 2: agent -p --resume=ID "fix"  → session_id
Turn 3: agent -p --resume=ID "verify"
```

**Pros:** Context preserved across turns without orchestrator holding code context.
**Cons:** Sequential only; orchestrator must manage session IDs.

### Pattern 3: Specialist routing via subagents

```
Orchestrator → agent -p "Use /grok-investigator for root cause, then /test-writer for coverage"
```

Define specialists in `.cursor/agents/` with pinned models and descriptions.

**Pros:** Model-per-role without orchestrator knowing model IDs.
**Cons:** Delegation decisions made by Cursor parent agent, not your orchestrator.

### Pattern 4: Worktree isolation per task

```
Orchestrator spawns parallel shell calls:
  agent -p --worktree task-a --trust --force "task A" &
  agent -p --worktree task-b --trust --force "task B" &
  wait
```

**Pros:** Parallel isolated branches.
**Cons:** Orchestrator merges/reviews PRs separately.

### Pattern 5: SDK dispatcher (production)

```typescript
// Orchestrator service in TypeScript
const result = await delegate("repo:my-app", "Fix auth bug");
// Routes to pooled Agent, resumes sessions, streams events
```

**Pros:** Agent pools, typed streaming, cloud/local, custom tools.
**Cons:** TypeScript/Node dependency.

### Pattern 6: Cloud API (async PR factory)

```
Orchestrator → POST /v1/agents → poll → PR link returned
```

**Pros:** Survives disconnect; full VM; auto-PR.
**Cons:** Higher latency; cloud-only; beta API.

### Pattern 7: ACP client (streaming UI)

```
Orchestrator process spawns `agent acp`
  → JSON-RPC session/prompt
  → streams session/update to orchestrator UI
  → handles session/request_permission
```

**Pros:** Full bidirectional control.
**Cons:** Must implement JSON-RPC client.

### Pattern 8: MCP orchestrator server

Wrap SDK in an MCP server (e.g. `cursor-agent-orchestrator-mcp`) so a parent agent calls tools:

| Tool | Purpose |
|------|---------|
| `propose_plan` | Turn goal into JSON plan |
| `confirm_plan` | Gate before execution |
| `execute_plan` | Spawn parallel SDK agents |
| `stream_plan` | Merged event stream |
| `get_subagent_result` | Per-agent result + PR |

**Pros:** Tool-native delegation from within any MCP-capable agent.
**Cons:** Extra MCP server to run.

### Pattern 9: Event-driven (Automations)

Configure at cursor.com/automations:

- Triggers: cron, GitHub PR, Slack, webhooks, Linear, PagerDuty
- Agent runs in cloud with chosen model
- Can auto-create PRs, comment, send Slack

**Pros:** No orchestrator code needed for recurring workflows.
**Cons:** Less dynamic than programmatic delegation.

---

## 17. Reference: CLI Commands & Flags

### Commands

| Command | Description |
|---------|-------------|
| `agent [prompt]` | Start interactive agent (default) |
| `agent -p [prompt]` | Headless / print mode |
| `agent login` | Browser authentication |
| `agent logout` | Clear credentials |
| `agent status` | Auth status |
| `agent about` | Version, system, account info |
| `agent models` | List available models |
| `agent update` | Update CLI |
| `agent ls` | List prior chats |
| `agent resume` | Resume latest chat |
| `agent create-chat` | Create empty chat, return ID |
| `agent acp` | Start ACP server (stdio JSON-RPC) |
| `agent mcp` | MCP server management |
| `agent sandbox` | Sandbox configuration |
| `agent worker start` | Self-hosted cloud worker |

### Global flags

| Flag | Description |
|------|-------------|
| `-p, --print` | Non-interactive output |
| `--output-format text\|json\|stream-json` | Output format |
| `--stream-partial-output` | Token-level streaming |
| `--model <id>` | Model selection |
| `--mode plan\|ask` | Agent mode |
| `--plan` | Shorthand for `--mode=plan` |
| `--resume [chatId]` | Resume session |
| `--continue` | Resume latest |
| `--api-key` | API key auth |
| `--trust` | Trust workspace (headless) |
| `--force, --yolo` | Auto-approve commands |
| `--auto-review` | Auto-review approval mode |
| `--sandbox enabled\|disabled` | Sandbox mode |
| `--approve-mcps` | Auto-approve MCP |
| `--workspace <path>` | Workspace directory |
| `--worktree [name]` | Git worktree isolation |
| `--worktree-base <ref>` | Worktree base ref |
| `--add-dir <path>` | Add directory to workspace |
| `-w, --worktree` | Alias for worktree |
| `-v, --version` | Version |
| `--list-models` | List models |

### Environment variables

| Variable | Purpose |
|----------|---------|
| `CURSOR_API_KEY` | API key for headless auth |
| `CURSOR_AUTH_TOKEN` | Alternative auth token |
| `NO_OPEN_BROWSER=1` | Print login URL instead of opening browser |
| `AGENT_CLI_CREDENTIAL_STORE=file` | File-based cred store (containers) |

---

## 18. Limitations & Gotchas

### CLI

- [ ] Model list in CLI ≠ IDE model list (intentional restrictions on some models)
- [ ] `auto` model had regression in some versions — use explicit model IDs
- [ ] Subagents require recent CLI with Task tool (`agent update`)
- [ ] Subagent model inheritance bugs reported — pin `model:` in frontmatter
- [ ] Grok 4.5 not available in EU
- [ ] Headless runs need `--trust` + `--force` for full autonomy
- [ ] `sudo` prompts block headless runs
- [ ] Concurrent CLI processes had config corruption bugs (fixed July 2026)

### SDK

- [ ] Team Admin API keys not supported
- [ ] `local.customTools` — local agents only
- [ ] `cloud.envVars` — cloud only; not for public repos
- [ ] Inline `mcpServers` not persisted across `Agent.resume()` — pass again or use file config
- [ ] `Agent.prompt()` is one-shot only (no second turn)

### Cloud API

- [ ] Public beta — APIs may change
- [ ] `envVars` rolling out — verify on first run
- [ ] Rate limits per team

### Billing

- [ ] API key auth uses same subscription pools — not unlimited
- [ ] BYOK (provider keys) is separate billing from Cursor subscription
- [ ] Max Mode consumes API pool faster
- [ ] Teams: Cursor Token Rate ($0.25/M tokens) on non-Auto third-party models

---

## 19. Official Documentation Index

| Topic | URL |
|-------|-----|
| CLI overview | https://cursor.com/docs/cli/overview |
| CLI installation | https://cursor.com/docs/cli/installation |
| Using Agent in CLI | https://cursor.com/docs/cli/using |
| Headless CLI | https://cursor.com/docs/cli/headless |
| CLI parameters | https://cursor.com/docs/cli/reference/parameters |
| CLI output formats | https://cursor.com/docs/cli/reference/output-format |
| CLI authentication | https://cursor.com/docs/cli/reference/authentication |
| CLI changelog | https://cursor.com/docs/cli/changelog |
| ACP | https://cursor.com/docs/cli/acp |
| Subagents | https://cursor.com/docs/subagents |
| Models & pricing | https://cursor.com/docs/models |
| Cursor APIs overview | https://cursor.com/docs/api |
| Cloud Agents API | https://cursor.com/docs/cloud-agent/api/endpoints |
| TypeScript SDK | https://cursor.com/docs/sdk/typescript |
| Automations | https://cursor.com/docs/automations |
| BYOK (provider keys) | https://cursor.com/help/models-and-usage/api-keys |
| SDK changelog / release | https://cursor.com/changelog/sdk-release |
| SDK cookbook (examples) | https://github.com/cursor/cookbook |

---

## Quick-Start Checklist for Orchestrator Authors

- [ ] Install CLI: `curl https://cursor.com/install -fsS | bash`
- [ ] Generate API key: Dashboard → API Keys
- [ ] Set `export CURSOR_API_KEY=...`
- [ ] Discover models: `agent models`
- [ ] Test headless: `agent -p --trust --force --output-format json "echo project structure"`
- [ ] Add `.cursor/agents/` specialists if using subagent routing
- [ ] Configure `.cursor/mcp.json` if agents need external tools
- [ ] For production: evaluate `@cursor/sdk` dispatcher or Cloud API
- [ ] Parse `session_id` from JSON for multi-turn workflows
- [ ] Monitor usage on Cursor dashboard (same pools as IDE)

---

*This guide is intended for orchestrator authors integrating Cursor as a delegated coding agent. For the latest behavior, always cross-check the official docs linked above — the CLI ships frequently (see changelog).*
