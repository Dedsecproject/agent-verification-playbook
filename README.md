# Universal Invariant Verification Playbook

A cross-agent playbook (`SKILL.md` + `AGENTS.md`) that grills you for **invariants** (rules that must always hold true regardless of input or event order) before writing code, routes each project to its best verification tool, installs only that project's local test dependency, exposes a single `verify` command, and enforces anti-cheating guardrails.

## Compatible Coding Agents

- **OpenCode** (`.agents/skills/invariant-verification/SKILL.md`)
- **Antigravity (`agy`)** (`.agents/skills/invariant-verification/SKILL.md`)
- **Claude Code** (`.claude/skills/invariant-verification/SKILL.md`)
- **OpenAI Codex CLI** (`.agents/skills/invariant-verification/SKILL.md`)
- **Cursor / Gemini CLI** (`.agents/skills/invariant-verification/SKILL.md`)

## Installation

### Option A: Using `npx skills` CLI

```bash
# Install globally for your user across supported agents
npx skills add Dedsecproject/agent-verification-playbook -g -y

# Or install into a specific project repository
npx skills add Dedsecproject/agent-verification-playbook -y
