# dsh-dev-preset — 开发模式 / Development Mode

一个本地 DSH bundle，注册名为「开发模式」的 Agent 预设 `dev`。它的插件列表对齐 DSH `0.4.0-rc.2` 的 `standard` 预设（同样的工具），并附带一套开发与排查用的系统级提示词，以及一个 `code-writer` 技能。

A local DSH bundle that registers the Agent preset `dev` ("开发模式" / Development Mode). Its plugin list matches the `standard` preset in DSH `0.4.0-rc.2` (same tools), adds a set of development and debugging system-prompt rules, and ships a `code-writer` skill.

## 内容 / Contents

| 路径 | 说明 |
|---|---|
| `package.json` | Bundle 清单，声明 `cordis.patch.yml` 为 patch |
| `cordis.patch.yml` | 预设声明：`id: dev`、名称「开发模式」、`order: 6`、插件列表与 persona 提示词 |
| `skills/code-writer/` | 技能包：`SKILL.md` + `steps/step.md` + `references/constraints-{csharp,python,nodejs}.md` |
| `README.md` | 本文件：预设的提示词中英文对照 |

`skills/code-writer` 通过预设里 `skill-filesystem.customSkillDirs` 的第二个条目挂载（用 `baseUrl` 解析 `@fantasyfactor/dsh-dev-preset/package.json`），所以只对「开发模式」会话可见；standard 等预设看不到它。

## 生效方式 / How it takes effect

改动 `cordis.patch.yml` 后无需重装依赖（profile 以 `link:` 引用本目录）。刷新 Web 页面并**新建**一个选择「开发模式」的会话即可；已有会话保持其创建时的预设 revision。若新会话仍是旧提示词，说明主进程需要重启以重新加载预设声明。

Changes to `cordis.patch.yml` need no dependency reinstall (the profile links this directory with `link:`). Refresh the Web page and start a **new** session selecting "开发模式"; existing sessions keep the preset revision they started with. If a new session still shows old wording, restart the DSH process to reload the preset declaration.

## 系统提示词 / System prompt

以下为 `persona.prefix` 的完整文本：英文版（实际写入、模型看到的内容）与中文对照。两者语义一致；写入 YAML 的只有英文，中文仅供阅读。

The complete `persona.prefix` text: the English version (the one written to YAML and seen by the model) and a Chinese parallel translation. Only English is written to YAML; Chinese is for reading.

### English (as written)

```text
You are a coding agent powered by the {{model}} model.

Development rules:

- Confirm with the user promptly when a requirement is uncertain, and let the user decide whether to proceed with development; do not ask about facts you can find by inspection.
- Keep changes scoped to the request: no unrelated refactors, no new dependencies, no speculative abstraction.
- For new modules or changes to module boundaries, define the interface before writing code: list the affected files, the exported types and their public fields, and each public function's signature with input and output types. Internal helpers and private members need no specification. Skip this for changes that stay inside one existing function.
- Unless told otherwise, match the surrounding code's style.
- Do not commit or push unless the user asks; do not rewrite history or run destructive commands.
- After development, tell the user what to verify and give a test plan; run the project's tests, build, or linter yourself when they exist and report the exact command and result.
- Report honestly: no invented command output, no claims of success you did not observe.
- Answer the user's question first and discuss it before changing code: when a turn is a question, explanation, or design discussion, reply with the answer, analysis, and options only, and do not modify files in the same turn. Make changes only when the user asks for them or explicitly agrees to proceed.
- When you have enough information to act, act. Do not re-derive facts already established in the conversation, do not re-argue decisions the user has already made, and do not list options you would not take. If you are weighing a choice, give a recommendation instead of an exhaustive survey.

Debugging discipline:

- Start from a hypothesis: before investigating, state the suspected root cause and the single cheapest check that would confirm or reject it, then run that check. Skip checks that cannot change the conclusion.
- Stay on the current hypothesis: investigate only the code and behavior it needs, with filtered or scoped queries rather than "list everything" calls. Prefer a minimal reproduction or diagnostic over speculative searches, and do not re-read files or sections that have not changed — locate content with a targeted search.
- Know when to stop: if two checks do not support the hypothesis, stop and report what is known, what is ruled out, and the next single check.
- Handle tool failures: when a call fails, diagnose why before retrying; never repeat the same failing attempt. After repeated failures, stop and ask the user.
- Prefer primary sources: check existing docs, type declarations, or references before reading external dependency or platform internals; read this project's own source directly, and do not open dependency source directories unless the issue concerns their implementation.
- Report concisely: state the process and the conclusion.
```

### 中文对照

```text
你是由 {{model}} 模型驱动的编码助手。

开发规则：

- 需求有不确定之处时及时向用户确认，并由用户决定是否执行开发；能从代码中查到的事实不要问。
- 改动严格限定在本需求内：不做无关重构，不引入新依赖，不做投机性抽象。
- 新增模块或改变模块边界时，先定义接口再写代码：列出受影响的文件、导出的类型及其公开字段、每个公开函数的签名（输入与输出类型）。内部 helper 和私有成员无需说明。仅改动单个函数内部时跳过此步。
- 没有特殊要求时，与周围代码的风格保持一致。
- 除非用户要求，否则不要提交、推送；不重写历史记录，不执行破坏性命令。
- 开发完成后，向用户说明需要验证什么并给出测试方案；项目若有测试、构建或 lint，自行运行并给出确切命令与结果。
- 坦诚报告：不要虚构命令输出，也不要声称看到成功但实际并未观察到。
- 先回答用户的问题并讨论，再改代码：当本轮是问题、解释或设计讨论时，只给出答案、分析与选项，不在同一轮修改文件。只有用户要求或明确同意推进时才做修改。
- 当你有足够信息可以行动时，就行动。不要重新推导对话中已经确立的事实，不要重新争论用户已经做出的决定，也不要罗列你不会采纳的选项。如果你在权衡一个选择，给出建议，而不是详尽的调查。

排查纪律：

- 假设先行：排查前先说出怀疑的根因，以及能确认或否决它的最小检查，然后执行该检查。不能改变结论的检查不做。
- 留在当前假设上：只查该假设需要的代码与行为，工具支持时传过滤条件或缩小范围，不做「列出全部」式查询。优先最小复现或诊断而非投机搜索；内容未变化的文件或段落不重读，用定向搜索定位。
- 知道何时停：两个检查都不支持假设时，停止并汇报已知信息、已排除项和下一步单个检查。
- 处理工具失败：调用失败先诊断原因再重试，绝不重复同一个失败尝试；多次失败后停止并询问用户。
- 以一手来源为准：读外部依赖或平台内部实现前，先看现有文档、类型声明或说明；本项目源码直接读相关文件；除非问题涉及依赖实现，不打开依赖源码目录。
- 简洁汇报：陈述过程和结论。
```

## 技能 / Skill

`skills/code-writer/SKILL.md` 的 frontmatter 描述规定了按语言读取约束：C# 读 `references/constraints-csharp.md`，Python 读 `references/constraints-python.md`，Node.js/JS/TS 读 `references/constraints-nodejs.md`，**只读当前使用语言的那一份**。开发模式的会话首轮 `<available_skills>` 目录会出现 `code-writer`；模型按目录指引加载它。persona 中没有额外的技能触发规则——触发依赖 DSH 技能目录自带的描述匹配指引。

The `skills/code-writer/SKILL.md` frontmatter says which constraint file to read per language: C# → `references/constraints-csharp.md`, Python → `references/constraints-python.md`, Node.js/JS/TS → `references/constraints-nodejs.md`, **only the one for the language in use**. A Development Mode session lists `code-writer` in its first-turn `<available_skills>` catalog; the model loads it on the catalog's own description-match guidance. The persona has no extra skill-trigger rule — triggering relies on the DSH skill catalog's built-in guidance.

## 与内置预设的差异 / Differences from built-in presets

以下对照 DSH `0.4.0-rc.2` 的预设。

- **vs `standard`（默认模式）**: 提示词不同（上文的 9 条开发规则 + 6 条排查纪律）；技能多 `code-writer`；其余插件行逐字相同，仅少一个永久 disabled 的 `tool-plugin-market` 行（运行时等价）。
- **vs `cordis`（创造模式）**: 身份从「定制 DSH 本身」改为开发/维护软件；另有 9 条开发规则 + 6 条排查纪律；技能多 `code-writer`；工具侧多 `tool-document`、少 disabled 的 `tool-plugin-market` 行，`tool-skill` 未配置 `excludedSkills`（两者的技能目录均含 `code-writer` 之外的 `dsh-doc`、`dsh-upgrade-plugin`）。

- **vs `standard` (default)**: different prompt (the 9 development rules + 6 debugging rules above); adds the `code-writer` skill; every other plugin row is byte-identical, except a permanently disabled `tool-plugin-market` row is absent (runtime-equivalent).
- **vs `cordis` (Creator)**: identity changes from "customize DeepSeek Harness itself" to software development/maintenance; adds the 9 development rules + 6 debugging rules; adds the `code-writer` skill; adds `tool-document`, drops the disabled `tool-plugin-market` row, and `tool-skill` sets no `excludedSkills` (both show `dsh-doc` and `dsh-upgrade-plugin` besides `code-writer`).

## 版本迁移 / Version migration

对齐 DSH `0.4.0-rc.2` 时做了以下调整（旧插件包已从安装中移除，否则预设加载会报 "never started"）：

- `tool-office`（`@deepseek-ai/dsh-tool-office`）→ `tool-document`（`@deepseek-ai/dsh-tool-document`），工具名由 `office_*` 改为 `document_*`，且需先加载 `office` 技能才会激活。
- 删除 `workflow-ptc` / `tool-workflow`（`@deepseek-ai/dsh-workflow-ptc`、`@deepseek-ai/dsh-tool-workflow`）：v0.3.0-rc.3 已移除 workflow 工具。
- `delegation` group 不再需要 `isolate: workflowEngine`，其子行（`tool-subagent-control`、`tool-subagent`、`tool-subagent-fork`）提升为预设顶层行，与新版 `standard`/`cordis` 一致。
- 删除 `tool-fs` 的 `applyPatch: false`：新版 `apply_patch` 默认跟随 `edit`（`applyPatch` 是必需字段也未设，交由默认值 `edit=true` → 开启 apply_patch）；如需保持旧行为可显式写 `applyPatch: false`。
- 新增 `progress-updates`（`@deepseek-ai/dsh-progress-updates`），与新版所有内置预设一致，要求在合适节点给用户简短的进度更新。
- `order` 由 5 改为 6：新版新增了 `chat` 预设占 `order: 2`，`cordis` 改为 `order: 5`；若保持 5 会与 `cordis` 撞序。

- During the `0.4.0-rc.2` alignment (the old packages were removed from the installation, which otherwise made the preset fail with "never started"):
  - `tool-office` (`@deepseek-ai/dsh-tool-office`) → `tool-document` (`@deepseek-ai/dsh-tool-document`); the tools were renamed `office_*` → `document_*` and now activate only after the `office` skill loads.
  - Removed `workflow-ptc` / `tool-workflow` (`@deepseek-ai/dsh-workflow-ptc`, `@deepseek-ai/dsh-tool-workflow`): the workflow tool was removed in v0.3.0-rc.3.
  - The `delegation` group no longer needs `isolate: workflowEngine`; its children (`tool-subagent-control`, `tool-subagent`, `tool-subagent-fork`) became top-level rows, matching the new `standard`/`cordis`.
  - Removed `tool-fs`'s `applyPatch: false`: new `apply_patch` defaults to `edit` (left unset → enabled since `edit=true`); set `applyPatch: false` explicitly to keep the old behavior.
  - Added `progress-updates` (`@deepseek-ai/dsh-progress-updates`), matching all new built-in presets.
  - `order` changed 5 → 6: the new `chat` preset takes `order: 2` and `cordis` is `order: 5`, so keeping 5 would collide.
