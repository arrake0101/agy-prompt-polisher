# Domain Blind-Spot Reference (On-Demand)

Use selectively — add **only** items that prevent concrete failure or rework for the current task. Never dump an entire checklist into a prompt.

## Backend / API / Data
- **Interface contract**: Backward compatibility for existing callers, status codes, error shape, pagination/filtering semantics.
- **Safety & resilience**: Auth/permission boundary, input validation, idempotency, timeouts/retries, transaction or concurrency boundaries.
- **Data changes**: Schema migration reversibility, nullability/default values for existing rows, zero-downtime constraints.
- **Verification**: Unit + integration test commands covering happy path, invalid input, and failure modes.

## Frontend / UI / Interaction
- **Visual continuity**: Reuse existing design tokens, component primitives, layout patterns, and state management already in the repo.
- **Interaction states**: Loading, empty, error, disabled, optimistic/rollback, and draft persistence where relevant.
- **Validation & edge inputs**: Client vs server validation timing, long strings/overflow, keyboard/focus handling, responsive breakpoints.
- **Verification**: Build/typecheck commands plus live browser verification on desktop/mobile viewports when layout or interaction changes.

## Debugging / Performance / Incident
- **Evidence before patch**: Reproduce first or collect concrete logs, stack traces, metrics, or failing test before editing code.
- **Root cause vs symptom**: Identify and fix the underlying cause rather than swallowing errors or adding blind retries.
- **Blast radius**: Avoid unrelated refactors inside a hotfix; add a targeted regression test that fails before the fix and passes after.

## Refactoring / Migration
- **Behavioral invariance**: State explicitly what external behavior, public APIs, and outputs must remain bit-for-bit or contract-equivalent.
- **Strict Non-Goals**: Name adjacent files, schemas, or modules that are explicitly out of scope.
- **Verification**: Full existing test suite + typecheck/build green, plus diff review for unintended behavioral drift.

## Agent / Prompt / Workflow Design
- **Execution boundary**: Read-only vs write authority, approval gates, tool allowlist, and loop stop conditions.
- **Output contract**: Exact schema/format, zero-wrapper rules if machine-parsed or copy-ready, language preservation.
- **Eval coverage**: Happy path, ambiguous input, trivial/no-op input, and adversarial/contradictory input.

## Non-Technical (Writing / Research / Product / Pricing)
- **Reader & decision**: Who reads this and what concrete decision or action it must enable.
- **Voice & structure**: Tone, length ceiling, logical progression, evidence/citation expectations.
- **Anti-patterns**: Generic filler, unsupported numbers, or hedging without a clear recommendation.
