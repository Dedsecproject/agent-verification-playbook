# Invariant Grilling Question Bank

Use these questions in short rounds when interviewing the user in Stage 1. Skip questions already answered by the codebase and always include a **Recommended default**.

## 1. Data & Round-Trip Invariants
- If data is serialized, saved, exported, or transformed and then reloaded, what must stay identical?
  - *Recommended default:* Meaning/fields survive round-trips without silent data loss or syntax corruption.
- Are there fields or formats where normalization is expected (for example, trimming whitespace or canonicalizing timestamps)?
  - *Recommended default:* Normalize only explicitly defined fields; preserve literal user text elsewhere.

## 2. Boundary & Adversarial Inputs
- What happens with empty strings/collections, very long inputs, Unicode/emojis/control characters, or negative/zero/max numbers?
  - *Recommended default:* Reject invalid inputs cleanly with explicit errors rather than panicking or silently corrupting state.
- Are there reserved tokens, delimiters, or special syntax characters that might be accidentally entered as plain data?
  - *Recommended default:* Escape or quote special characters automatically during serialization.

## 3. State, Ordering & Concurrency
- Which operations have ordering constraints (for example, initialize before use, or state A -> B -> C)?
  - *Recommended default:* Disallow invalid state transitions explicitly with clear error handling.
- If two actors or processes act on the same item concurrently or out of order, what is the required outcome?
  - *Recommended default:* Never silently overwrite unseen changes; surface a conflict or enforce deterministic ordering.

## 4. Idempotency & Side Effects
- If the same command, request, migration, or job runs twice with the same inputs, should the second run be a safe no-op or produce a duplicate/error?
  - *Recommended default:* Make retries idempotent where safe, and ensure side effects (files, DB rows, external calls) never duplicate on retry.
- What should happen on partial failure halfway through a multi-step operation?
  - *Recommended default:* Roll back or leave clear recovery state rather than leaving half-applied mutations.

## 5. API, Schema, Infra & UI Surfaces (When Applicable)
- **APIs (`Schemathesis`):** Must every endpoint satisfy its OpenAPI response schema and reject malformed payloads with 4xx rather than 500? (*Recommended default: Yes.*)
- **SQL / Migrations:** Must migrations be reversible or safe to re-run, with constraints enforced at the database layer? (*Recommended default: Enforce constraints in DB and test migration replay.*)
- **Shell / IaC:** What security or operational rules must configs never violate (for example, no root containers, no hardcoded secrets, strict exit codes)? (*Recommended default: Enforce via `ShellCheck` / `Bats` / policy rules.*)
- **UI (`Playwright`):** Which user journeys (form submit, navigation, reload, rapid clicks) must never throw uncaught errors or lose state? (*Recommended default: Core happy paths plus reload/double-submit protection.*)
