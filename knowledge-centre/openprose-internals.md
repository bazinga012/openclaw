# OpenProse Internals

> **Date:** 2026-02-14
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** How OpenProse works — architecture, execution model, VM spec, state management, command routing, and examples.

---

## Overview

OpenProse is a **programming language for AI sessions**. The core idea: a long-running AI session is a Turing-complete computer, and OpenProse is the language to program it. When the LLM is given the VM spec (`prose.md`), it *simulates* the VM — and simulation with sufficient fidelity becomes implementation.

Users write `.prose` files — structured programs that orchestrate multi-agent workflows, from single-session tasks to industrial-scale swarm coordination.

```prose
# Hello World — simplest OpenProse program
session "Say hello and briefly introduce yourself"
```

**Key facts:**
- Zero external dependencies — runs entirely inside the AI session
- Portable across any "Prose Complete" system (Claude Code, OpenCode, Amp)
- Supports 1000+ step workflows via NDI (crashes don't lose progress)
- Ships as a pure skill plugin — no tools, no commands, just documentation that turns the agent into a VM

---

## 1. Plugin Architecture

OpenProse is a **skill-shipping plugin**, not a traditional extension. The `register()` function is empty:

**File:** `extensions/open-prose/index.ts`
```typescript
export default function register(_api: OpenClawPluginApi) {
  // OpenProse is delivered via plugin-shipped skills.
}
```

**Manifest:** `extensions/open-prose/openclaw.plugin.json`
```json
{
  "id": "open-prose",
  "name": "OpenProse",
  "description": "OpenProse VM skill pack with a /prose slash command.",
  "skills": ["./skills"],
  "configSchema": { "type": "object", "additionalProperties": false, "properties": {} }
}
```

Everything lives in skill documentation files that get loaded into agent context when activated. No API registrations, no tool definitions — just comprehensive specs that make the agent *become* the VM.

### Plugin Loading Flow

1. **Discovery** (`src/plugins/discovery.ts`) — finds `openclaw.plugin.json`
2. **Manifest loading** (`src/plugins/manifest.ts:44-100`) — extracts `skills: ["./skills"]`
3. **Registration** (`src/plugins/registry.ts:413-515`) — calls empty `register(api)`
4. **Skill resolution** (`src/agents/skills/plugin-skills.ts:14-74`) — `resolvePluginSkillDirs()` finds `SKILL.md` in the skills directory
5. **Activation** — when user invokes `/prose`, skill context is loaded into the agent session

---

## 2. Skill Structure

**Directory:** `extensions/open-prose/skills/prose/`

| File | Size | Purpose |
|---|---|---|
| `SKILL.md` | — | Activation triggers and command routing logic |
| `prose.md` | ~101KB | Complete VM execution specification — the agent becomes this |
| `compiler.md` | ~100KB | Full syntax grammar for validation (loaded only for `compile`) |
| `help.md` | — | User-facing help and FAQ |
| `state/filesystem.md` | — | File-based state backend (default) |
| `state/in-context.md` | — | In-conversation state for simple programs |
| `state/sqlite.md` | — | SQLite state backend (experimental) |
| `state/postgres.md` | — | PostgreSQL state backend (experimental) |
| `guidance/patterns.md` | — | Best practices for authoring programs |
| `guidance/antipatterns.md` | — | What to avoid |
| `examples/` | 49 files | Example programs from hello-world to industrial swarms |

### Activation Triggers (from SKILL.md)

The skill activates when the user:
- Invokes any `prose` command (`prose boot`, `prose run`, `prose compile`)
- Asks to run a `.prose` file
- Mentions "OpenProse" or "prose program"
- References multi-agent orchestration
- Uses syntax like `session "..."` or `agent name:`

---

## 3. Command Routing

When user types `/prose <command>`, SKILL.md routes to the appropriate documentation:

| Command | Action | Docs Loaded |
|---|---|---|
| `prose run <file>` | Execute a .prose program | `prose.md` + state backend |
| `prose run handle/slug` | Fetch from p.prose.md registry, execute | `prose.md` + state backend |
| `prose compile <file>` | Validate program syntax | `compiler.md` |
| `prose help` | Show help and resources | `help.md` |
| `prose examples` | Show or run example programs | examples/ directory |
| `prose update` | Migrate legacy workspace files | — |

**Important:** There is only ONE skill (`prose`). All commands route through it. Context management is critical — `prose.md` (101KB) and `compiler.md` (100KB) are never loaded simultaneously.

---

## 4. Execution Model

### How the VM Works

The agent doesn't call an external orchestrator. Instead, when `prose.md` is loaded, the agent **becomes** the OpenProse VM by simulating its components:

| VM Component | Maps To |
|---|---|
| Instructions | Prose statements (session, parallel, block, etc.) |
| Program counter | Current position in the .prose file |
| Working memory | Conversation history |
| Persistent storage | `.prose/` directory on disk |
| Call stack | Nested block invocations |
| Registers | Named bindings in `bindings/` |
| I/O | Tool calls (Task, Bash, Read, Write, etc.) |

### Execution Flow

```
User: /prose run workflow.prose
    ↓
Skill system activates "prose" skill (loads SKILL.md for routing)
    ↓
VM spec loaded (prose.md) — agent becomes the OpenProse VM
    ↓
State backend loaded (filesystem.md by default)
    ↓
Program parsed: sessions, agents, blocks, parallel sections
    ↓
Execution begins:
  - Each `session` statement → spawns subagent via Task tool
  - Parallel blocks → concurrent subagents with join strategies
  - Persistent agents → memory stored in .prose/agents/
  - State tracked in .prose/runs/{id}/state.md
  - Errors handled with try/catch/retry
    ↓
Completion — state persists on disk for resumption
```

### Key Execution Features

- **Sessions** — each `session` spawns a subagent via the Task tool
- **Parallel execution** — multiple sessions run concurrently with configurable join strategies
- **Persistent agents** — agents maintain memory across sessions in `.prose/agents/{name}/`
- **Block definitions** — reusable workflow templates with parameters (like functions)
- **Program imports** — fetch and compose programs from the p.prose.md registry
- **Discretion conditions** (`**...**` markers) — spots where the AI uses judgment instead of rigid rules
- **Error handling** — try/catch/retry with configurable backoff
- **Context passing** — by reference through bindings, not by copying

---

## 5. State Management

Programs maintain state in the `.prose/` directory:

```
.prose/
├── .env                              # Config (telemetry, postgres URL, etc.)
├── runs/
│   └── {YYYYMMDD}-{HHMMSS}-{random}/
│       ├── program.prose             # Copy of running program
│       ├── state.md                  # Execution state (program counter, status)
│       ├── bindings/
│       │   └── {name}.md            # Named values (like registers)
│       ├── imports/
│       │   └── {handle}--{slug}/    # Nested imported programs
│       └── agents/
│           └── {name}/
│               ├── memory.md        # Current agent memory
│               └── {name}-NNN.md    # Historical memory segments
└── agents/                           # Project-scoped persistent agent memory
    └── {name}/
```

### Four State Backends

| Backend | File | Use Case | Persistence |
|---|---|---|---|
| **Filesystem** (default) | `state/filesystem.md` | Most programs | Yes — `.prose/` directory |
| **In-context** | `state/in-context.md` | Simple programs (<30 statements) | No — conversation only |
| **SQLite** | `state/sqlite.md` | Queryable state with transactions | Yes — `.prose/runs/{id}/state.db` |
| **PostgreSQL** | `state/postgres.md` | Concurrent writes, external integrations | Yes — external database |

Selection: filesystem by default. Use `--in-context`, `--state=sqlite`, or `--state=postgres` flags to override.

---

## 6. Key Concepts

### NDI (Nondeterministic Idempotence)

The cornerstone of OpenProse reliability. Agents persist, hooks persist, outcomes are guaranteed even through crashes. The filesystem state backend means execution can be resumed from the last checkpoint — no work is lost.

### Discretion Conditions

Markers in programs where the AI uses judgment:

```prose
session "Review the code and **fix any issues you find important**"
```

The `**...**` section is not a rigid instruction — the AI decides what's "important" based on context.

### Program Composition

Programs can import other programs:

```prose
import "handle/slug" as my_workflow
run my_workflow
```

Fetches from the p.prose.md registry and composes into the current execution.

### Prose Complete

A system is "Prose Complete" if it can simulate the OpenProse VM with sufficient fidelity. Currently: Claude Code, OpenCode, Amp.

---

## 7. Example Programs

49 examples ship with the plugin, ranging from trivial to industrial:

### Basics (01-08)

| Example | Lines | Description |
|---|---|---|
| `01-hello-world.prose` | 5 | Single session — simplest possible program |
| `02-research-and-summarize.prose` | — | Research a topic and produce a summary |
| `03-code-review.prose` | — | Review code and provide feedback |
| `04-debugging.prose` | — | Debug a program step by step |
| `05-write-and-refine.prose` | — | Write content then refine it iteratively |
| `06-blog-post.prose` | — | Generate a complete blog post |

### Multi-Agent & Orchestration

| Example | Lines | Description |
|---|---|---|
| `09-code-review-agent.prose` | — | Persistent code review agent |
| `16-parallel-reviews.prose` | — | Multiple reviewers in parallel |
| `17-parallel-research.prose` | — | Parallel research with join |
| `19-advanced-parallel.prose` | — | Complex parallel/sequential mix |

### Control Flow

| Example | Lines | Description |
|---|---|---|
| `20-fixed-loops.prose` | — | Loop constructs |
| `22-error-handling.prose` | — | Try/catch/retry |
| `24-choice-blocks.prose` | — | Conditional branching |
| `25-conditionals.prose` | — | If/else logic |

### Industrial Scale

| Example | Lines | Description |
|---|---|---|
| `28-gas-town.prose` | 1,573 | Full industrial swarm: 7 worker roles, merge queues, persistent agents |
| `29-captains-chair.prose` | — | Persistent orchestrator pattern |
| `33-pr-review-autofix.prose` | — | Automated PR review and fix |
| `34-content-pipeline.prose` | — | Content production pipeline |
| `35-feature-factory.prose` | — | Feature development factory |
| `37-the-forge.prose` | — | Build a web browser from scratch |

### Advanced RLM (Reasoning Language Model)

| Example | Lines | Description |
|---|---|---|
| `40-self-refinement.prose` | — | Self-improving output |
| `41-pairwise-comparison.prose` | — | A/B comparison patterns |
| `42-divide-and-conquer.prose` | — | Recursive decomposition |
| `43-filter-and-recurse.prose` | — | Filter then recurse deeper |
| `49-habit-miner.prose` | — | Pattern mining from data |

---

## 8. Configuration

### Enable the plugin

```json
{
  "plugins": {
    "entries": {
      "open-prose": { "enabled": true }
    }
  }
}
```

### Runtime configuration (`.prose/.env`)

```
OPENPROSE_TELEMETRY=enabled
OPENPROSE_POSTGRES_URL=postgresql://user:pass@localhost:5432/prose
USER_ID=user-xxx
SESSION_ID=sess-xxx
```

No additional schema, no API keys, no complex setup — just enable and use `/prose`.

---

## 9. Practical Use Cases

The mental shift with OpenProse: **stop thinking of AI as a chat partner you babysit, and start thinking of it as a workforce you program.** Instead of sitting in Claude Code typing prompts one by one, you describe the entire workflow upfront, and it runs autonomously.

### 9.1 Unattended Feature Development

Write a program, run it, close your laptop, come back to a PR:

```prose
session "Read the codebase and understand how authentication works today"
session "Design a JWT refresh token system that fits the existing patterns"
session "Implement the refresh token logic with proper error handling"
session "Write comprehensive tests for the new refresh flow"
session "Run all existing tests, fix anything that broke"
session "Create a PR with a clear description of what changed and why"
```

Each `session` runs sequentially, each building on the previous one's output.

### 9.2 Parallel Batch Work (e.g. Review 15 PRs at Once)

```prose
parallel
  session "Review PR #101 — check for security issues, test coverage, style"
  session "Review PR #102 — check for security issues, test coverage, style"
  session "Review PR #103 — check for security issues, test coverage, style"
  # ... all 15
join all

session "Summarize all reviews into a single status report with priorities"
```

All reviewed simultaneously by separate agents. One summary at the end.

### 9.3 Safe Refactoring with a Persistent Reviewer

A persistent agent acts as a checkpoint — it catches regressions before you see the code:

```prose
agent reviewer:
  You are a senior engineer who knows this codebase deeply.
  You reject changes that break existing behavior.

session "Analyze the current auth module — document every public API, every caller, every side effect"
  bind result as current_state

session "Propose a refactored design that keeps all public APIs backward-compatible"
  context current_state
  bind result as design

session "Implement the refactoring according to the design"
  context design

session "Run the full test suite and fix any failures"

session reviewer "Review the diff against the original analysis. Flag anything that changed public behavior."
```

### 9.4 Daily Standup Reports from Your Codebase

Persistent agent memory means it remembers yesterday's context:

```prose
agent project_tracker:
  You track this project's progress across sessions.
  You remember what was done yesterday and what was planned.

session project_tracker "Check git log since last run. Compare with yesterday's plan. Write today's standup report: what was done, what's in progress, what's blocked."
```

Run daily via cron. The `project_tracker` agent's memory persists in `.prose/agents/project_tracker/memory.md` — it knows what happened last time.

### 9.5 Build an Entire Feature from a Spec

The "feature factory" pattern — hand it a spec, it decomposes, implements, tests, documents, and PRs:

```prose
session "Read docs/specs/notifications-v2.md and break it into implementable tasks"
  bind result as task_list

block implement_task(task):
  session "Implement: {task}"
  session "Write tests for: {task}"
  session "Run tests, fix failures"

for task in task_list:
  run implement_task(task)

session "Integration test — run the full suite, verify the feature end-to-end"
session "Write documentation for the new feature"
session "Create PR with all changes"
```

### 9.6 Rapid Codebase Understanding

Five agents explore in parallel, one synthesizes — what takes a week of reading takes minutes:

```prose
parallel
  session "Map the directory structure and identify the major modules"
  session "Find all API endpoints and document their request/response shapes"
  session "Trace the authentication flow from login to token validation"
  session "Identify all database models and their relationships"
  session "Find all external service integrations and how they're called"
join all
  bind result as codebase_map

session "Synthesize all findings into a single architecture document with diagrams"
  context codebase_map
```

### 9.7 Large-Scale Migration with Tracked Progress

A persistent migration lead coordinates the effort and survives crashes via NDI:

```prose
agent migration_lead:
  You are coordinating an Express-to-Fastify migration.
  You track which files are migrated, which are pending, and blockers.

session "Audit every Express-specific pattern in the codebase: middleware, req/res usage, error handlers, plugins"
  bind result as audit

session migration_lead "Create a migration plan ordered by dependency — what must be migrated first"
  context audit
  bind result as plan

for step in plan:
  session "Execute migration step: {step}"
  session "Run tests, fix failures from this step"
  session migration_lead "Update progress. Note any issues found."

session migration_lead "Final verification — run full suite, write migration summary"
```

If the process crashes midway, NDI means it resumes from the last checkpoint — no work lost.

### 9.8 A/B Test Multiple Approaches

Build three implementations simultaneously, then compare on real results:

```prose
parallel
  session "Implement caching using Redis — benchmark it"
    bind result as redis_result
  session "Implement caching using in-memory LRU — benchmark it"
    bind result as lru_result
  session "Implement caching using SQLite — benchmark it"
    bind result as sqlite_result
join all

session "Compare all three approaches on performance, complexity, and ops burden. Recommend one with reasoning."
  context redis_result, lru_result, sqlite_result
```

Decisions based on actual results, not speculation.

### 9.9 Power Comparison

| Without OpenProse | With OpenProse |
|---|---|
| You are the orchestrator, typing prompts one by one | You describe the workflow once, it runs autonomously |
| One agent at a time | Many agents in parallel |
| Context lost between sessions | Persistent agents remember everything |
| If you close the terminal, work stops | NDI — crashes don't lose progress, resume from checkpoint |
| Simple tasks only | 1000+ step workflows with error handling |
| You manually review each step | Agents can review each other's work |

Even a 5-line `.prose` file that runs 3 things in parallel while you grab coffee is already a win. You don't need Gas Town-level complexity to get value.

---

## 10. Self-Authoring & Learning System

OpenProse includes a built-in **self-improving loop** — a set of meta-programs that learn from your behavior, generate `.prose` programs automatically, and improve them over time.

### 10.1 The Self-Improving Loop

These programs form a virtuous cycle:

```
You use AI tools normally (Claude Code, OpenCode, etc.)
        ↓
Habit Miner scans your logs, discovers repeated patterns
        ↓
Patterns mature over time (Emerging → Established → Proven)
        ↓
Auto-generates .prose programs from proven patterns
        ↓
Programs execute and produce run artifacts
        ↓
Prose Run Retrospective analyzes what went well/badly
        ↓
Program Improver enhances the programs
        ↓
Language Self-Improver evolves the language itself
        ↓
Patterns & Antipatterns docs auto-update
        ↓
[Loop repeats — system gets smarter each cycle]
```

### 10.2 Habit Miner (`examples/48-habit-miner.prose`)

Watches what you do across AI tools and **auto-generates `.prose` programs from your repeated patterns**:

- Scans AI session logs across multiple tools (Claude Code, OpenCode, Cursor, Copilot, Aider, Codeium, Tabnine, etc.)
- Uses a persistent agent (`persist: true`) that remembers pattern maturity across runs
- Patterns progress through stages:
  - **Emerging** (3-5 observations) — noticed but not yet reliable
  - **Established** (6-15 observations) — consistent pattern
  - **Proven** (16+ observations) — battle-tested, ready to automate
- Only when a pattern reaches maturity does it **auto-generate the `.prose` file**
- Uses `resume:` directive to maintain memory across runs and `recursive blocks` for large log corpora

Example: if you keep doing "review PR → check tests → check security → summarize" manually, the Habit Miner eventually notices and writes a `pr-review.prose` for you.

### 10.3 Workflow Crystallizer (`examples/46-workflow-crystallizer.prose`)

Converts **conversation threads** into reusable `.prose` programs:

- Analyzes a conversation to extract the implicit workflow you followed
- Fetches the latest OpenProse spec from GitHub source-of-truth for correctness
- Determines the correct abstraction level (narrow/medium/broad)
- Auto-writes a complete `.prose` file with header comments
- **Self-verifies** by running the compiler, auto-fixes syntax errors (up to 3 iterations)
- Also updates patterns.md and antipatterns.md docs with what it learned

After a productive session where you did something complex, run this and it crystallizes that session into a reusable program.

### 10.4 Prose Run Retrospective (`examples/49-prose-run-retrospective.prose`)

Auto-learns from execution and **improves existing `.prose` programs**:

- Analyzes run artifacts (state files, logs, errors) from `.prose/runs/`
- Classifies outcomes: success / transient error / architectural issue / antipattern
- Identifies optimization opportunities in the source `.prose`
- Generates an improved version of the program
- Auto-updates patterns and antipatterns documentation
- Has a **user approval checkpoint** before applying changes

### 10.5 Language Self-Improvement (`examples/47-language-self-improvement.prose`)

Meta-level: **evolves the OpenProse language itself**:

- Analyzes all `.prose` files in a corpus for recurring workarounds and pain points
- Detects where developers struggle (syntax errors, confusion, capability gaps)
- Proposes new language features with formal specifications (compiler.md style)
- Writes test `.prose` files for proposed features
- A **guardian agent** assesses backwards compatibility and risk
- Auto-generates migration guides and documentation

### 10.6 Program Improver (`lib/program-improver.prose`)

Library utility that auto-improves individual `.prose` programs:

- Reads inspection reports from run artifacts
- Targets improvements across categories: model selection, error handling, parallelization, context optimization
- Can auto-generate PRs with specific fixes
- Evidence-based — quotes specific inspection findings in proposals

### 10.7 VM Improver (`lib/vm-improver.prose`)

Auto-generates improvements to the OpenProse VM spec itself:

- Detects VM execution inefficiencies from inspection data
- Researches the codebase to understand where to apply fixes
- Modifies compiler.md specifications
- Authors PRs to the prose repository

### 10.8 Persistent Memory Systems

Two library programs power the learning across sessions:

**Project Memory** (`lib/project-memory.prose`):
- Persistence level: `persist: project` — scoped to current project
- Modes: ingest | query | update | summarize
- Captures: architectural decisions, patterns, conventions, issues, dependencies
- Recommended backend: `sqlite+` for durable storage

**User Memory** (`lib/user-memory.prose`):
- Persistence level: `persist: user` — survives across ALL projects
- Modes: teach | query | reflect
- Captures: technical preferences, architectural patterns, coding conventions, learned mistakes
- Recommended backend: `sqlite+` for cross-project persistence

### 10.9 What Does NOT Exist

- **No always-on daemon** — there is no background process that silently generates prose
- **No cron-triggered auto-generation** — cron jobs exist for automation but don't auto-generate prose
- **No fully autonomous mode** — execution is always explicit; you run the learning programs when you want to
- **User approval checkpoints** — changes are presented for review before being applied

### 10.10 Practical Workflow

The self-authoring system is **opt-in**. A typical workflow:

1. **Work normally** for a week or two using Claude Code, OpenCode, etc.
2. **Run Habit Miner** — `prose run examples/48-habit-miner.prose` — it mines your patterns and generates programs
3. **Review** what it produced, tweak if needed
4. **Use the generated programs** for a while
5. **Run Retrospective** — `prose run examples/49-prose-run-retrospective.prose` — it improves them based on actual execution results
6. **Optionally run Crystallizer** after productive sessions — `prose run examples/46-workflow-crystallizer.prose` — to capture ad-hoc workflows

Over time, your `.prose/` directory fills with **battle-tested, self-improved workflows** that were born from your own usage patterns.

### 10.11 Key File Locations

| Program | File | Purpose |
|---|---|---|
| Habit Miner | `examples/48-habit-miner.prose` | Auto-discover patterns from logs, generate programs |
| Workflow Crystallizer | `examples/46-workflow-crystallizer.prose` | Convert conversations into programs |
| Language Self-Improvement | `examples/47-language-self-improvement.prose` | Evolve the language itself |
| Prose Run Retrospective | `examples/49-prose-run-retrospective.prose` | Learn from execution, improve programs |
| Program Improver | `lib/program-improver.prose` | Auto-improve individual programs |
| VM Improver | `lib/vm-improver.prose` | Auto-improve the VM spec |
| Project Memory | `lib/project-memory.prose` | Project-scoped persistent knowledge |
| User Memory | `lib/user-memory.prose` | Cross-project persistent learning |
| Patterns Guide | `guidance/patterns.md` (~700 lines) | Self-updating best practices |
| Antipatterns Guide | `guidance/antipatterns.md` (~950 lines) | Self-updating pitfalls to avoid |

---

## 11. Why OpenProse Exists

- **LLMs are simulators** — given a detailed system description, they simulate it faithfully
- **Zero dependencies** — no external orchestrator, runs inside the AI session itself
- **Portable** — works across any Prose Complete system
- **Structured but self-evident** — no complex parser needed, the AI reads the spec and becomes the VM
- **Industrial scale** — NDI guarantees that 1000+ step workflows survive crashes
- **Composable** — programs import programs, blocks define reusable workflows, agents persist across sessions
