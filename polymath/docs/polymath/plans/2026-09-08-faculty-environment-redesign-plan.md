# Faculty Environment 重构（Phase A 重命名 + Phase B env 重构）实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: 按仓库监督者协议（spec §16）以 subagent 一包一 session 顺序执行；步骤用 checkbox（`- [ ]`）跟踪。

**Goal:** 将 polymath 的环境管理从「多管理器代码适配器」重构为「miniforge 统一 + agent/skill 驱动」，并先把整个项目 polymath → polymath 全量重命名。

**Architecture:** 两步走。Phase A 纯机械重命名（无行为变化，全量回归）；Phase B 在重命名后的基线上删除 6 套管理器适配器与确定性安装管线，改为「工作 skill 声明 `dependencies` + env 管理 skill 决定怎么装 + 代码只做 status/remove/prompt 块/miniforge 配置」。

**Tech Stack:** TypeScript / Bun / Effect（`@polymath-ai/*` 包）、miniforge（conda+mamba+micromamba）、archify（架构图）。

**Spec:** `docs/polymath/specs/2026-09-08-faculty-environment-redesign.md`（rev2，取代 09-02 版）。

## Global Constraints

- 默认分支 `dev`；短分支名 ≤3 词、连字符分隔、无斜杠、无 `feat/` 前缀。
- conventional commit：`type(scope): summary`；type ∈ feat/fix/docs/chore/refactor/test。
- 测试不得从仓库根跑；从 `packages/polymath`（重命名后）跑 `bun test` / `bun typecheck`；lint 从根跑 `bun run lint`。
- 不 mock `globalThis.*`；真实实现不复制逻辑进测试。
- 不改 `src/generated`、`src/generated-effect`；改 Protocol/HttpApi 后从 `packages/client` 跑 `bun run generate`。
- 每包一个主题提交；改前 `git status`+`git diff` 核对，禁止越界改文件。
- Phase A 完成判据：`git grep -i polymath` 清零（白名单例外逐条登记并注明原因）。
- 密钥严禁入库/入 faculty/skill/manifest 文件。

---

## Phase A：polymath → polymath 全量重命名

分支 `rename-polymath` 自 `dev` 切出，A1–A3 完成后 `--no-ff` 合入 `dev`。

### Task A1: 目录与包名重命名

**Files:**
- 目录重命名：`polymath-dev/` → `polymath/`、`packages/polymath/` → `packages/polymath/`（用 `git mv` 保持历史）。
- 全部 `packages/*/package.json`、根 `package.json`、`bunfig.toml`、`turbo.json`、`flake.nix`、`flake.lock`、`.github/**`、`patches/**` 中 `@polymath-ai` → `@polymath-ai`、`polymath` 包名/二进制名。
- 源码 import：`@polymath-ai/...` → `@polymath-ai/...`（`packages/*/src/**`、`packages/*/test/**`）。
- `packages/core/src/global.ts:10` `const app = "polymath"` → `const app = "polymath"`（该常量驱动 `~/.config`、`~/.cache`、`~/.local/share`、`~/.local/state`、tmp 全部路径）。
- `packages/core/src/global.ts:34` `POLYMATH_TEST_HOME` → `POLYMATH_TEST_HOME`（及测试里全部引用处）。

**Steps:**
- [ ] `git mv polymath-dev polymath` 前先 `git checkout -b rename-polymath dev`。
- [ ] 逐目录 `git mv packages/polymath packages/polymath`。
- [ ] 批量替换包 scope：`rg -l '@polymath-ai' | xargs sed -i 's/@polymath-ai/@polymath-ai/g'`（先 dry-run 核对）。
- [ ] 改 `core/src/global.ts` 的 `app` 常量与 `POLYMATH_TEST_HOME`。
- [ ] `bun install` 重新生成 `bun.lock`（scope 变更后）。
- [ ] 验证：`bun typecheck`（`packages/polymath`）exit 0。
- [ ] 验证：`bun test`（`packages/polymath`）对齐 E0 基线（3381 pass / 7 fail 等，不新增失败）。
- [ ] Commit：`refactor(polymath): rename packages and npm scope polymath → polymath`。

### Task A2: 路径与标识重命名

**Files:**
- `.polymath/` → `.polymath/`（运行时项目目录约定；`agent.ts`、`config/*`、`paths.ts`、`skill/*` 中所有 `.polymath` 字符串）。
- 环境变量 `POLYMATH_*` → `POLYMATH_*`（`POLYMATH_CONFIG_DIR`、`POLYMATH_MICROMAMBA_URL`、`POLYMATH_*` 等，全仓 `rg 'POLYMATH_'`）。
- CLI 二进制名与文案 `opencode` → `polymath`、`OpenCode` → `Polymath`、`openCode` → `polymath`（CLI help、TUI 横幅、错误提示、provider 提示词文本）。
- `install` 脚本、`flake.nix`、`.github` CI 中的二进制名与路径。

**Steps:**
- [ ] `rg '\.polymath'` 逐一改为 `.polymath`（排除 `.git` 历史、`node_modules`、`bun.lock` 白名单登记）。
- [ ] `rg 'POLYMATH_'` → `POLYMATH_`（测试里 `POLYMATH_TEST_HOME` 已在 A1 改，此处处理其余）。
- [ ] `rg -i 'opencode'` 分批替换为 `polymath`（区分大小写：`OpenCode`/`openCode`/`OPencode` 逐类处理）。
- [ ] 验证：`git grep -i polymath` 输出只剩白名单例外（逐条登记原因）。
- [ ] 验证：`bun typecheck` + `bun test`（`packages/polymath`）不新增失败。
- [ ] Commit：`refactor(polymath): rename paths, env vars and CLI strings polymath → polymath`。

### Task A3: 跨仓库引用 + 收尾

**Files:**
- `skills/*/docs/**`、`skills/skills-catalog.md`、`skills/protein-research-design.md`、`skills/faculties/*.md` 中对 `polymath-dev/packages/polymath/...` 的路径引用 → `polymath/packages/polymath/...`。
- `scholar-rag-mcp/`、`rag_modules/`、`PhaSePred/` 中引用 `polymath` 路径处（只改路径引用，不动它们自身产品名）。
- `docs/polymath/**` 中 `polymath` → `polymath`（spec/work-log/reviews）。

**Steps:**
- [ ] 逐仓库 `rg -i polymath` 清引用，白名单例外登记（如第三方协议、历史文档）。
- [ ] 验证：`git grep -i polymath` 清零 + 白名单清单落盘 `docs/polymath/rename-whitelist.md`。
- [ ] 验证：根 `bun run lint` 对齐基线（不新增 error）。
- [ ] Commit：`chore(polymath): sync cross-repo references after rename`。
- [ ] `git checkout dev && git merge --no-ff rename-polymath`。

---

## Phase B：env 重构

分支 `faculty-env-redesign` 自重命名后的 `dev` 切出。

### Task B1: 删除废弃代码（§3 清单）

**Files:**
- 删除 `packages/polymath/src/faculty/env/adapters/{index,venv,uv,conda,pixi,renv}.ts`。
- 删除 `packages/polymath/src/faculty/env/{provision,hash,activate,bootstrap,tools,toolmap,version,layout,run,registry}.ts`。
- 删除 `packages/polymath/test/faculty/env/` 下 18 个测试（`activate,adapters-others,adapters-renv,adapters-venv,bootstrap,events,hash,lazy-install,provision,registry,runtime-injection,schema,source-base,status-block,status,tool-faculty-env,tools,version`）。
- 改 `packages/polymath/src/tool/faculty-env.ts`：删 `install` action。
- 改 `packages/polymath/src/cli/cmd/faculty.ts`：删 `faculty install` 命令分支。
- 改 `packages/schema/src/v1/session.ts`：删 `FacultyEnvProvisioning/Provisioned/Failed` 事件（`faculty.env.*`）。
- 改 `packages/polymath/src/session/prompt.ts`：删 `FacultyEnv.ensure` 调用与 `env` 注入（`prompt.ts:1389-1406`）。
- 改 `packages/core/src/session/compaction.ts`：删 handoff 环境行。
- 改 `packages/polymath/src/agent/agent.ts`：删 `faculty_install`/`env_bootstrap` 权限登记。
- 改 `packages/polymath/src/effect/app-runtime.ts`：收缩 FacultyEnv 层接线依赖。

**Steps:**
- [ ] 删除上述文件与测试，`bun typecheck` 定位并清除残余 import（`rg 'faculty/env' packages/polymath/src`）。
- [ ] 改 `tool/faculty-env.ts`、`cli/cmd/faculty.ts`、`schema/src/v1/session.ts`、`prompt.ts`、`compaction.ts`、`agent.ts`、`app-runtime.ts`。
- [ ] 验证：`bun test`（`packages/polymath`）——删除文件对应的测试不再被引用，其余不新增失败。
- [ ] Commit：`refactor(polymath): remove deterministic env adapters and install pipeline (B1)`。

### Task B2: 重写 env 模型 + miniforge 配置

**Files:**
- Create `packages/polymath/src/faculty/env/schema.ts`（精简：`env` 名 pattern、miniforge path 校验）。
- Create `packages/polymath/src/faculty/env/manifest.ts`（读写 `.env-manifest.md`：`read/appendChannel`）。
- Create `packages/polymath/src/faculty/env/scan.ts`（扫描 `envs/` 目录 + 读 manifest → `EnvStatus[]`）。
- Create `packages/polymath/src/faculty/env/detect.ts`（PATH 解析 + 常用位置探查 → `Candidate[]`）。
- Rewrite `packages/polymath/src/faculty/env/index.ts`（`status/remove` 仅此二法；去 `provision/activate/ensure`）。
- Modify `packages/polymath/src/faculty/index.ts`（`environments: string[]`、去 `primary`/`environment` 糖）。
- Modify `packages/core/src/v1/config/faculty.ts`（镜像 `environments` 数组）。
- Modify `packages/core/src/v1/config/config.ts`（新增 `miniforge` 块：`{ path }`，校验 `bin/conda|bin/mamba|condabin/conda`）。
- Modify `packages/polymath/src/session/system.ts`（prompt 块重写：env 名/路径/激活命令/inventory/指向 env skill）。
- Modify `packages/polymath/src/tool/faculty-env.ts`（`status`/`remove` 落地到 scan/remove）。
- Create CLI `packages/polymath/src/cli/cmd/miniforge.ts`（`polymath env init`、`polymath miniforge <path>`）+ 挂入命令树。
- Modify `packages/polymath/src/cli/cmd/faculty.ts`（删 `env status/remove/prune`，env 全局命令迁到 miniforge.ts）。
- 启动横幅：TUI/CLI bootstrap 处检测 `miniforge.path` 未配置 → 非阻断提示。
- TUI `/env` 命令：Modify `packages/tui/src/app.tsx`（命令表加 `faculty.env.list`，`slashName: "env"`，`dialog.replace(() => <DialogFacultyEnv />)`）；Create `packages/tui/src/component/dialog-faculty-env.tsx`（只读展示当前 faculty 的 env：名/路径/inventory/状态，范本 `dialog-faculty.tsx`）；Modify `packages/tui/src/context/sync.tsx:166-177`（`fetchFacultyEnvStatus` 改为新模型 EnvStatus 形状）。

**Steps:**
- [ ] 写 `schema.ts` + `manifest.ts` + `scan.ts` + `detect.ts` 及对应测试（`packages/polymath/test/faculty/env/{schema,manifest,scan,detect}.test.ts`）。
- [ ] 写 `detect.test.ts`：PATH 解析（`which mamba` 假脚本 → 上推根）+ 位置探查 + 去重排序。
- [ ] 改 config（`miniforge` 块 + 校验）+ 测试。
- [ ] 改 `faculty/index.ts` + `config/faculty.ts`（`environments: string[]`）+ 解析测试。
- [ ] 重写 `env/index.ts`（status/remove）+ `system.ts` prompt 块 + 测试。
- [ ] 写 `miniforge.ts` CLI（`env init` 交互、`miniforge <path>`）+ 启动横幅。
- [ ] TUI `/env` 命令 + `DialogFacultyEnv` + `sync.tsx` 状态形状更新。
- [ ] 验证：`bun typecheck` + `bun test`（`packages/polymath`）全绿；CLI 冒烟 `polymath env init`/`polymath miniforge <path>`/`polymath env status`。
- [ ] Commit：`feat(polymath): rewrite faculty env as miniforge + agent/skill model (B2)`。

### Task B3: env 管理 skill（已随规格前置写出，本包校验 + 接入）

**Files:**
- `skills/faculty-env/SKILL.md`（已写，本包复检内容一致性）。

**Steps:**
- [ ] 复检 `skills/faculty-env/SKILL.md` 决策流程/目录布局/激活/manifest/冲突规则与 spec §8 一致。
- [ ] 在 `skills/skills-catalog.md` 登记（运行 `python list_skills.py -o skills-catalog.md`）。
- [ ] Commit（skills 仓库）：`feat(skills): add faculty-env management skill`。

### Task B4: 迁移现有 faculty 与工作 skill

**Files:**
- `skills/faculties/protein-research.md`：`environments: [phasepred]`（字符串数组，删 `manager: pixi`/`manifest`/`primary`）。
- `skills/phase-separation/SKILL.md`、`skills/seq-properties/SKILL.md`、`skills/idr-prediction/SKILL.md`：frontmatter 加 `dependencies: [...]`（localcider、ESpritz、catgranule 等，只写软件名）。
- 更新这些 skill 正文里 `pixi run --manifest-path ...` 的执行说明 → `mamba run -p <phasepred prefix>`（参照 `skills/faculty-env/SKILL.md`）。

**Steps:**
- [ ] 改 `faculties/protein-research.md` frontmatter 与正文环境说明。
- [ ] 给三个 skill 加 `dependencies` frontmatter + 正文执行命令改为 mamba 激活。
- [ ] 验证：`python list_skills.py` 能解析出 `dependencies`（list_skills 只读 name/description，dependencies 作为 meta 透传，无需改脚本）。
- [ ] Commit：`feat(skills): migrate faculties and skills to miniforge env + dependencies`。

### Task B5: 架构图 + E2E 收尾

**Files:**
- `faculty-env-model.architecture.json` / `.html` / `.visual-check.json`（仓库根，已随规格前置重生成，本包复检）。
- `docs/polymath/work-log/` 记录 E2E 结论。

**Steps:**
- [ ] 复检架构图与 spec §8 一致（已 deliver，0 error 0 warning）。
- [ ] E2E：miniforge 重建 `phasepred` env（`mamba create -p ... python=3.12` → `pip install localcider` → git 拉 catgranule → 用户提供 ESpritz），跑通 `phase-separation` 本地预测。
- [ ] 记录 `docs/polymath/work-log/`；全量回归 + typecheck + lint。
- [ ] Commit：`feat(polymath): faculty env redesign E2E (B5)`；`docs(polymath): record redesign work-log`。
- [ ] `git checkout dev && git merge --no-ff faculty-env-redesign`。

---

## 执行与验证

每包按 spec §16 监督者协议：顺序单工、派发全新 subagent、包内测试 + `bun typecheck`（`packages/polymath`）+ 根 `bun run lint` 对齐基线、派发审查子 agent、conventional commit。任一包两次修复不过即暂停回报。

Phase A 完成判据 = `git grep -i polymath` 清零（白名单登记）；Phase B 完成判据 = E2E（miniforge 重建 `phasepred` 跑通相分离预测）。
