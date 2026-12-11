# 在独立项目中配置 Faculty

适用版本：PolyMath 0.1.0。

这份指南供在另一个项目目录工作的开发者或 Codex 使用。目标是交付一份声明式 Faculty 配置，说明这个 Faculty 下暴露哪些能力、使用什么 system prompt、遵守哪些 rules。完整字段及运行时行为见 [Faculty 参考手册](./faculty-reference.md)。

开始前，目标机器需要有可运行的 Polymath 和已配置的模型。把本指南及参考手册的路径或内容提供给在独立项目中工作的 Codex；该项目无需放在 Polymath 源码仓库中。

## Faculty 的哲学：约束与暴露

**Faculty 本质是一份 JSONC 可表达的约束配置。** 同一个通用执行器进入不同 Faculty 时，看到不同的 Skill/MCP，使用不同的 system prompt 和 rules。Faculty 声明“在这个领域下能用什么、如何行动”，能力实现由可复用组件提供。

- **Faculty**：选择能力并施加约束。配置 `skills`、`mcp`、`prompt`、`instructions`、`permission`，按需补充上下文、工作目录、模型和环境引用。
- **Skill**：承载可复用的操作流程、领域知识和执行指引；需要确定性 Python、R 或 shell 脚本时，代码放在该 Skill 的 `scripts/` 中，由 `SKILL.md` 说明如何调用。
- **MCP**：提供可复用的工具服务及数据访问能力，作为独立组件开发、安装和维护。
- **共享环境**：提供组件所需的运行依赖。Faculty 只引用环境名称；安装与激活方法由 Skill 说明。

组件与 Faculty 是多对多关系。PubMed MCP、arXiv MCP、Scholar RAG MCP 和 `deep-research` Skill 可以同时被 Deep Research Faculty 与 PS Analysis Faculty 引用。它们不归某个 Faculty 私有，也不应为每个 Faculty 复制一套实现。

因此，配置 Faculty 的默认产物是 JSONC 及必要的提示词/rules 文本。不要为 Faculty 创建 `src/`、顶层 `scripts/`、私有 Python 包、CLI 或自建执行管线。即使一个组件目前只有一个 Faculty 使用，也按能力本身命名和组织，使其他 Faculty 可以直接引用。缺少能力时，先补充或开发独立 Skill/MCP，再回到 Faculty 中声明引用；这属于组件开发。

这里约束的是 Faculty 的职责。独立 MCP 服务可以有自己的 `src/`、包和测试；Polymath 核心也需要实现通用的加载、切换与门控。不要把领域业务逻辑放进 Faculty 或借此要求修改核心。

## 当前适用范围

本文描述的是 Polymath 现有的 Faculty 加载和旧版会话执行路径。V2 Session runner 尚未接入 Faculty；不要用 V2 会话的结果判断本文中的 Faculty 是否生效。

当前支持 `polymath.json` / `polymath.jsonc` 的 `faculty` 配置块，也支持 `.polymath/faculty/**/*.md`（frontmatter 为配置、正文为 `prompt`）。两种格式表达同一类声明，Markdown 格式不意味着需要一个软件项目。本文以 JSONC 为主；当前不会自动发现 `.polymath/faculty/<name>.jsonc`。

## 1. 从最小配置开始

如果所需 Skill/MCP 已在目标实例中准备好，交付目录可以只有：

```text
my-faculties/
├── polymath.jsonc
└── README.md
```

以下内容保存为项目根目录的 `polymath.jsonc`。这演示两个 Faculty 共享同一组组件；组件名称是示例，需要替换为实际安装的 Skill 名称和已配置的 MCP 服务器键。

```jsonc
{
  "faculty": {
    "deep-research": {
      "description": "检索、核对并综合研究证据",
      "base": "replace",
      "prompt": "你是一名研究助手。先确认问题与检索范围，再使用可用来源核对证据。区分原始证据、推断与不确定性，给出可追溯的引用。",
      "skills": ["deep-research"],
      "mcp": {
        "pubmed": true,
        "arxiv": true,
        "scholar-rag": true,
      },
      "permission": { "edit": "deny" },
      "context": "summarize",
    },
    "ps-analysis": {
      "description": "结合文献证据开展领域分析",
      "base": "replace",
      "prompt": "你是一名领域分析助手。先确认分析对象、输入和判定标准，再按可用 Skill 的流程开展分析。文献检索复用 deep-research Skill，明确区分计算结果与文献支持的解释。",
      "skills": ["deep-research", "ps-analysis"],
      "mcp": {
        "pubmed": true,
        "arxiv": true,
        "scholar-rag": true,
      },
      "context": "summarize",
    },
  },
}
```

`faculty` 对象的键是 Faculty 名称，只能使用小写字母、数字和连字符。`prompt` 设置 Faculty 的 system prompt；`base: replace` 替换 agent/provider 的默认提示词，`overlay` 保留默认提示词并追加 Faculty 提示词。环境信息、全局/项目 instructions 等仍按运行时规则组装，见 [提示词组装顺序](./faculty-reference.md#9-system-prompt-组装顺序)。

规则较多时，把文本放在如 `rules/evidence.md` 的文件中，通过 Faculty 的 `instructions: ["rules/evidence.md"]` 引用；工具权限使用 `permission`。当前没有独立的 `rules` 或 `system_prompt` 配置字段，不要自造字段替代 `instructions`、`permission` 和 `prompt`。

约束需要显式声明：

- `skills` 是白名单，省略表示不限制，`[]` 禁用全部 Skill。
- `mcp` 是服务器白名单，省略表示不限制，`{}` 禁用当前实例的全部 MCP 服务器。`true` 引用实例中已配置的服务器，不会安装或实现服务。
- 内置工具与自定义工具的权限通过 `permission` 表达。仅设置 `skills`/`mcp` 白名单不会限制其他工具；提示词也不能替代权限配置。上面的 `edit: deny` 只约束该工具权限，不代表文件系统只读沙箱。实际生效规则还需考虑 agent 与 session 的权限合成，见 [权限参考](./faculty-reference.md#7-权限键)。

按需增加 `model`、`workdir`、`context_needs`、`environments` 等字段。先完成最小声明，再增加领域需要的约束。完整字段和默认值以 [参考手册](./faculty-reference.md#3-字段参考) 及配置 Schema 为准。

## 2. 复用与补充能力组件

先列出 Faculty 要引用的现有组件。需要随项目提供本地 Skill 时，可以扩展为：

```text
my-faculties/
├── polymath.jsonc
├── rules/
│   └── evidence.md
├── .polymath/
│   └── skills/
│       ├── deep-research/
│       │   └── SKILL.md
│       └── ps-analysis/
│           ├── SKILL.md
│           ├── scripts/
│           │   └── analyze.py
│           └── references/
│               └── interpretation.md
└── README.md
```

这里的 `analyze.py` 属于 `ps-analysis` Skill，可以被多个 Faculty 调用。不要再在 Faculty 层添加一份分析脚本或调度器。Skill 可以只包含文本；只有确实需要可复用的确定性执行时才增加 `scripts/`。

| 需求                                  | 归属与接入方式                                                                         |
| ------------------------------------- | -------------------------------------------------------------------------------------- |
| 领域角色、能力范围与行为约束          | Faculty 的 `prompt`、`skills`、`mcp`、`instructions`、`permission`                     |
| 可复用的研究方法与操作步骤            | `.polymath/skills/<name>/SKILL.md`，frontmatter 写 `name`，由 Faculty 的 `skills` 引用 |
| 可复用 Python/R/shell 计算与数据处理  | 对应 Skill 的 `scripts/`；输入输出、依赖、调用方式和验证由 Skill 自己维护              |
| PubMed、arXiv、Scholar RAG 等工具服务 | 独立 MCP 组件；在全局或项目配置的顶层 `mcp` 中配置连接，各 Faculty 用同一服务器键引用  |
| 工具运行依赖、环境安装与激活          | 组件的安装说明或环境管理 Skill；Faculty 的 `environments` 只引用共享环境名             |

运行 Polymath 时会发现 `.polymath/skills/**/SKILL.md`，白名单名称必须与 Skill 的 `name` 一致。多个 Faculty 在同一实例中可以引用同一个已发现的 Skill。跨项目复用时，在各目标实例中准备同一组件即可，不要按 Faculty 分叉业务实现。凭据由组件的安装说明列出变量名称，不提交凭据值。

Polymath 还支持自定义工具和插件，但它们是通用扩展机制，不是创建 Faculty 的必需产物。只有现有 Skill/MCP 与内置工具确实不能表达某项能力时，才单独评估一个可复用扩展；不要把“开发 Faculty”默认解释为编写工具、插件或业务应用。

## 3. 验证声明与组件边界

在目标项目根目录运行：

```sh
polymath faculty list
polymath faculty show deep-research
polymath faculty show ps-analysis
polymath run --faculty deep-research "检索一个具体问题并给出来源"
polymath run --faculty ps-analysis "使用一份已知输入验证分析流程并核对文献证据"
```

先确认 `show` 输出的提示词、Skill 名称、MCP 引用和权限符合预期，再用代表性任务检查实际能力与约束。确认两个 Faculty 都能使用共享组件，同时未列入白名单的 Skill/MCP 不出现在可用范围中。`list` / `show` 只验证声明已加载，不能证明组件已安装、工具可调用或门控在执行路径中生效。

组件按自身边界验证：Skill 脚本使用真实输入检查结果，MCP 检查连接与凭据。同一共享组件无需为每个 Faculty 再写一套实现或测试框架。若项目已在运行，重新启动或重新载入项目后检查配置变化。

README 记录 Faculty 名称与用途、引用的共享组件及其来源、安装与验证命令、环境变量名称、验证结果和缺失依赖。一个配置完整、组件可用的 Faculty 不需要额外业务代码作为交付证明。

## 4. 给 Codex 的任务说明

在独立项目里配置 Faculty 时，可以使用以下任务模板：

> 请按 Polymath 的《在独立项目中配置 Faculty》指南及《Faculty 参考手册》，在当前项目配置一个用于「具体任务」的 Faculty。Faculty 本质是约束配置：在 `polymath.jsonc` 的 `faculty` 块中声明可见 Skill/MCP、system prompt 与 rules（`prompt`、`instructions`、`permission`）。先盘点并引用已有共享组件。不要为 Faculty 创建 `src/`、顶层 `scripts/`、私有 Python 包、CLI 或执行框架。缺少的流程应独立为可复用 Skill；可复用 Python/R/shell 脚本只能放在对应 Skill 的 `scripts/` 中；工具服务应作为独立 MCP 组件。多个 Faculty 引用同一组件，不复制实现。运行 `polymath faculty show <name>` 并用代表性任务验证能力和约束，在 README 记录组件来源与验证结果。若依赖未就绪，明确记录，不用 Faculty 私有代码替代它。

## 5. 已有 Faculty 项目的纠偏

对于已经出现 `src/`、顶层 Python 脚本或私有执行管线的 Faculty 项目：

1. 把角色、能力选择和 rules 收敛进 Faculty 配置及必要的规则文本。
2. 盘点业务代码；优先用已有组件替代。可复用的操作流程移入 Skill，Python/R/shell 脚本移入该 Skill 的 `scripts/`，工具服务独立为 MCP。
3. 将依赖说明、调用指引和组件验证归到对应组件，更新所有引用路径。让 Deep Research、PS Analysis 等 Faculty 引用同一组件。
4. 用代表性输入验证组件结果与 Faculty 约束，确认原有使用者已迁移后，再移除重复实现和 Faculty 私有调度代码。

目标是恢复声明与实现的边界，不是把原有 `src/` 原封不动藏进一个 Skill、再保留第二套 agent 执行框架。

## 分发限制

交付 Faculty 配置与共享组件来源/安装说明，在目标实例中准备组件并验证。也可以随交付附带本地 Skill，但这只是打包便利，不改变组件的独立职责。远程 `faculty_urls` 只负责下载索引列出的文件，不会自动把同包的 Skill、工具或系统依赖接到项目里。

目前 `polymath faculty export` 生成的 `faculty.md` 没有 `name` frontmatter，而 `polymath faculty import` 的导出包分支要求它存在。因此，不要把现有 `export` → `import` 流程当作已验证的一键安装流程；需要跨项目安装时，先交付 JSONC 配置并准备组件后验证，或手工补齐导入包的 `name`。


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
