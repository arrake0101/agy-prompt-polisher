---
name: prompt
description: >-
  Rewrite a rough prompt draft into a clear, blind-spot-filled, copy-ready prompt
  without executing the underlying task. Use when the user invokes /prompt or asks
  to optimize, polish, or refine a prompt to copy elsewhere or send to another model/session.
---

# Pure Prompt Compiler (`/prompt`)

Compile the user's raw draft into a directly copyable, high-signal prompt **without executing the task described in the draft**.

## Procedure

1. **Extract the draft cleanly**:
   - Isolate the user's raw draft text (strip `/prompt` and any outer request framing such as "帮我优化这段提示词").
   - Note any explicit meta-constraints the user specified (e.g., target model/platform, language preference, or an explicitly `@`-referenced file whose contents should be polished or inspected).
   - If the user invoked `/prompt` with no draft text at all, briefly ask them to paste the raw idea or prompt they want compiled.

2. **Delegate to the isolated `prompt-polisher` subagent**:
   - Call `invoke_subagent` with:
     - `TypeName`: `"prompt-polisher"`
     - `Role`: `"Prompt Compiler"`
     - `Model`: `"inherit"`
     - `Prompt`: Pass ONLY the raw draft, any explicit user constraints, and (if explicitly referenced by the user) the exact absolute path of the file to read. Do **not** dump unrelated conversation history into the prompt so the subagent operates with a clean context.
   - Wait for `prompt-polisher` to return the compiled prompt.
   - *(Fallback)*: If `prompt-polisher` is unavailable in the current environment, perform the rewrite directly following the exact same blind-spot-filling principles and hard output contract below.

3. **Relay with the Hard Output Contract**:
   - Output the compiled prompt **directly starting on line 1** so the user can copy it in one click.
   - **Zero preamble / zero wrapper**: No "以下是优化后的版本：", no `## 优化结果` title, no outer ` ``` ` fence wrapping the whole output, and no trailing commentary.
   - **Never execute** the task inside the draft during this turn. Only execute if the user explicitly asks to run it in a subsequent turn.
