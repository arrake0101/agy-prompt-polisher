<p align="center">
  <img src="./assets/logo.svg" width="84" height="84" alt="AGY Prompt Compiler logo" />
</p>

<h1 align="center">AGY Prompt Compiler</h1>

<p align="center">
  面向 <strong>Google Antigravity (AGY)</strong> 的上下文感知提示词编译器插件。<br />
  补盲优先 · 拒绝八股模板 · 零额外 API Key
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

---

将口语化、模糊的原始想法，编译为边界清晰、防幻觉、可直接交付给 LLM / Coding Agent 一次做对的高质量指令。

`agy-prompt-compiler` 在 Antigravity 内提供两种互不干扰的工作流：
- **`/prompt`** — 纯净外发润色模式：经由独立只读子代理改写，第一行直接输出可复制正文（**绝不执行任务**）。
- **`/prompt-run`** — 实景编译执行模式：先轻量勘察当前代码仓库、一轮拍板关键分歧，再输出带 **Proceed** 按钮的确认卡，等你确认后原地执行。

---

## 为什么做这个插件？

传统的提示词优化工具大多停留在两个痛点上：
1. **八股模板化**：无论多简单的需求，都硬套“角色 → 背景 → 目标 → 步骤 → 约束 → 输出格式 → 自检清单”，篇幅冗长、稀释真正关键的约束。
2. **上下文盲区与工作流割裂**：网页工具看不到你的本地项目代码，只能吐出一堆 `<TODO>` 占位符，优化完还得手动修改、复制、粘贴回 Agent。

`agy-prompt-compiler` 针对 Antigravity 的原生能力做了重构：
- **补盲优先，拒绝八股**：通过 **5 级冲突仲裁**（意图不变 > 显式约束 > 不幻觉 > 关键补盲 > 自然表达）与**克制比例改写**（允许零改，小需求绝不膨胀），把精力花在“不补就会做偏”的关键边界与可验证验收标准上。
- **双模式清晰分离**：想纯粹改写拿去别处用（`/prompt`），和想在当前项目里优化后直接开干（`/prompt-run`），由两个独立斜杠命令分别承接，互不干扰。
- **隔离只读子代理**：`/prompt` 通过独立的只读子代理 `prompt-polisher`（`tools: [read_file]`）运行，既不受当前长对话历史污染，也从工具权限层彻底杜绝误改文件或误执行任务。
- **实景补盲 + 原生门控**：`/prompt-run` 先做 1–3 次轻量只读仓库勘察，自动填入真实技术栈、文件路径与测试命令；仅对代码无法推断的关键架构/产品分歧弹一轮选择题，再生成带 **Proceed** 按钮的 `compiled_prompt.md` 确认卡，确认后原地执行。
- **普通任务零打扰**：路由规则极轻量（`rules/AGENTS.md`），日常问答、明确指令、小 Bug 修复完全不触发、不浪费上下文。
- **复用 AGY 原生模型**：无需配置额外第三方 API Key（BYOK）。

---

## 核心功能对比

| 命令 / 模式 | 适用场景 | 是否读取项目代码 | 是否执行任务 | 输出形态 |
| :--- | :--- | :--- | :--- | :--- |
| **`/prompt`** 纯净外发模式 | 优化一段提示词，准备复制到别的模型、新会话或写进 System Prompt | 否（除非显式 `@` 指定文件） | **绝不执行**（只读隔离代理） | 第一行直接输出正文，无客套、无外层代码围栏，一键复制 |
| **`/prompt-run`** 实景编译执行 | 在当前打开的仓库里提出模糊或高改动半径需求，先对齐再动手 | 是（1–3 次轻量只读勘察） | **审阅确认后执行** | 必要时弹选择题 → 生成带 **Proceed** 按钮的 `compiled_prompt.md` 确认卡 |

---

## 快速安装

### 方式一：安装为本机全局插件（推荐，所有项目通用）

将本仓库克隆到 Antigravity 全局插件目录：

```bash
# macOS / Linux
git clone https://github.com/<your-username>/agy-prompt-compiler.git ~/.gemini/config/plugins/agy-prompt-compiler

# Windows (PowerShell)
git clone https://github.com/<your-username>/agy-prompt-compiler.git "$env:USERPROFILE\.gemini\config\plugins\agy-prompt-compiler"
```

或者在本地克隆后使用 `agy` CLI 安装：

```bash
git clone https://github.com/<your-username>/agy-prompt-compiler.git
agy plugin install ./agy-prompt-compiler
```

安装完成后插件会自动加载，在 AGY 左侧 **Skills & Customizations** 面板中可以看到 **AGY Prompt Compiler** 并随时一键启停。

### 方式二：作为团队项目级插件（随仓库 Git 共享）

将本目录内容复制到目标项目的 `.agents/plugins/agy-prompt-compiler/` 下即可仅对该仓库生效。

---

## 使用示例

### 1. 纯净优化提示词（只改写，不执行）

在聊天框输入：

```text
/prompt 帮我写一个 Python 脚本，抓取指定网页的文章标题和正文，清洗后保存为 Markdown 文件
```

插件会调用隔离只读子代理 `prompt-polisher`，直接从第一行输出补齐了抓取策略、正文提取清洗、边界错误处理、文件命名与验收标准的干净 Prompt，不会在本地创建或修改任何文件。

也可以直接用自然语言触发：
> “帮我优化一下这段提示词，我要发给其他 AI 用（只改写不执行）：……”

### 2. 结合当前仓库补盲、确认后直接执行

在打开任意项目工作区时输入：

```text
/prompt-run 把现有的注册长表单拆分为多步向导，支持草稿自动保存和字段实时校验
```

执行流程：
1. **轻量勘察**：读取 `package.json` / 项目目录 / 相关组件，锁定真实框架、文件路径与测试命令。
2. **一轮拍板**（按需）：仅针对代码里无法判断的决策（例如草稿存 `localStorage` 还是服务端）弹出带 `(Recommended)` 推荐项的选择题。
3. **停下确认**：生成精炼的可执行规格 Artifact（`compiled_prompt.md`），包含真实文件路径、显式 Non-Goals（禁止改动范围）与验证命令。
4. **原地开干**：你审阅无误（或微调几句）后点击 **Proceed**，AGY 按确认后的规格直接落地并跑通验收命令。

---

## 目录结构

```text
agy-prompt-compiler/
├── plugin.json                                 # AGY 插件清单（名称、图标、快捷提示）
├── assets/
│   └── logo.svg                                # 128x128 矢量图标（适配深色/浅色主题）
├── rules/
│   └── AGENTS.md                               # 超轻触发边界规则（常规任务零打扰）
├── agents/
│   └── prompt-polisher.md                      # 隔离只读子代理（tools: [read_file]）
├── skills/
│   ├── prompt/
│   │   └── SKILL.md                            # /prompt 纯净外发编译技能
│   └── prompt-run/
│       ├── SKILL.md                            # /prompt-run 实景编译与确认执行技能
│       └── references/
│           └── domain-blindspots.md            # 按需加载的分领域补盲速查手册
├── LICENSE
├── README.md                                   # 英文文档（默认）
└── README.zh-CN.md                             # 简体中文文档
```

---

## 校验与二次定制

### 插件合规校验

在仓库根目录运行 Antigravity 官方校验命令，确保清单、Skill、Agent 与 Rule 均无告警：

```bash
agy plugin validate . --strict
```

### 按团队习惯定制
- **扩展行业补盲项**：编辑 `skills/prompt-run/references/domain-blindspots.md`，加入团队专属的架构、安全或发布核查点（渐进式披露，按需读取，不占常驻上下文）。
- **只想要纯优化器（不要 `/prompt-run`）**：删除 `skills/prompt-run/` 目录，并移除 `rules/AGENTS.md` 中的 `/prompt-run` 对应条目即可。

---

## 致谢与灵感

本项目的“补盲优先、拒绝八股、反幻觉实体约束与硬性输出契约”设计思路受社区提示词优化实践启发，并围绕 Google Antigravity 的 Skill / Subagent / Artifact / Workspace 上下文能力进行了全新原生重构。

## License

[MIT](./LICENSE)
