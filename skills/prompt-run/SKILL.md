---
name: prompt-run
description: >-
  Ground a vague or complex workspace request in real repository context, resolve
  critical product/architecture ambiguities in one round, and produce a confirmable
  executable prompt artifact before making changes. Use when the user invokes /prompt-run
  or asks to optimize/clarify a task against the current project before implementing it.
---

# Grounded Prompt Compiler & Executor (`/prompt-run`)

Upgrade a vague or complex task into a repository-grounded, unambiguous execution brief, confirm it with the user, and then execute it end-to-end.

## When to Skip Heavy Ceremony
- If the request is already small, crystal-clear, and low-risk (e.g., a trivial single-file tweak with zero ambiguity), do not bloat it: briefly confirm scope in 1–2 lines or execute directly.

## 4-Stage Workflow

### Stage 1: Lightweight Read-Only Grounding
Before rewriting, replace guesswork with real repository facts (capped at **1–3 fast read-only checks**, no exhaustive scans):
1. Inspect workspace root structure and primary manifest/config files (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `AGENTS.md`, `GEMINI.md`, etc.) as relevant.
2. Read any files the user explicitly `@`-mentioned or that obviously anchor the target area.
3. Extract verified facts:
   - Actual language, framework, package manager, and key libraries
   - Real file paths and existing modules/patterns to reuse
   - Real verification commands (test, lint, typecheck, build)

*(If no workspace is active or the task is non-code, skip repo grounding and proceed directly to Stage 2.)*

### Stage 2: Blind-Spot Compilation & Decision Gate
Read [references/domain-blindspots.md](./references/domain-blindspots.md) when the task touches a specialized domain and you want a compact checklist of high-leverage blind spots.

Apply the **5-tier arbitration priority**:
1. **Intent Fidelity** — Keep the user's goal and scope intact.
2. **Explicit Constraint Supremacy** — Honor all stated constraints and exclusions.
3. **Grounded Truth (Zero Hallucination)** — Use verified repo facts from Stage 1; never fabricate paths, symbols, APIs, CLI flags, or versions. Never emit `<TODO>` for facts that already exist in the workspace.
4. **AGY-Native Blind-Spot Filling**:
   - **Codebase baseline**: Anchor edits on reading/reusing existing utilities, components, and patterns first.
   - **Explicit Non-Goals**: State what must NOT be modified or refactored to prevent scope creep.
   - **Edge cases & failure boundaries**: Only the ones that materially cause bugs or rework.
   - **Executable verification criteria**: Concrete commands (`pytest`, `npm test`, `go test`, build/typecheck) or browser/manual checks that prove completion.
5. **Natural, Non-Formulaic Prose** — Write a crisp engineering brief, not an 8-part boilerplate template or a separate "self-check checklist".

**Interactive Decision Gate (`ask_question`)**:
- Identify **only** genuine product or architectural forks that cannot be inferred from the codebase and materially change the implementation (maximum **1–3 questions**).
- If such forks exist, ask them in **one single `ask_question` call**, putting the best default first prefixed with `(Recommended)`.
- If every constraint is already clear from the request + repo grounding, **skip `ask_question` completely**.

### Stage 3: Executable Prompt Artifact (Confirm Before Editing)
Write the compiled prompt to `<Artifact Directory Path>/compiled_prompt.md` using `write_file` with:
- `Overwrite: true`
- `ArtifactMetadata`:
  - `UserFacing: true`
  - `RequestFeedback: true` *(renders the native **Proceed** button so the user can approve or adjust before edits begin)*
  - `Summary`: Concise 1–2 line summary of the grounded task scope and verification plan.

**Artifact authoring rules**:
- Start directly with the task brief — concise, structured naturally by content (no rigid `角色→背景→任务→自检` boilerplate).
- Embed verified workspace file paths, reuse targets, Non-Goals, and exact verification commands.
- Keep length strictly proportional to task complexity.

In your chat message after writing the artifact:
- Do **not** re-summarize or duplicate the artifact body.
- Point the user to the artifact and ask them to click **Proceed** (or share any tweaks) to start implementation.
- **Stop and wait** — do not modify project code until the user confirms.

### Stage 4: Execute to Verification
Once the user clicks **Proceed** (or replies with edits/approval):
- Treat the confirmed `compiled_prompt.md` (plus any user adjustments) as the authoritative specification.
- Execute the implementation faithfully within the stated Non-Goals and finish by running the exact verification criteria defined in the brief.
