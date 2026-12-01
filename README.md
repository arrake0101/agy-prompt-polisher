<p align="center">
  <img src="./assets/logo.svg" width="84" height="84" alt="AGY Prompt Polisher logo" />
</p>

<h1 align="center">AGY Prompt Polisher</h1>

<p align="center">
  Context-aware prompt polisher &amp; compiler plugin for <strong>Google Antigravity (AGY)</strong>.<br />
  Blind-spot filling over boilerplate templates · Zero extra API keys.
</p>

<p align="center">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

---

Turn rough, underspecified ideas into crisp, anti-hallucination, execution-ready prompts for LLMs and coding agents.

`agy-prompt-polisher` supports two distinct workflows inside Antigravity:
- **`/prompt`** — Pure outbound prompt polishing in an isolated read-only subagent (**never executes the task**).
- **`/prompt-run`** — Repository-grounded compilation that inspects your open workspace, resolves genuine product/architecture forks in one round, and hands you a confirmable execution brief (**Proceed** button) before touching code.

---

## Why This Plugin?

Most prompt optimizers break down in two ways:
1. **Boilerplate bloat**: They wrap even a two-line request in a rigid *"Role → Context → Goal → Steps → Constraints → Output Format → Self-Check"* template, burying real requirements under filler.
2. **Context blindness & copy-paste friction**: Web-based prompt tools cannot see your codebase, so they emit `<TODO>` placeholders everywhere and force you to edit, copy, and paste back into your agent.

`agy-prompt-polisher` is built natively around Antigravity's architecture:
- **Blind-spot filling first**: Uses a **5-tier conflict arbitration order** (*Intent Fidelity > Explicit Constraints > Zero Hallucination > High-Leverage Blind Spots > Natural Prose*) and proportional restraint (zero-edit allowed; trivial tasks never get over-engineered).
- **Clean dual-mode separation**: Outbound prompt polishing (`/prompt`) and in-workspace compile-then-execute (`/prompt-run`) live in separate slash commands so they never collide.
- **Isolated read-only subagent**: `/prompt` delegates to `prompt-polisher` (`tools: [read_file]`), keeping rewrites unpolluted by main-chat history and mechanically unable to edit files or run shell commands.
- **Workspace grounding + human-in-the-loop gate**: `/prompt-run` runs 1–3 lightweight read-only checks to fill in real file paths, tech stack, and test commands; surfaces only uninferable forks via native `ask_question` cards; and stops at a confirmable `compiled_prompt.md` Artifact (`RequestFeedback: true`) until you click **Proceed**.
- **Zero noise on routine work**: The lightweight routing rule (`rules/AGENTS.md`) leaves clear tasks, quick fixes, and everyday Q&A completely untouched.
- **No BYOK required**: Reuses your active Antigravity model directly.

---

## Modes at a Glance

| Command | Best For | Reads Workspace? | Executes Task? | Output |
| :--- | :--- | :--- | :--- | :--- |
| **`/prompt`** *(Compile-Only)* | Polishing a prompt to copy into another model, new session, or system prompt | No *(unless you explicitly `@`-reference a file)* | **Never** *(read-only isolated subagent)* | Copy-ready prompt starting on line 1 (no preamble, no outer code fence) |
| **`/prompt-run`** *(Ground → Confirm → Run)* | Clarifying a vague or high-blast-radius task against your current repository before coding | Yes *(1–3 fast read-only checks)* | **Only after you approve** | Optional 1-round `ask_question` → `compiled_prompt.md` Artifact with **Proceed** button |

---

## Installation

### Option 1: Global Plugin (Recommended — Available Across All Workspaces)

Clone this repository into Antigravity's global plugins directory:

```bash
# macOS / Linux
git clone https://github.com/arrake0101/agy-prompt-polisher.git ~/.gemini/config/plugins/agy-prompt-polisher

# Windows (PowerShell)
git clone https://github.com/arrake0101/agy-prompt-polisher.git "$env:USERPROFILE\.gemini\config\plugins\agy-prompt-polisher"
```

Or clone anywhere and install via the Antigravity CLI:

```bash
git clone https://github.com/arrake0101/agy-prompt-polisher.git
agy plugin install ./agy-prompt-polisher
```

Once installed, **AGY Prompt Polisher** loads automatically and can be toggled on/off anytime from Antigravity's **Skills & Customizations** panel.

### Option 2: Workspace-Scoped Plugin (Shared via Team Git Repo)

Copy this directory into `.agents/plugins/agy-prompt-polisher/` inside your target repository to enable it exclusively for that project.

---

## Usage Examples

### 1. Outbound Prompt Polishing (Rewrite Only, Zero Execution)

```text
/prompt Write a Python script to scrape an article's title and main body from a given URL, clean the content, and save it as Markdown.
```

`prompt-polisher` returns a clean, copy-ready prompt starting on line 1—filling in real blind spots such as fetch/timeout handling, boilerplate stripping, asset/link handling, filename sanitization, and verifiable checks—without creating or editing any files.

You can also invoke it in natural language:
> "Polish this prompt for another AI (do not execute it): ..."

### 2. Workspace-Grounded Compilation & Confirmed Execution

Inside any open project workspace:

```text
/prompt-run Refactor our long registration form into a multi-step wizard with draft autosave and real-time field validation.
```

Workflow:
1. **Lightweight Grounding**: Inspects `package.json` / project layout / relevant form files to anchor on real frameworks, file paths, and test/build commands.
2. **One-Round Decision Gate** *(only if needed)*: Prompts you with 1–3 concise multiple-choice questions for forks the codebase cannot answer (e.g., `localStorage` vs. backend draft persistence).
3. **Confirmable Brief**: Writes a concise `compiled_prompt.md` Artifact embedding verified file paths, explicit **Non-Goals**, edge cases, and exact verification commands.
4. **Execute on Approval**: Click **Proceed** (or share adjustments) to implement directly against that brief and run the verification suite.

---

## Directory Structure

```text
agy-prompt-polisher/
├── plugin.json                                 # AGY plugin manifest (metadata, logo, starter prompts)
├── assets/
│   └── logo.svg                                # 128x128 square SVG icon (dark/light theme ready)
├── rules/
│   └── AGENTS.md                               # Minimal trigger boundaries (zero disturbance on normal tasks)
├── agents/
│   └── prompt-polisher.md                      # Isolated read-only subagent (tools: [read_file])
├── skills/
│   ├── prompt/
│   │   └── SKILL.md                            # /prompt — pure compile-only workflow
│   └── prompt-run/
│       ├── SKILL.md                            # /prompt-run — grounded compile + confirm + execute workflow
│       └── references/
│           └── domain-blindspots.md            # On-demand domain blind-spot reference
├── LICENSE
├── README.md                                   # English documentation (default)
└── README.zh-CN.md                             # Simplified Chinese documentation
```

---

## Validation & Customization

### Strict Plugin Validation

Run the official Antigravity validator from the repository root to verify the manifest, skills, subagent, and rules pass with zero warnings:

```bash
agy plugin validate . --strict
```

### Tailoring to Your Team
- **Extend domain blind spots**: Edit `skills/prompt-run/references/domain-blindspots.md` with your team's architecture, security, or release guardrails (loaded progressively only when relevant).
- **Keep `/prompt` only (no `/prompt-run`)**: Delete `skills/prompt-run/` and remove the `/prompt-run` bullets from `rules/AGENTS.md`.

---

## Inspiration

Inspired by blind-spot-first, anti-boilerplate prompt engineering practices, redesigned natively around Google Antigravity's Skills, isolated Subagents, Workspace context, `ask_question`, and confirmable Artifacts.

## License

[MIT](./LICENSE)
