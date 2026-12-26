---
name: invariant-verification
description: Grill the user for system invariants before coding, route to stack-specific property/spec/policy testing tools, install only project-local dependencies with a standard verify command, and enforce anti-cheating verification gates across coding agents.
---

# Invariant Verification Workflow

Follow these four stages in order. Never skip directly to implementation on non-trivial changes without user confirmation of the invariants.

## Stage 1: Grill for Invariants (Before Writing Code)

1. **Gather Facts from the Repo:** Read relevant files, schemas, test runners, and task runners yourself. Do not ask the user questions whose answers already exist in the repository.
2. **Ask Decision Questions in Rounds:** Ask small rounds of focused questions (2–4 at a time) covering data round-trips, boundary/malformed inputs, ordering/state transitions, and idempotency. For each question, state a **Recommended default** so the user can accept or override quickly. Use `references/grill-questions.md` for domain prompts.
3. **Produce the Invariant Contract:** Summarize 3–6 clear rules in plain language (for example: *"Round-trip encode/decode preserves semantic content"*, *"Concurrent updates never silently overwrite unseen changes without a conflict record"*).
4. **Pause for Confirmation:** Ask the user to confirm or edit the Invariant Contract before writing implementation or test code.

## Stage 2: Route to the Best Verification Tool

1. Identify every language, schema, database, config/script layer, and UI flow touched by the change.
2. Consult `references/language-routing.md` and select the primary verification tool for each layer.
3. Keep scope proportional: use property/fuzz testing for core logic and data transforms, schema/spec property testing (`Schemathesis`) for HTTP/API specs, model checkers (`everystate` / `Quint` / `TLA+`) for high-risk concurrency/sequences, SQL/policy/script checks for data and infra layers, and action-sequence checks (`Playwright`) for critical UI flows.

## Stage 3: Project-Local Setup & Standard Command

1. Install **only** the selected verification library for this project's stack into the project's local manifest/lockfile.
2. Add or update a single standard verification target (such as `verify` in `Makefile`, `Taskfile.yml`, `justfile`, or `package.json`) that runs the verification suite deterministically. If a matching scaffold template exists (see Output & Scaffold), prefer scaffolding from it.
3. Document that exact command in `README.md` so both human operators and sandboxed agents can run it cleanly without shell chaining.

## Stage 4: Verification Execution Gate & Anti-Cheating Rules

1. Write verification tests encoding every confirmed invariant from Stage 1.
2. Run the standard `verify` command and inspect any shrunk counterexamples (minimal failing inputs or traces).
3. Fix the implementation code and re-run `verify` until all checks pass.
4. **Anti-Cheating Guardrails (Strict):**
   - Never delete, relax, or comment out an invariant check or assertion to make tests pass without asking the user first.
   - Never drastically cut sample counts or disable shrinking just to speed up a failing run; if runtime is slow, report the bottleneck and ask how to bound it.
   - Report the exact `verify` command run, any seed or counterexample found, and what code changed.

## Output & Scaffold

Once the interview finishes and the stack is picked (e.g., Python, TypeScript, Go), scaffold the verification gate:

1. Copy `templates/<lang>/justfile` and `templates/<lang>/lefthook.yml` into the project root. If either file already exists, merge the `verify` recipe / pre-commit hook instead of overwriting, or ask the user first.
2. Append the check rule to the project's `AGENTS.md` (create it if missing):

   > Run `just verify` before declaring any change complete. Never weaken, skip, or delete an assertion to make it pass.

3. Run `lefthook install` to activate the pre-commit hook. If `lefthook` is missing, add it as a project-local dev dependency (see Stage 3).

Each template's `verify` recipe chains `lint`, `typecheck`, and `test` (e.g. `ruff` + `mypy` + `pytest`), so the lefthook pre-commit hook catches style, type, and test failures before the commit. Templates are available for Python, TypeScript, and Go. For other stacks, follow Stage 3 to wire the project's existing task runner instead.
