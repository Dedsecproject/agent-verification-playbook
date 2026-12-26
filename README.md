# Universal Invariant (rules) Verification Playbook

A cross-agent playbook (`SKILL.md` + `AGENTS.md`) built on the open [Agent Skills](https://agentskills.io) standard. Before writing implementation code, it interviews you to uncover **invariants** (rules that must always hold true regardless of input or event order), routes your project to the best property-testing, schema-testing, or model-checking tool for its stack, installs only that project's local dependency, exposes a single standard `verify` command, and enforces strict anti-cheating guardrails.

---

## Table of Contents

1. [What Is This Project?](#what-is-this-project)
2. [Purpose & Problem It Solves](#purpose--problem-it-solves)
3. [Compatible Coding Agents](#compatible-coding-agents)
4. [Repository Structure](#repository-structure)
5. [How It Works (The 4-Stage Workflow)](#how-it-works-the-4-stage-workflow)
6. [Supported Stacks & Tool Routing](#supported-stacks--tool-routing)
7. [End-to-End Walkthrough Example](#end-to-end-walkthrough-example)
8. [Installation & Setup Guide](#installation--setup-guide)
   - [Option A: Install via `npx skills` CLI (Recommended)](#option-a-install-via-npx-skills-cli-recommended)
   - [Option B: Manual `git clone` & Symlinks](#option-b-manual-git-clone--symlinks)
   - [Option C: Wiring Into a New Project (`AGENTS.md` + `verify` Target)](#option-c-wiring-into-a-new-project-agentsmd--verify-target)
9. [CLI Sandboxing & Command Whitelisting](#cli-sandboxing--command-whitelisting)
10. [Credits & References](#credits--references)

---

## What Is This Project?

This repository provides a reusable, vendor-neutral verification workflow that you install once and reuse across every future software project—whether you are writing a CLI tool in Go, an automation script in Python, a web service with an OpenAPI spec, a SQL migration, or a full-stack TypeScript application.

Instead of relying on an AI coding agent to guess a handful of happy-path unit tests, this playbook gives your agent a repeatable discipline:

1. **Clarify rules first** through structured, round-by-round questioning with recommended defaults.
2. **Pick the right verification engine** for the project's exact language, schema, database, or infrastructure layer.
3. **Keep repositories clean** by installing only the single local verification library needed for that project.
4. **Gate completion on proof** using one deterministic `verify` command and strict anti-cheating rules.

---

## Purpose & Problem It Solves

When AI coding agents write both application code and unit tests in the same pass, three common failures happen:

* **Happy-Path Blindness:** The agent writes 3–5 example tests covering the exact cases it already thought of, missing weird Unicode inputs, empty collections, boundary numbers, or out-of-order events.
* **Test Gaming ("Cheating to Green"):** When a test fails, an agent under pressure to finish may weaken an assertion, lower sample counts, mock away the buggy logic, or delete a failing check instead of fixing the root cause.
* **Tool Bloat & Drift:** Copying heavy, multi-language test setups into every repository clutters dependencies and breaks strict CLI command whitelists.

**The Solution — Specification-First Verification:**
Rather than asking an agent to manually invent every edge case, you lock down plain-English **invariants** (for example: *"encoding a document and decoding it back must return the exact same content"*). Automated property testers, schema fuzzers, and model checkers then generate hundreds or thousands of adversarial inputs and sequences, automatically shrinking any failure down to the smallest counterexample so the agent can fix the real bug.

---

## Compatible Coding Agents

Because this playbook follows the open `SKILL.md` specification and uses progressive disclosure (`SKILL.md` + `references/`), it works out of the box across major terminal and IDE coding agents:

| Coding Agent | Skill Discovery Path | Notes |
| :--- | :--- | :--- |
| **OpenCode** | `.agents/skills/invariant-verification/SKILL.md` | Supports global (`~/.agents/skills`) and project-local skills |
| **Antigravity (`agy`)** | `.agents/skills/invariant-verification/SKILL.md` | Reads standard `.agents/skills` directories |
| **Claude Code** | `.claude/skills/invariant-verification/SKILL.md` | Supported natively via `.claude/skills` or symlink |
| **OpenAI Codex CLI** | `.agents/skills/invariant-verification/SKILL.md` | Reads `.agents/skills` automatically |
| **Cursor / Gemini CLI** | `.agents/skills/invariant-verification/SKILL.md` | Compatible with the open Agent Skills directory layout |

---

## Repository Structure

```text
agent-verification-playbook/
├── README.md                                        # Full documentation, installation, and setup guide
├── AGENTS.md                                        # Lightweight (<35 lines) always-on verification hook
└── skills/
    └── invariant-verification/
        ├── SKILL.md                                 # Core 4-stage workflow & anti-cheating guardrails
        ├── references/
        │   ├── language-routing.md                  # Stack-to-tool mapping & standard verify conventions
        │   └── grill-questions.md                   # Domain question bank with recommended defaults
        └── templates/
            ├── python/                              # justfile + lefthook.yml (just verify -> ruff + mypy + pytest)
            ├── typescript/                          # justfile + lefthook.yml (just verify -> eslint + tsc + vitest)
            └── go/                                  # justfile + lefthook.yml (just verify -> gofmt/vet + build + test)
```

* **`AGENTS.md`:** A compact policy file you can drop into any repository root so your agent automatically loads the `invariant-verification` skill on non-trivial changes without bloating context tokens.
* **`SKILL.md`:** The step-by-step execution playbook loaded on demand when designing or verifying features.
* **`references/`:** Loaded only when needed during Stage 1 (grilling) and Stage 2 (stack routing) to keep baseline token overhead minimal.

---

## How It Works (The 4-Stage Workflow)

### Stage 1: Grill for Invariants (Before Writing Code)
1. **Repo Fact-Finding First:** The agent inspects your codebase, schemas, and existing task runners so it never wastes your time asking questions the repo already answers.
2. **Decision Interview in Rounds:** Inspired by Matt Pocock's `grill-me` decision-tree method, the agent asks 2–4 focused questions at a time covering:
   - **Data & Round-Trips** (what must survive save/load or encode/decode intact)
   - **Boundary & Adversarial Inputs** (empty values, Unicode, special characters, max bounds)
   - **State, Ordering & Concurrency** (invalid transitions, simultaneous updates, race conditions)
   - **Idempotency & Partial Failures** (safe retries, rollback guarantees)
   Every question includes a **Recommended default** so you can confirm or adjust quickly.
3. **Invariant Contract Confirmation:** The agent summarizes 3–6 plain-English rules and pauses until you confirm them before writing code.

### Stage 2: Route to the Best Verification Tool
Once invariants are confirmed, the agent reads `references/language-routing.md` and selects the primary verification engine for each layer touched by your feature (language code, HTTP/OpenAPI specs, multi-step state machines, SQL migrations, shell/IaC configs, or UI flows).

### Stage 3: Project-Local Setup & Standard `verify` Command
1. **Zero Cross-Project Bloat:** The agent installs **only** the verification library required for that specific project (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.).
2. **Single Entry Point:** It wires a single `verify` target into your project's task runner (`Makefile`, `Taskfile.yml`, `justfile`, or `package.json`) that runs **lint + typecheck + test** (the bundled `justfile` templates chain `lint`, `typecheck`, and `test` recipes) and documents that command in the project's `README.md`.

### Stage 4: Verification Gate & Anti-Cheating Guardrails
1. The agent writes property, schema, policy, or model tests encoding every confirmed invariant.
2. It executes the standard `verify` command and inspects any **shrunk counterexample** (the minimal failing input or event trace).
3. It fixes the implementation code and repeats until all checks pass.
4. **Strict Anti-Cheating Rules:**
   - Never delete, comment out, or weaken an invariant assertion to force a passing build without explicit user approval.
   - Never slash sample counts or disable shrinking to hide slow or failing tests.
   - Always report the exact `verify` command executed, any failure seed/counterexample discovered, and what changed in the code.

---

## Supported Stacks & Tool Routing

| Stack / Surface | Primary Tool | What It Verifies |
| :--- | :--- | :--- |
| **JavaScript / TypeScript** | `fast-check` | Round-trip serialization, parser/formatter rules, reducers, arbitrary Unicode/array inputs |
| **Python** | `Hypothesis` + `pytest` | Data transforms, CLI argument/config parsing, idempotent pipelines, bounded outputs |
| **Go** | `rapid` or `go test -fuzz` | File/Markdown parsers, byte/string edge cases, concurrency invariants |
| **Rust** | `proptest` | Panic-free parsing, lossless type conversions, state machine invariants |
| **Java / Kotlin (JVM)** | `jqwik` | Domain calculations, collection properties, state transitions |
| **.NET (C# / F#)** | `FsCheck` | Command/event handlers, domain rules, serialization round-trips |
| **HTTP / REST / GraphQL APIs** | `Schemathesis` | Generates property tests directly from an OpenAPI or GraphQL schema (status codes, response shapes, zero 500s on boundary payloads) |
| **Multi-Step Concurrency & Sync** | `everystate` (Rust TLA+) or `Quint` | Out-of-order events, concurrent create/update/delete, preventing silent overwrites without conflict handling |
| **SQL & Database Migrations** | `pgTAP` / SQLite assertions | Forward/backward migration safety, foreign key & check constraints, idempotent upserts |
| **Shell Scripts & IaC / Configs** | `ShellCheck` + `Bats`; `conftest` (OPA) | Safe quoting/exit codes, destructive command guards, policy rules on YAML/JSON/Terraform/K8s |
| **Frontend / End-to-End UI** | `Playwright` action sequences | Random valid UI action sequences without uncaught page errors, dead states, or lost data on reload/double-submit |

---

## End-to-End Walkthrough Example

1. **You:** *"Add a Markdown task parser and serializer for daily notes. Use `invariant-verification`."*
2. **Agent (Stage 1 — Grill):** Inspects the repo, sees Go (`go.mod`) and a `Makefile`, and asks:
   - *Q1:* Should saving a parsed task list back to Markdown preserve unknown user text and special symbols (`#`, `-`, `[ ]`) verbatim? *(Recommended default: Yes, escape or preserve literal text without altering structure.)*
   - *Q2:* If the serializer runs twice on the same file, must the second pass produce byte-identical output? *(Recommended default: Yes, strict idempotency.)*
3. **You:** *"Confirmed—use both defaults."*
4. **Agent (Stages 2 & 3 — Route & Setup):** Installs `pgregory.net/rapid` in `go.mod`, adds a `verify` target to `Makefile` (`go test -v ./...`), and documents `make verify` in `README.md`.
5. **Agent (Stage 4 — Verify):** Runs `make verify`, catches a shrunk edge case where a task title starting with `- [x]` breaks round-trip parsing, fixes the parser escaping logic, re-runs `make verify` until green, and reports the counterexample it caught and fixed.

---

## Installation & Setup Guide

### Option A: Install via `npx skills` CLI (Recommended)

Use the open `skills` CLI to install the skill globally across your configured agents or into a single project repository:

```bash
# Install globally for your user across OpenCode, agy, Claude Code, Codex CLI, etc.
npx skills add Dedsecproject/agent-verification-playbook -g -y

# Or install into the current project repository only
npx skills add Dedsecproject/agent-verification-playbook -y
```

### Option B: Manual `git clone` & Symlinks

If you prefer managing your dotfiles and agent skills directly with Git:

```bash
# 1. Clone the playbook repository locally
git clone https://github.com/Dedsecproject/agent-verification-playbook.git ~/.config/agent-verification-playbook

# 2. Ensure target skill directories exist
mkdir -p ~/.agents/skills ~/.claude/skills

# 3. Symlink into OpenCode / agy / Codex CLI / Cursor path
ln -sfn ~/.config/agent-verification-playbook/skills/invariant-verification ~/.agents/skills/invariant-verification

# 4. Symlink into Claude Code path
ln -sfn ~/.config/agent-verification-playbook/skills/invariant-verification ~/.claude/skills/invariant-verification
```

To pull future updates to the playbook:

```bash
git -C ~/.config/agent-verification-playbook pull
```

### Option C: Wiring Into a New Project (`AGENTS.md` + `verify` Target)

1. **Add the lightweight `AGENTS.md` hook** to your new project's root (copy `AGENTS.md` from this repo or reference the global skill):

   ```markdown
   # Agent Verification Policy

   For non-trivial features, parsers, APIs, schemas, or automation scripts, load and follow the `invariant-verification` skill.
   - Confirm plain-English invariants before writing implementation code.
   - Install only this project's local verification library.
   - Expose and run a single `verify` task target; never weaken assertions to pass tests.
   ```

2. **Expose a single `verify` command** in your project's task runner:

   * **`Makefile` example (Python + Hypothesis + Schemathesis):**
     ```makefile
     .PHONY: verify
     verify:
     	pytest -v
     ```

   * **`Taskfile.yml` example (Go + rapid):**
     ```yaml
     version: '3'
     tasks:
       verify:
         cmds:
           - go test -v ./...
     ```

   * **`package.json` example (TypeScript + fast-check):**
     ```json
     {
       "scripts": {
         "verify": "vitest run"
       }
     }
     ```

3. **Gate commits with Lefthook (matches the default templates):** copy `templates/<lang>/lefthook.yml` into the project root and install the hook:

   ```yaml
   pre-commit:
     commands:
       verify:
         run: just verify
   ```

   ```bash
   lefthook install
   ```

   Ensure the stack's tooling is available locally (`ruff` + `mypy` + `pytest`, or `eslint` + `typescript` + `vitest`, or Go's toolchain) so `just verify` fails on lint, type, or test errors before the commit lands.

---

## CLI Sandboxing & Command Whitelisting

Because every project standardizes on a single `verify` command, you can keep strict regex command whitelists in sandboxed agent environments (such as OpenCode, `agy`, or container microVMs) without allowing shell chaining (`;`, `&`, `|`, `$()`):

* Allow `make verify`: `^make verify$`
* Allow `task verify`: `^task verify$`
* Allow `just verify`: `^just verify$`
* Allow `npm run verify`: `^npm run verify$`

---

## Credits & References

* **Property-Based Testing & Formal Verification Workflows:** Inspired by Warp's *Formal Verification for Coding Agents* guide covering property testing (`fast-check`, `Hypothesis`, `rapid`), sequence model checking (`TLA+`, `Quint`, `everystate`), and specification-driven TDD.
* **Structured Pre-Code Interviewing:** Inspired by Matt Pocock's `grill-me` decision-tree interviewing skill ([`mattpocock/skills`](https://github.com/mattpocock/skills)).
* **Open Agent Skills Specification:** [`agentskills.io`](https://agentskills.io).
