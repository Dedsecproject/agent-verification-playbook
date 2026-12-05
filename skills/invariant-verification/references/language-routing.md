# Language, Schema, Infra & UI Verification Routing

Use this table to select the primary verification tool for each layer present in the project.

| Stack / Layer | Recommended Tool | Typical Invariants to Encode |
| :--- | :--- | :--- |
| **JavaScript / TypeScript** | `fast-check` | Round-trip serialization (`decode(encode(x)) ~ x`), associative/commutative reductions, no crashes on arbitrary strings/Unicode/arrays |
| **Python** | `Hypothesis` (with `pytest`) | Schema/type normalization, date/path/config parsing, idempotent transforms, non-empty/bounded outputs |
| **Go** | `rapid` (or `go test -fuzz`) | Parser/serializer round-trips, byte/string edge cases, concurrency/mutex invariants, bounded allocations |
| **Rust** | `proptest` | Strong type/state invariants, lossless conversions, panic-free parsing across arbitrary byte/UTF-8 inputs |
| **Java / Kotlin** | `jqwik` | Domain rules, money/quantity math, state transitions, collection invariants |
| **.NET (C# / F#)** | `FsCheck` | Round-trip mapping, command/event handlers, domain invariants |
| **HTTP / REST / GraphQL APIs** | `Schemathesis` | Generated from OpenAPI/GraphQL schema: responses match schema, valid status codes, no 500s on valid/boundary requests, auth/error shapes hold |
| **Multi-Step Concurrency & Sync** | `everystate` (Rust TLA+) or `Quint` | Out-of-order events, concurrent create/update/delete, no lost updates or silent overwrites without conflict handling |
| **SQL & Database Migrations** | `pgTAP` / SQLite schema & constraint assertions | Forward/backward migration safety, foreign key & check constraints, idempotent upserts (`ON CONFLICT`), no duplicate rows |
| **Shell Scripts & IaC / Configs** | `ShellCheck` + `Bats` (scripts); `conftest` / OPA (YAML/JSON/Terraform/K8s) | Safe quoting/exit codes, no unguarded destructive commands, policy invariants (e.g., non-root user, required labels/ports) |
| **Frontend / End-to-End UI** | `Playwright` state/action sequence tests | Valid user action sequences never hit unhandled page errors, dead states, or lost form/session state on back/refresh/double-submit |

## Standard Command Convention

Expose one single entry point in the project's task runner and `README.md`:

- **Makefile:** `verify:` target invoking the project's test/property/schema/policy runner(s).
- **Taskfile (`Taskfile.yml`):** `verify:` task.
- **Justfile (`justfile`):** `verify:` recipe.
- **Node (`package.json`):** `"verify"` script (invoked by `make verify` or directly).
