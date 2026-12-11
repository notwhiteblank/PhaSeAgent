# Faculty 参考手册

适用版本：PolyMath 0.1.0。

本文是 Faculty 特性的参考：定义来源、字段、策略取值、权限键、工具、命令与接口。

Faculty 本质是约束配置：选择可见能力、system prompt 和 rules。Skill/MCP 提供可复用的实现，多个 Faculty 可以引用同一组件。Faculty 不承载业务源码或执行管线；可复用 Python/R/shell 脚本属于对应 Skill 的 `scripts/`。配置与组件边界见 [Faculty 开发指南](./faculty-developer-guide.md)。

---

## 1. 定义来源与发现顺序

Faculty 定义按以下顺序合并，后者覆盖前者（字段级 `mergeDeep`）。

| 优先级 | 来源 | 说明 |
|---|---|---|
| 1 | 项目 `polymath.json` / `polymath.jsonc` 的 `faculty` 块 | 向上查找并 reversed，**近者后合并而胜** |
| 2 | 配置目录内的 `{faculty,faculties}/**/*.md` 与同目录 `polymath.json(c)` 的 `faculty` 块 | 目录顺序：`~/.config/polymath` → 自 cwd 向 worktree 根逐级向上的各 `.polymath` → `~/.polymath` → `POLYMATH_CONFIG_DIR`；同目录内 markdown 胜 json；后序目录胜前序 |
| 3 | `faculty_urls` 声明的远程源 | 拉取 `index.json`，缓存于 `<cache>/faculties/<name>/` |

- 运行时 API 创建的 faculty 落盘至项目 `.polymath/faculty/<name>.md`，作为来源 2 参与合并。
- 同名冲突：后来源覆盖，记录告警。
- 远程源入口文件必须含 `faculty.md`；缺 `index.json` 或 `faculty.md` 的条目被跳过并告警。

---

## 2. 文件格式

Faculty 可以直接声明在项目 `polymath.json` / `polymath.jsonc` 的 `faculty` 对象中，键为 Faculty 名称。这是配置 Faculty 的首选示例形式；不需要为它创建软件项目。

```jsonc
{
  "faculty": {
    "literature-review": {
      "description": "检索并核对论文证据",
      "prompt": "先确认研究问题与检索范围，核对原始来源并记录不确定性。",
      "base": "replace",
      "skills": ["deep-research"],
      "mcp": { "pubmed": true, "arxiv": true, "scholar-rag": true },
      "permission": { "edit": "deny" },
      "context": "summarize",
    },
  },
}
```

示例中的 Skill 和 MCP 名称需要对应实际可用组件。`prompt` 是 system prompt；规则文本通过 `instructions` 引用，工具权限通过 `permission` 声明。配置没有独立的 `system_prompt` 或 `rules` 字段。

当前也支持 Markdown 文件：frontmatter 承载字段，正文（body）为 `prompt`。两种格式表达同一类配置；当前不扫描 `faculty/*.jsonc`。下例展示 Markdown 格式：

```markdown
---
description: CASSIA 级单细胞注释能力
base: overlay
model: anthropic/claude-sonnet-4-5
skills: [cassia-api, marker-lookup]
mcp:
  cellxgene: true
permission:
  edit: { "*.h5ad": deny }
workdir: { policy: scratch }
context: summarize
context_needs: 物种、组织、数据文件路径、预处理状态、关注的 marker 基因
environments: [phasepred]
---
你是一名单细胞注释专家，遵循 CASSIA 协议……
```

- JSON/JSONC 配置的对象键决定 `name`；Markdown 的文件路径决定 `name`（去掉 `faculty/` 或 `faculties/` 前缀后的小写 kebab-case 名）。
- `model` 接受 `provider/model` 字符串简写。
- 解析失败的文件：发布 session error 事件并跳过该文件。
- `name` 不符合校验规则时拒绝加载并告警。

---

## 3. 字段参考

运行时字段（`Faculty.Info`）。

| 字段 | 类型 | 默认 | 语义 |
|---|---|---|---|
| `name` | `string`，`^[a-z0-9][a-z0-9-]*$` | 必填 | 唯一标识 |
| `description` | `string` | — | 列表展示与交接模板引用 |
| `prompt` | `string` | — | Faculty 的 system prompt；Markdown 格式中由正文提供 |
| `base` | `"overlay" \| "replace"` | `overlay` | `overlay` 追加在 agent/provider 默认提示词之后；`replace` 取代默认提示词 |
| `model` | `{ providerID, modelID }` | — | 偏好模型，位于 model 优先级链最低段 |
| `instructions` | `string[]` | — | 附加 instruction 文件/glob/URL，语义与 `config.instructions` 一致 |
| `skills` | `string[] \| undefined` | `undefined`（不限制） | 白名单；`[]` 禁用全部 skill |
| `mcp` | `Record<string, true \| McpLocalConfig \| McpRemoteConfig>` | `undefined`（不限制） | `true` 引用 instance 已配置服务器；对象为内联定义 |
| `permission` | `PermissionV1.Ruleset` | — | faculty 级权限规则 |
| `workdir` | `{ policy, path? }` | `policy: inherit` | 工具执行工作目录策略 |
| `context` | `"carry" \| "summarize" \| "isolate"` | `summarize` | 进入本 faculty 时对既有历史的处理策略 |
| `context_needs` | `string` | — | 注入交接摘要模板："目标 faculty 需要知道什么" |
| `environments` | `string[]` | — | 引用的全局环境名 |
| `exports` | `string[]` | — | 声明产物的 glob |
| `hidden` | `boolean` | `false` | 不出现在列表/补全中 |
| `options` | `Record<string, unknown>` | — | 扩展位 |

配置专用字段（`ConfigFacultyV1.Info`，不在运行时 `Faculty.Info` 中）：

| 字段 | 类型 | 默认 | 语义 |
|---|---|---|---|
| `disable` | `boolean` | — | 为 `true` 时跳过该 faculty 加载 |

---

## 4. Context 策略

`context` 字段取值与行为：

| 值 | 行为 |
|---|---|
| `carry` | 不触发 compaction，历史全量可见，仅换戳 |
| `summarize` | 触发 handoff compaction；保留标准尾部；摘要落盘并写入交接笔记 |
| `isolate` | 同 `summarize`，但尾部预算强制为 0 |

- `summarize` 与 `isolate` 均写入交接笔记，路径 `<worktree>/.polymath/handoffs/<sessionID>/<ISO8601>-<from|init>-to-<to>.md`（非 git 项目落 `Global.Path.data/handoffs/`）。
- 仅当目标 faculty 与当前 faculty 不同、且旧 faculty 已产生 ≥1 条 assistant message 时执行策略。

---

## 5. 工作目录策略

`workdir.policy` 取值：

| 值 | 工作目录 |
|---|---|
| `inherit` | 现状目录（`ctx.directory`） |
| `scratch` | `<worktree>/.polymath/faculty-work/<sessionID>/<faculty>/`，按需创建 |
| `path` | `workdir.path`（绝对路径或 `~` 展开） |

`scratch` 目录自动加入 `external_directory` 允许清单。文件类工具（read/write/edit/glob/grep）接受绝对路径，仅受权限管辖，不经此策略。

---

## 6. 环境（environments）

`environments` 是引用的全局共享环境名数组。

- 环境根：`<Global.Path.cache>/faculty-envs/envs/<name>/`
- 真相源：每个环境内的 `.env-manifest.md`（按渠道分节记录已装内容）
- 唯一环境管理器：miniforge（`conda`/`mamba`/`micromamba`），路径取全局 config 的 `miniforge.path`
- 激活：`mamba run -p <prefix> <cmd>`；多命令场景 `eval "$(<miniforge>/bin/mamba shell.bash hook)" && mamba activate -p <prefix>`
- 安装渠道决策顺序：`mamba` → Python 包 `pip` → R 包 `renv`（`R_LIBS_USER=<prefix>/renv/library`）→ `git`/源码/二进制 → 向用户索取资源
- 目录分层：mamba 本体（`conda-meta/ bin/ lib/`）、pip 包（site-packages）、R 包（`renv/library/`）、外部软件（`opt/<name>/`）、`manifest`（`.env-manifest.md`）
- 求解冲突时不破坏已有环境，新建 `<name>-<variant>`

---

## 7. 权限键

Faculty 相关权限键及默认动作：

| 键 | 默认 | pattern | 触发点 |
|---|---|---|---|
| `faculty_switch` | `ask` | 目标 faculty 名 | `faculty_switch` 工具 |
| `faculty_env` | `ask` | `<action>` | `faculty_env` 工具 |
| `env_remove` | `ask` | `<name>` | `faculty_env remove`、CLI `env remove` |
| `peer` | `ask` | 目标 session 名/ID | `peer` 工具 |

权限合成顺序（后者优先）：`agent.permission` → faculty 规则集（`faculty.permission` + skills/MCP 自动门控）→ `session.permission`。

自动门控规则：

- `skills` 未定义 → 无规则；`[]` → `{permission: "skill", pattern: "*", action: "deny"}`；否则对不在白名单的每个 skill 生成 deny 规则。
- `mcp` 未定义 → 无规则；否则对已配置/已连接且不在白名单的每个服务器生成 deny 规则。

`skills` / `mcp` 白名单不控制其他工具，其他工具权限用 `permission` 表达。提示词中的 rules 不替代工具权限检查；Faculty 约束也不等于操作系统沙箱。

---

## 8. Model 解析优先级

`input.model` > `agent.model` > `faculty.model` > `currentModel(sessionID)`（session 行 → 最新 user message → provider 默认）。

---

## 9. System prompt 组装顺序

1. base：`base: replace` 且有 `prompt` → `faculty.prompt`；否则 `agent.prompt ?? provider 默认`
2. env 块
3. instructions：全局/项目 AGENTS.md 系 + `config.instructions` + `faculty.instructions`
4. `<mcp_instructions>`（仅白名单服务器）
5. skills 列表
6. faculty 块（`overlay` 且有 `prompt` 时）：`<faculty name="…" description="…">…prompt…</faculty>`
7. structured output 指令

---

## 10. 工具

| 工具 | 参数 | 行为 |
|---|---|---|
| `faculty_switch` | `{ faculty: string, reason?: string }` | 校验目标存在；相同则返回 "already active"；按目标 `context` 策略执行切换 |
| `faculty_env` | `action: "status" \| "remove"`，`env?`，`faculty?` | `status` 列出 env（名/路径/就绪）；`remove` 确认后删除 `<name>` 目录 |

---

## 11. CLI 命令

| 命令 | 行为 |
|---|---|
| `polymath faculty list` | 表格：name / description / context 策略 |
| `polymath faculty show <name>` | 输出解析后的完整定义（JSON） |
| `polymath faculty create` | LLM 交互式生成 faculty markdown |
| `polymath faculty import <path> [--yes]` | 从目录/agent md/导出包转化为 faculty |
| `polymath faculty export <name> [--out <dir>]` | 导出为可分发包（`faculty.md` + `skills/` + `README.md`） |
| `polymath faculty remove <name> [--yes]` | 删除 faculty 定义 |
| `polymath env init` | 探测 miniforge → 写 `miniforge.path` |
| `polymath env status [name]` | 表格：env / 路径 / inventory 摘要 / miniforge 配置 |
| `polymath env remove <name> [--yes]` | 删除环境目录 |
| `polymath miniforge <path>` | 手动设置 miniforge 路径 |
| `polymath run --faculty <name>` | 以指定 faculty 运行 |

---

## 12. HTTP 接口

| 方法 | 路径 | 返回 | 说明 |
|---|---|---|---|
| `GET` | `/faculty` | `Faculty[]` | 列出全部 faculty |
| `GET` | `/faculty/:name/env` | `FacultyEnvStatus[]` | 该 faculty 引用的每个环境的状态 |

`FacultyEnvStatus`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `env` | `string` | 环境名 |
| `path` | `string` | 环境前缀路径 |
| `manifest` | `string \| undefined` | `.env-manifest.md` 内容；`undefined` 表示环境未安装 |

错误：`FacultyNotFoundError`（`{ _tag, name, message }`）。

---

## 13. 相关目录与文件

| 路径 | 内容 |
|---|---|
| `~/.config/polymath/`、`<project>/.polymath/`、`~/.polymath/` | 配置目录（含 `faculty` 块与 `faculty/`、`faculties/` markdown） |
| `<project>/.polymath/faculty/<name>.md` | 运行时写入的 faculty 定义 |
| `<cache>/faculties/<name>/` | 远程 faculty 缓存 |
| `<cache>/faculty-envs/envs/<name>/` | 环境前缀 |
| `<cache>/faculty-envs/envs/<name>/.env-manifest.md` | 环境内容真相源 |
| `<worktree>/.polymath/faculty-work/<sessionID>/<faculty>/` | `scratch` 工作目录 |
| `<worktree>/.polymath/handoffs/<sessionID>/` | 交接笔记 |

---

## 14. 事件

| 事件 | 字段 | 说明 |
|---|---|---|
| `faculty.switched` | `{ sessionID, from?, to, policy, artifact?, reason?, trigger }` | faculty 变更完成时发布（durable，aggregate = sessionID） |

`trigger` 取值：`"message"` | `"tool"`。


## V2 Session runner：当前交付行为（2026-10-09）

这一节适用于原生 `/api/session` 与生产 TUI 的 V2 对话链路；上文的旧接口、命令与迁移背景不代表所有外围入口已经原生化。交付范围与兼容限制见 [Faculty V2 交付说明](./plans/2026-10-09-faculty-v2-delivery.md)，逐阶段测试与 Git 提交见 [实施记录](./work-log/2026-10-08-faculty-v2.md)。

- Faculty 是声明式约束。共享 Skill、MCP 与环境由独立组件提供，不增加 Faculty 私有源码或执行管线。
- Skill/MCP 白名单是硬约束，作用于工具展示、Skill 正文、MCP 指引及实际调用。Session 的 allow/已记住授权不能放开白名单外能力。未声明表示不额外限制；`skills: []` 与 `mcp: {}` 表示不暴露相应能力。普通工具权限仍按已有权限合成规则处理，不把 Faculty 白名单解释为文件系统沙箱。
- 原生选择是三态：未指定保留当前选择/解析默认 Faculty，名称表示显式选择，`null` 表示明确清除。输入先持久接纳，在 runner 安全边界提升后生效；排队选择不会提前改变当前执行。
- 模型优先级为本次显式 > Agent > Faculty > 会话已存/默认。会话历史保存的模型是 fallback，不等于本次指定；Faculty 切换可能改变实际 provider 模型而保留存储的 fallback。
- workdir 仅改变执行工作目录，不移动 Session Location，也不改变项目配置来源。共享环境只通过声明引用复用。
- `carry`、`summarize`、`isolate` 使用原生持久交接状态、笔记与历史边界。失败/中断后通过显式 `/resume` 或 POST `/api/session/:id/resume` 恢复；普通重连和空闲 wait 不会重新调用模型。
- 原生 Faculty 发现与环境查询、Session 创建/普通发送/历史/撤销/标题/删除，以及权限和问题回复已接入。JSONC/Markdown/远程定义与旧配置迁移均有实现测试；远程默认值由本地同名配置覆盖，以原生实现为准。
- 常规斜杠命令、shell 请求、分叉与旧插件事件暂用适配器；不进入旧 SessionPrompt.loop。手动 compact、MCP 生命周期管理和其他外围能力的限制必须按交付清单理解，不能据此宣称整个旧运行时已迁移。
