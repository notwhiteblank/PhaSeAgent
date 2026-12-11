# PhaSeAgent 重构与环境设计规范

## 1. 总体目标与主次重定

> 本文档定义重构后的**总体架构骨架**；各模块的字段 Schema 与实现细节将在对应实施阶段敲定后再落代码。

PhaSeAgent 是面向蛋白液-液相分离（LLPS）与生物医学发现的多智能体科研系统；Polymath（`polymath/`）是支撑其运行的底座工具，负责主/子智能体（Faculty）调度、TUI/CLI、Skill/MCP 加载与运行环境切换。

本次重构聚焦解决旧阶段积累的四项结构包袱：
1. **消除多道中转**：废除“5000 行 `partition-spec.json` → 脚本生成 Markdown → `./pm` 拼装几百个软链”的繁琐链路，改为单一声明源直接加载。
2. **消除目录杂乱**：把 PhaSeAgent 本体、科研 Skill、底层引擎与历史试跑产物拆清边界，不再把 60 多个带日期实验目录混在主工作区。
3. **告别硬编码本机路径与明文落盘**：Polymath 运行时原生支持环境变量替换与配置目录发现，不再生成含真实 API Key 的临时 `.polymath/polymath.json`。
4. **重塑环境管理**：用独立 Miniforge 与“全局 / 项目 / 临时”三级环境体系取代“正则扫 562 个 BioSkills + 本机黑盒环境 + 任务中途乱装包”。

### 目标使用体验
用户在任意课题目录（或该课题的任意子目录）打开终端，直接运行统一命令：
- `phaseagent`：**科研实证主入口**，自动识别当前所属项目并拉起交互式 TUI，通过主动追问与分歧对齐稳定产出（支持 `--faculty <name>` 单角色直连调试、`--scratch` 无污染临时沙盒）。
- `phaseagent init`：将当前目录显式初始化为新项目根（生成 `.phaseagent/`）。
- `phaseagent run "<任务>"`：非交互运行（仅用于底层组件自检、探针或确定性小任务回归；科研实证不采用无头单次盲跑，支持 `--tag` 多轮对比留痕）。
- `phaseagent doctor`：检查模型凭据、Scholar-RAG 服务、文献库与环境就绪状态。
- `phaseagent env status | install | promote | gc`：查看状态、安装官方套餐、零重装晋升环境、清理临时沙盒。
- `phaseagent forge`：独立的技能构建工坊，用于调研新领域/新论文并批量构建经过实跑验证的 Skill 与环境。
- `phaseagent trace list | view | export | compare`：查看或对比历史运行轨迹，一键导出含思维链的离线脱敏审稿网页。

---

## 2. 目标仓库结构与运行目录布局

### 2.1 代码仓库结构（四块分离）

```text
PhaSeAgent_remake/
├── AGENTS.md                        # 给编程 AI 看的全局开发契约
├── .agents/                         # 给编程 AI 看的工程维护 Skill（如新工具接入流程）
├── docs/                            # 工程文档（INDEX.md 唯一导航，不混放科研数据/插图）
│
├── phaseagent/                      # 【PhaSeAgent 本体：纯配置与资源声明】
│   ├── phaseagent.jsonc             #   主配置（默认协调者、skill_dirs、MCP、权限、env_root）
│   ├── faculties/                   #   16 个 Faculty（1 协调者 + 15 领域专家），唯一真实来源
│   ├── environments/                #   官方标准池配方、版本锁（locks/）、探针（probes/）
│   └── libraries/                   #   共享文献库配置（如 phasearticle.json）
│
├── skills/                          # 【科研技能库】
│   ├── <core-skills>/               #   ~25 个相分离与高频数据库精修 Skill（带 scripts/ 与 env 声明）
│   └── bioSkills/                   #   ~560 个通用生信参考字典（原样挂载，不改内容）
│
├── cases/                           # 【论文实证课题工作区】（每个标杆科研问题独立成标准项目）
│
├── polymath/                        # 【底层运行引擎】（独立 Git 子仓库）
├── scholar-rag-mcp/                 # 【文献检索 MCP】（独立 Git 子仓库）
├── services/                        # 【配套服务】（本地 embedding/MinerU、沙箱、观察台等）
│
└── archive/                         # 【历史归档与外围工程】（移出主视野，不随主流程加载）
                                     #   旧 instances/、runs/、ps-analysis 旧壳、deep-research 旧壳、
                                     #   annotation-bench/、presentation/、doc/、dist/、*.zip
```

### 2.2 本机运行态目录（`$PHASEAGENT_HOME`）

所有运行时二进制、包缓存、环境实体、大型权重与跨会话状态统一放在 `$PHASEAGENT_HOME`（默认 `~/.local/share/phaseagent/`，大盘服务器可通过环境变量指定，如 `/data/phaseagent-home`）：

```text
$PHASEAGENT_HOME/
├── miniforge/                       # PhaSeAgent 专属 Miniforge（base 仅管 mamba，不装科研包）
├── pkgs/                            # 同盘共享包缓存（建独立环境时硬链接复用，不占双倍空间）
├── envs/                            # 全局层环境实体（官方标准池 + 用户全局扩展池）
├── project-envs/<project_id>/       # 项目层环境实体（增量叠加层 + 课题独立 Conda 环境）
├── scratch-envs/<session_or_id>/    # 临时层环境实体（会话试探沙盒，可一键 gc）
├── scratch-runs/<run_id>/           # 无项目临时模式（--scratch）运行留痕归档
├── scratch-state/<run_id>/          # 无项目临时模式运行日志
└── resources/                       # 大型模型权重、参考基因组与只读文献库
```

### 2.3 纯 CLI 进程内本地运行架构（无后台守护进程）

面向科研实证高并发与高可靠性诉求，PhaSeAgent 锁定为**纯 CLI 单进程本地内嵌架构（In-Process Embedded）**，不设跨课题共享的后台常驻守护进程（Daemon），也不监听本地 TCP/WebSocket 端口：

1. **内存路由直调、零 Socket 断连**：每次执行 `phaseagent`（交互式 TUI 或 `phaseagent run`）均在当前进程内直接挂载 Polymath 嵌入式路由（`createEmbeddedRoutes` + `HttpRouter.toWebHandler`），前端与核心调度通过进程内存直接收发请求与流事件，从物理上根除后台互杀、端口漂移与 Socket 断连故障。
2. **多课题多核物理隔离**：每个 `phaseagent` 终端独立运行。项目 SQLite 会话库按 `project_id` 写入 `${XDG_STATE_HOME:-$HOME/.local/state}/phaseagent/projects/<project_id>/polymath.db`，临时模式会话库写入同一状态根目录下的 `scratch/<run_id>/`。若设置 `XDG_STATE_HOME`，应选择宿主本地文件系统。项目的运行日志与 JSON/JSONL 留痕仍分别写入 `.phaseagent/logs/` 与 `.phaseagent/traces/`。旧项目首次启动时若已有 `.phaseagent/state/polymath.db`，会备份并保留原库。跨文件系统时先将数据库与事务日志复制到本地，再用 SQLite 恢复；若复制期间旧库仍在写入，请关闭旧进程后重试。

---

## 3. “项目（Project）”概念与寻根规则

科研工作围绕“特定课题文件夹及其所有递归子文件夹”展开。项目识别遵循以下 4 条规则：

1. **`.phaseagent/` 定根与向上寻根**：
   - 包含 `.phaseagent/` 目录的文件夹即**项目根目录（Project Root）**。
   - 在任意目录启动 `phaseagent` 时，程序从当前工作目录逐级向上查找 `.phaseagent/`，**遇到 `$HOME` 或文件系统挂载点边界即停**，绝不把家目录或系统根目录误判为项目。
   - 只要祖先目录存在 `.phaseagent/`，无论当前处于多深层的子目录（如 `ALS-study/02_scRNA/figures/`），均自动归属该项目，共享同一套项目环境、项目 Skill 与会话历史。
2. **防止子目录误建项目**：
   - 向上未找到 `.phaseagent/` 时，启动器必须显式询问用户二选一（**默认选项为“初始化为新项目根”**）：
     - **初始化为新项目根（默认）**（在当前目录创建 `.phaseagent/`）；
     - **无项目临时模式运行**（仅加载全局层与临时层，不在磁盘写 `.phaseagent/`）。
   - 禁止在未确认时自动新建 `.phaseagent/`。
3. **固定 `project_id` 防搬家断联**：
   - 初始化时在 `.phaseagent/project.json` 生成固定短 ID（如 `proj_8f3a2c`）。
   - `$PHASEAGENT_HOME/project-envs/<project_id>/` 仅绑定该 ID，课题文件夹后续改名或移动到其他路径，环境与配置仍可精准连回。
4. **“项目根”与“当前目录”职责分工**：
   - **项目根**决定加载哪套项目环境与项目 Skill，并作为默认文件读写安全边界。
   - **当前目录**决定启动后对话上下文中的默认相对路径落点，方便在子目录直接处理本地数据文件。

```text
ALS-study/                           # 项目根目录（Project Root）
├── .phaseagent/                     # 项目配置与本地运行态（traces/、state/、logs/ 自动加入 .gitignore）
│   ├── project.json                 #   project_id、项目名、Faculty 增量绑定（add_skills 等）
│   ├── env.json                     #   本项目叠加包记录与独立环境声明
│   ├── faculties/                   #   本项目新增或覆写的 Faculty 定义（可选）
│   ├── skills/                      #   本项目沉淀的专属分析 Skill（可选）
│   ├── state/                      #   旧位置的 SQLite 会话库，仅旧项目可能存在
│   ├── logs/runtime.log             #   本项目进程运行与异常堆栈日志（忽略入库）
│   └── traces/<run_id>/             #   全链路科研留痕与可导出审稿快照（忽略入库）
├── 01_GWAS/                         # ──┐
└── 02_scRNA/raw_counts/             # ──┴─ 在任意子目录下启动，均自动识别为 ALS-study 项目
```

---

## 4. Faculty 与 Skill 的分层定制与对话式配置

### 4.1 全局基准 + 多级可定制（Faculty 与 Skill 均不写死）
官方内置层（`phaseagent/faculties/*.md` 与 `skills/`）提供开箱即用的 16 个角色（1 个主协调者 `research-coordinator` + 15 个专业领域子智能体）与基础技能，但**两者均非写死不可改**：
- 用户可在**用户全局层**（`$PHASEAGENT_HOME/faculties/`、`$PHASEAGENT_HOME/skills/`、`$PHASEAGENT_HOME/config.json`）或**项目层**（`<项目根>/.phaseagent/`）新增自定义 Faculty / Skill，或对已有 Faculty（提示词追加/覆写、权限、工具）和同名 Skill 进行就近覆盖。
- 解析优先级统一为：**`临时 > 项目 > 用户全局 > 官方内置`**。

需要 Polymath 底座配合补齐两项基础能力：
- **`skill_dirs` 原生目录检索**：按层级扫描配置的 Skill 目录（临时、项目 `.phaseagent/skills/`、用户全局、仓库 `skills/` 与 `skills/bioSkills/`），按需加载 `SKILL.md`，彻底取消数百个 `.polymath/skills/` 软链。
- **运行时环境变量替换**：直接支持 `{env:VAR}` 与 `.env` 读取，取消中间渲染文件。

### 4.2 显式增量挂载（取消“默认全员可见”，保持 SKILL.md 纯净）
1. **`SKILL.md` 保持纯标准格式**：仅保留 `name`、`description` 等标准字段，**绝不在 `SKILL.md` 内硬编码归属 Faculty 名**，保证外部 Skill 拷入即可用、不破坏通用性。
2. **不做“放进项目就默认全员可见”的隐式魔法**：新增的项目级或用户全局级 Skill，必须通过配置文件（`.phaseagent/project.json` 或 `$PHASEAGENT_HOME/config.json`）**显式指定挂载到哪几个目标 Faculty**。
3. **显式增量合并语义**：底座合并 Faculty 配置时，对 `skills` 与 `environments` 提供增量字段（`add_skills` / `remove_skills`、`add_environments` / `remove_environments`），在全局基准列表上做集合增减，**严禁因局部配置整块覆盖冲掉原 Faculty 的全局白名单**。

```json
{
  "project_id": "proj_8f3a2c",
  "faculty_overrides": {
    "condensate-research": {
      "add_skills": ["custom-motif-scan"],
      "add_environments": ["proj-custom-env"]
    },
    "clinical-research": {
      "add_skills": ["als-cohort-qc"]
    }
  }
}
```

### 4.3 对话式定制与三道硬围栏
允许用户通过与 PhaSeAgent 对话直接新增或修改 Skill、微调 Faculty 提示词/权限或绑定关系，但**严禁大模型自由发挥裸改配置文件**，所有对话定制必须经过三道硬围栏：
1. **内置元技能约束（`phaseagent-customizer`）**：固化 `skills/SKILL_AUTHORING.md` 模板标准与目录结构，仅在涉及配置或 Skill 修改时唤醒；保持 `SKILL.md` 纯标准格式，不写入硬编码绝对路径或私有 Faculty 名。
2. **确定性机器校验器（`phaseagent validate`）**：所有定制修改必须走专用配置写入接口与校验器过筛，任一项不通过直接打回，绝不落盘：
   - 格式与引用校验：YAML/JSON Schema 合法、目标 Faculty 与 `env` 名称确实存在、`references/` 与 `scripts/` 引用路径在包内且无断链。
   - 质量底线检查：`description` 明确说明能力与触发条件、无本机硬编码路径（如 `/mnt/data/...`）、附带脚本必须通过语法与最小 `--help` / 导入自检。
3. **沙盒落点 + 确认 + 热加载**：默认只写项目层（`.phaseagent/`）或临时层，向用户展示清晰的变更摘要并经 `ask` 确认后再写入，同时主动失效运行时缓存实现**会话内热生效（无需重启进程）**。

### 4.4 Skill 二八分层（不给 560 个 BioSkills 配全量环境）
| 档位 | 范围 | 数量 | 维护与环境策略 |
| --- | --- | ---: | --- |
| **核心精修套组** | 相分离全链条（序列性质、IDR、PhaSePred、PhaSeMotif、FINCHES、CoDropleT、CALVADOS、突变与伙伴发现）+ 高频数据库查询（UniProt、ClinVar、GWAS、HPA、DepMap、CD-CODE 等） | ~25 | 保持确定性 `scripts/`，在元数据中声明推荐环境池（如 `llps-cpu`），配套官方配方与探针 |
| **广谱参考字典** | `skills/bioSkills/` | ~560 | **零改造、零专属环境**。原样挂载作为方法学与代码规范参考，彻底废除对其代码块的正则扫依赖与自动建环境 |

### 4.5 批量扩展新领域能力的技能工坊（`phaseagent forge`）
将现有的 `md-skill-builder` 收编并升级为 PhaSeAgent 内置的独立子命令 `phaseagent forge`（与日常做科研的 16 个对话角色隔离），结合 `Paper2Agent` 的实跑验证思路，在需要引入全新领域能力（如分子动力学模拟）或新论文方法链时按 5 步流水线构建：
1. **调研与任务拆分（先拍板目录）**：调研该领域的权威综述指南（如 LiveCoMS）、主流软件手册与经典教程，产出一份《候选 Skill 拆分计划与所需环境清单》，由用户确认范围后再进入构建。
2. **临时层配环境 + 实跑官方最小样例**：在临时环境层安装对应软件（优先尝试合入现有环境池；硬版本冲突才单建），真实跑通官方最小教程，留存真实输入输出基准夹具并固化 `probe` 探针。
3. **按规范提取并组装 Skill 包**：依据核对过的指南/手册证据段落生成纯标准 `SKILL.md`、`references/`（写清适用条件、参数边界与质控判据）与确定性 `scripts/`。
4. **双门禁验收（不通过绝不发布）**：
   - **代码实跑门禁**：用第 2 步留存的真实样例调用 Skill 脚本跑通，核对输出文件与数值误差。
   - **独立科学审阅门禁**：另起干净审阅会话对照原文核查前提条件、单位与结论边界，防幻觉与逻辑循环验证。
5. **一键准入（Promote）**：验收全部通过后，将环境与 Skill `promote` 升入项目层或全局层，并在对应配置中显式绑定到目标 Faculty。

---

## 5. 三级环境体系与安装细则

### 5.1 独立 Miniforge 零宿主污染三铁律
1. **严禁执行 `conda init` / `mamba shell init`**，绝不修改用户 `~/.bashrc`、`~/.zshrc` 等 shell 启动文件。
2. **严禁读取或修改用户 `~/.condarc`**；底层调用 `mamba` 时强制传入独立 `--rc-file` 与 `MAMBA_ROOT_PREFIX=$PHASEAGENT_HOME/miniforge`，与宿主已有 Anaconda/Miniconda 完全隔离。
3. **`base` 环境保持纯净**，仅承载 `mamba` 自身，禁止在 `base` 安装任何科研包。

### 5.2 三级环境体系（同构 Skill，优先级 `临时 > 项目 > 全局`）

| 层级 | 生命周期与作用域 | 包含形态 | 典型用途 |
| --- | --- | --- | --- |
| **全局层（Global）** | 跨所有项目共享，长期保留 | **① 官方标准池**（运行时只读锁死）<br>**② 用户全局扩展池**（沉淀下来的跨课题独立环境） | 相分离套组、GWAS/Bulk/scRNA 主力底座及跨课题复用工具 |
| **项目层（Project）** | 绑定 `project_id`，随课题长期保留 | **① 课题轻量增量叠加（Overlay）**（不冲突时叠在全局池之上）<br>**② 课题独立 Conda 环境**（有硬版本冲突时单建，同课题共用） | 某课题专属补充包或特定版本工具组合，跨会话无需重装 |
| **临时层（Temporary）** | 仅限当前会话或单次试探 | **临时沙盒环境 / 临时叠加层** | 试跑新论文源码或冷门包，试废后一键 `gc` 清理 |

### 5.3 官方标准环境池规划与分档选装
全局官方标准池按“运行时可共存性 + 硬件体积”划分，与 16 个 Faculty 多对多绑定：

- **相分离专精套组**：
  - `llps-cpu`：LocalCIDER、MobiDB-lite、PhaSePred 及特征工具、FINCHES
  - `llps-motif`：PhaSeMotif（因 Python 3.8 与旧框架锁死单独隔离）
  - `llps-gpu`（按需选装，若 CUDA 冲突则拆为 `llps-codroplet` 与 `llps-md`）：CoDropleT + AF2 表示、OpenMM + CALVADOS
- **常用生信底座套组**：
  - `bio-core`：公共数据库 API、常规统计、回归、生存分析与科研绘图
  - `bio-scrna`：Scanpy、AnnData、Harmony、Scrublet、PyDESeq2、GSEApy、scirpy 等
  - `bio-bulk-r`：统一 R/Bioconductor 池（DESeq2、edgeR、limma、Seurat、clusterProfiler、GEOquery、metafor、coloc、susieR、ggplot2）
  - `bio-gwas-seq`：PLINK 1.9/2.0、bcftools、samtools、bedtools、vcftools、regenie、fastp、minimap2、macs3、blast、mafft 等测序与遗传 CLI

安装时支持按档位选装：`phaseagent env install core` / `llps` / `llps-gpu` / `omics` / `all`。

### 5.4 增量叠加与零重装晋升机制
- **轻量增量叠加（Project / Temporary）**：
  - **Python**：使用 `python -m venv --system-site-packages` 继承目标全局池，并用全局池导出的 `constraints.txt` 锁定底层包版本，避免 `pip` 覆盖或降级底座核心依赖。
  - **R**：设置 `R_LIBS_USER` 指向项目/临时私有库目录，底层自动继承 `bio-bulk-r` 已装包。
  - **Conda 二进制/硬冲突**：在 `$PHASEAGENT_HOME/project-envs/<project_id>/` 或 `scratch-envs/` 下建独立前缀，复用 `$PHASEAGENT_HOME/pkgs/` 同盘硬链接缓存。
- **零重装向上晋升（Promote）**：
  - 临时环境验证可用后，可通过 `phaseagent env promote <name> --to project` 归入当前项目，或 `--to global` 升入用户全局扩展池；项目独立环境亦可直接 `--to global` 跨课题复用。

### 5.5 Faculty 动态匹配与底层执行机制
- 每个 `faculties/<name>.md` 声明默认的官方环境列表；Polymath 启动子智能体时，自动合并 **“该角色绑定官方池 + 关联的全局扩展池 + 当前项目环境 + 当前会话临时环境”**。
- Polymath 的 `bash` 工具增加可选参数 `env`（如 `bash(command="...", env="llps-cpu")`），由底座校验白名单、验证就绪状态并注入独立 Miniforge 的 `mamba run -p` 与 `R_LIBS_USER` 隔离变量。**禁止大模型手写 `conda init`、`source activate` 或硬编码环境路径。**

### 5.6 安装权限门控、探针验收与资源解耦
- **官方池只读**：官方标准池只能由终端 CLI（`phaseagent env install`）安装或更新；Agent 运行科研任务时严禁修改官方池。
- **运行期缺包处置**：发现缺包时，Agent 先检查现有全局/项目环境有无现成替代；确实缺失时向用户说明包名、来源（`conda-forge` / `bioconda` / `PyPI` / `Bioconductor`）与安装层级，**经用户明确确认后方可装入临时层或项目层**。
- **高危与人工边界**：需商业/学术授权软件、未知 GitHub 仓库手动编译、或数 GB 级别模型权重下载，禁止 Agent 自动摸索安装，直接停下由用户处理。
- **探针（Probe）强制验收**：任何环境安装或更新后，必须跑通对应的最小导入与计算探针；探针失败一律标记为未就绪并暴露真实错误。
- **代理继承与显式禁用策略**：环境安装（Installer / `mamba` / `pip` / `R`）默认继承宿主系统代理环境变量（`http_proxy` / `https_proxy` / `all_proxy`）；仅当用户显式设置 `$PHASEAGENT_HOME/config.json` 中的 `env_install.disable_proxy: true` 或环境变量 `PHASEAGENT_ENV_NO_PROXY=1` 时才剥离代理变量。
- **软件与大型数据解耦**：模型权重、参考基因组与数据库统一存放 `$PHASEAGENT_HOME/resources/`，不放入 Conda 环境前缀。

### 5.7 本机既有 Conda 环境的拆解与重整原则
宿主已有个人环境目录（如 `~/conda/envs/`）中通常混有日常环境与早期试跑依赖。建立 `$PHASEAGENT_HOME/` 独立环境管理后，**严禁直接复制或建立软链将旧环境目录迁入**；必须按第 5.3 节各官方标准池的职责边界，逐项拆解梳理出最小干净的依赖清单与版本锁，在独立 Miniforge 中全新安装并通过探针验证，彻底与个人日常环境解耦。

---

## 6. 内置安全沙箱与自动审批（收编 `task-shell` 与 `permission-reviewer`）

废除旧阶段需要手工填写 `run.json` 并单独启动外部守护进程的 `services/task-shell` 与 `services/permission-reviewer` 外挂模式，将隔离与审批能力直接内置进 Polymath 运行底座，做到开箱即用：

1. **五档权限模式**
   - `read-only` 将当前项目和共享资源挂为只读。
   - `default` 允许在当前项目内写入，并按 Faculty 和项目的权限规则决定何时询问。
   - `auto` 自动放行常规项目操作和共享资源读取。灰区命令由内置 DeepSeek 审核，需人工判断时显示理由。
   - `auto-full` 使用同一套确定性策略和模型审核。需要人工判断的操作或审核服务故障时返回拒绝与理由。交互提问也会被拒绝。
   - `full-access` 解除 Bash 的系统沙箱限制。需要盲测隔离的课题使用前四档。
2. `bubblewrap` 在课题沙箱中仅挂回当前 `cases/` 课题，隐藏同级课题、`cases/PROMPTS.md` 和仓库历史目录的内容。原生文件工具直接拒绝跨课题读取，在 Auto 和 Full Auto 下无需用户确认。共享资源在沙箱里只读。
3. 灰区审核仅发送当前操作描述，命中凭据检测规则的请求会跳过远程审核。审核使用服务进程环境中的 `PHASEAGENT_REVIEWER_API_KEY` 或 `DEEPSEEK_API_KEY`，默认模型为 `deepseek-flash`。可通过 `PHASEAGENT_REVIEWER_BASE_URL` 和 `PHASEAGENT_REVIEWER_MODEL` 配置兼容端点。自动审批结果写入项目轨迹。

---

## 7. 全链路运行归档与思维链留痕（收编 `workflow-observer`）

为解决多智能体随机性导致的**论文审稿可追溯自证**问题与**开发期复杂故障排查**问题，废除旧阶段手动配置 `run.json` 拉起 `workflow-observer` 的做法，改为底座原生自动归档（项目模式落 `<项目根>/.phaseagent/traces/<run_id>/`，临时模式落 `$PHASEAGENT_HOME/scratch-runs/<run_id>/`）。

运行归档包含以下五类记录，采用**“完整语义事件纯追加 + 异常残余兜底 + 终态紧凑快照”**机制（过滤占流式事件 99.5% 以上的单字吐字碎片 `*.delta`，运行期仅轻量更新 `run.json` 与增量 `events.jsonl`，避免几十 MB 全量快照在常规工具循环中同步序列化阻塞主线程）：
1. **运行环境与版本快照**：所用模型及关键参数、生效的 Faculty 定义哈希、调用的 Skill 路径与版本、激活的 Conda 环境锁摘要、关键输入文件校验和。
2. **主/子会话拓扑与完整对话流**：`research-coordinator` 与各专业子会话之间的 `task` 派发树、真实子会话 Faculty 归属、用户提问与交互澄清回答、子智能体与协调者完整结论正文（`session.next.text.ended`）。
3. **暴露思维链（Reasoning / CoT）原样留存与中断兜底**：持久化完整推理边界事件（`session.next.reasoning.ended` 及推理 Token 统计）；若步骤中途报错中断或进程退出，内存中的未闭合流缓冲会自动刷入 `*.partial` 事件，确保半截中断点一字不漏。
4. **工具执行、审批与后端运行日志全记录**：每次 Bash / MCP / Skill 调用的精确入参、工作目录、所用 `env`、标准输出/错误、退出码、起止耗时与审批判定依据；同时自动关联 `.phaseagent/logs/runtime.log` 中对应时间窗的进程级异常与路由错误告警。
5. **实时检视与一键离线审稿包导出（`phaseagent trace`）**：提供 `phaseagent trace list | view | export | compare`，支持直接从语义事件流实时归约最新工作流（`view --serve` 动态刷新），并可一键导出自动脱敏（剥离密钥与本机隐私路径）的单文件 `workflow.html` 与 `events.jsonl`，直接作为论文补充材料或审稿回复附件离线打开审阅。

---

## 8. 运行、交互范式与调试机制设计（取代 60+ 静态 `instances` 目录）

### 8.1 交互式澄清主范式（防跑偏、防“先射箭后画靶”）
科研实证课题**不采用无头模式下的单条 prompt 盲跑**：简短 prompt 容易导致结果偏离真实诉求，而把所有路线写死在超长 prompt 里又会陷入“先射箭后画靶”的质疑。科研课题采用以下标准交互范式：
1. **工作区就绪 + 简短自然提问**：先由维护人员（或编程 AI）建好干净的标准课题工作区并放入只读 `inputs/`；用户在终端进入该目录启动交互式 `phaseagent`，仅输入简短、真实的科学问题。
2. **主动追问与分歧对齐**：`research-coordinator` 接手后，必须在派发重型计算前识别会实质影响生物学结论的关键分歧点与隐含假设（如疾病亚型边界、已知靶点复核 vs 新候选发现、证据门槛、物种/样本范围、计算资源开销），用研究者熟悉的语言向用户追问澄清；执行中途遇到证据冲突或路线分岔同样在检查点汇报拍板。
3. **全程留痕自证**：从“简短初始提问 → Agent 主动追问 → 研究者拍板 → 子智能体执行与思维链（CoT）”全部原样记入 `traces/<run_id>/`，论文审稿时可直接证明研究规划与发现过程由 Agent 真实完成。

### 8.2 调试期隔离与对比能力
将**“系统配置版本”**、**“课题工作区（Project）”**与**“单次执行记录（Run）”**彻底解耦，调试不同思路时不再复制 `instances/xxx-日期` 目录：

1. **以 `Run` 为粒度的多次对比留痕**：同一项目内支持带标签与参数覆写运行（如 `--tag exp-v2 --model ...`），每次生成独立 `run_id` 与完整归档，支持 `phaseagent trace compare <runA> <runB>` 横向对比执行路径、耗时与结果差异。
2. **无污染临时沙盒模式（`phaseagent --scratch`）**：自动分配干净临时工作目录（支持只读引用测试数据集），专用于调试新工作流或复现 bug，跑完随时清理，不污染正式课题目录。
3. **单 Faculty 直连调试（`phaseagent --faculty <name>`）**：调试期支持跳过顶层协调者，直接进入指定专业子智能体会话，单步验证提示词、Skill 触发与环境命令，缩短反馈回路并节省调用开销。
4. **开发态源码直读与发布态安装分离**：
   - **开发态**：通过软链 `~/.local/bin/phaseagent -> <repo>/bin/phaseagent` 直接运行仓库源码（经 `bun` 拉起 `polymath`），修改 `phaseagent/faculties/` 与 `skills/` 无需 `prepare` 拼装软链即可立即发起下一次调试。
   - **发布态**：通过仓库根目录 `install.sh` 安装独立入口与 `$PHASEAGENT_HOME` 运行时布局。

---

## 9. 工程文档与论文实证课题（实验结果）管理规范

### 9.1 物理分家原则
仓库 `docs/` 只存放“PhaSeAgent 软件本身的设计、使用与维护文档”；支撑发论文的科研课题（如神经退行性疾病、TNBC、FUS 伙伴发现等）各自作为独立标准项目放在 `cases/<study>/`（或指定课题路径）。**严禁把科研数据表、提示词或插图混进 `docs/`**，也严禁把修代码 bug 的冒烟日志和科研实验结果混放。

### 9.2 工程文档规范（`docs/`）
```text
docs/
├── INDEX.md                  # 【唯一总目录】列出当前所有有效文档、状态与一句话用途
├── architecture/             # 现行设计规范（活文档）
├── guides/                   # 安装、环境管理、调试排错手册（活文档）
├── decisions/                # 重大架构决策记录
└── archive/                  # 过期文档归档（只读，不作为现行依据）
```
三条写文档铁律：① 先查 `docs/INDEX.md` 再找/写文件，增删文档同步更新目录；② 活文档**原地迭代**，严禁新建带日期的重复方案副本；③ 文档开头标注状态（`现行有效 | 设计草案 | 已归档`），过期文档及时移入 `archive/`。

### 9.3 论文实证课题工作区与实验结果契约
```text
cases/<study-name>/
├── .phaseagent/
│   ├── project.json                # 固定 project_id 与项目级增量绑定
│   └── traces/<run_id>/            # 【底层机器留痕】会话树、思维链(CoT)、工具原始输出、workflow.html
├── README.md                       # 课题科学目标、输入说明与当前正式采用结果指针
├── REGISTRY.md                     # 【实验总台账】记录每轮实验 directory / run_id / 改动点 / 状态(正式采用|对照|废弃) / 结论
├── inputs/                         # 原始输入与参考集（只读，附来源说明）
├── experiments/                    # 【各轮实验产物】<YYYYMMDD>-<简短标签>/
│   └── 20261124-discovery/
│       ├── run-meta.json           #   关联的 trace run_id、模型、配置快照与环境锁摘要
│       ├── summary.md              #   本轮人话总结：参数/策略、核心发现、问题与上轮对比
│       ├── tables/                 #   最终干净的结构化结果表（CSV/TSV）
│       ├── figures/                #   本轮图表及绘图脚本指针
│       └── work/                   #   中间计算文件与缓存（可清理）
└── deliverables/                   # 【论文/汇报取用区】只放台账中标为“正式采用”的最终表与图
```
协同分工：**编程 AI** 负责按此模板初始化干净工作区并遵守 `docs/INDEX.md`；**PhaSeAgent（`research-coordinator`）** 在科研任务交付阶段自动生成 `run-meta.json`、`summary.md`，归整 `tables/` 与 `work/`，并在 `REGISTRY.md` 追加记录。

---

## 10. 存量仓库其余待收口事项清单

1. **配套文献与本地模型服务统一纳管**：将 `services/rag-local/`（本地 embedding / MinerU 启停）、`services/research-tools/`（论文全文解析与页图 MCP）及 `scholar-rag-mcp/` 只读文献库检查统一收进 `phaseagent service` 与 `phaseagent doctor`。
2. **硬编码工具与权重配置清理**：将 `resources/execution/condensate-tools.json` 等散落的工具入口和模型权重路径统一迁入 `$PHASEAGENT_HOME/resources/` 配置解析，消除实例启动时的手工拷贝补丁。
3. **`skills/` 存量去重与历史残留清理**：合并去重现有的 7 个反防御写作重复 Skill（同步清理 `.opencode/skills/` 软链）；清理早期遗留在 `skills/faculties/` 与 `skills/idr-prediction/faculty/` 中的旧版角色文件。
4. **测试体系分层重组**：将根目录现有 `tests/` 拆分为 Polymath 底座单测、各环境池 `probes/` 探针验收测试、以及核心科研 Skill 脚本回归测试。

---

## 11. 分阶段实施路线

1. **阶段一：Polymath 底座能力补齐**
   - 实现 `phaseagent` CLI 入口与 `.phaseagent/` 向上寻根（含固定 `project_id` 读写及未命中分流）。
   - 支持配置级 `skill_dirs` 直接检索与运行时 `{env:VAR}` / `.env` 解析。
   - 支持 Faculty 增量覆写合并（`add_skills` / `remove_skills`、`add_environments` / `remove_environments`）、对话式配置管理工具与运行时缓存热加载。
   - 接入 `bash(command, env)` 环境路由与 `$PHASEAGENT_HOME` 独立环境解析。
   - 收编内置沙箱与三级原生审批链、全链路运行归档（含思维链留痕）以及 `--faculty` / `--scratch` / `--tag` 调试运行模式；对齐交互式澄清与标准实验交付契约。
2. **阶段二：仓库目录重排、16 个 Faculty 收口与存量清理**
   - 建立 `phaseagent/` 与 `cases/` 目录，将 16 个 Faculty 迁移为 `phaseagent/faculties/*.md` 单一来源；整理 `docs/` 并归档 `docs/project/` 历史记录。
   - 落地 `phaseagent-customizer` 元技能与 `phaseagent validate` 强校验器；精修核心 ~25 个相分离与数据库 Skill 的环境声明，停用 `bioSkills` 自动化扫依赖脚本。
   - 完成第 10 节存量清理（去重反防御写作 Skill、清理硬编码资源路径、统一文献/模型服务入口、重组 `tests/`），并将旧 `instances/`、过程 `runs/` 与历史遗留目录移入 `archive/`。
3. **阶段三：独立 Miniforge 与三级环境管理器落地**
   - 落地 `phaseagent env status | install | promote | gc` 与 7 个官方标准池的确定性配方及探针。
   - 对宿主既有个人环境（如 `~/conda/envs/`）做依赖拆解与全新重建，不直接复制旧环境；验证新入口完全替代 `./pm start research-v2` 后下线旧过渡脚本。
4. **阶段四：技能工坊（`phaseagent forge`）升级收编**
   - 将 `md-skill-builder` 升级并收编为 `phaseagent forge`，打通“文献/教程调研 → 临时环境实跑留基准 → 规则提取 → 实跑与独立科学审阅双门禁 → `promote` 准入”闭环。
