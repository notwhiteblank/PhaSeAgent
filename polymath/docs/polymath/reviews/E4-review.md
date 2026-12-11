# E4 Code Review

> 按 §16.0 协议第 5 步执行。本 session 运行环境无子派发通道（无 task 工具），故由实施 session 在本包全量 diff 上按同一标准执行严格自查：对照规格 §7.5/§8/§14（C19/C20）/§15/§16.5、仓库与 `packages/polymath` 风格、E3 遗留三项、基线回归证据。阻断级发现须在提交前修复。

## Review Scope

`git diff`（7 个已跟踪文件）+ 未跟踪新增（src 5 + 测试 3；`docs/superpowers/` 除外，非本包）—— E4 全部 diff。

## Files Reviewed

| File | Type |
|------|------|
| `src/faculty/env/version.ts` | 新增（比较器纯函数） |
| `src/faculty/env/toolmap.ts` | 新增（名称映射） |
| `src/faculty/env/tools.ts` | 新增（探测/分派/.tools 安装/注记） |
| `src/faculty/env/adapters/renv.ts` | 新增（§7.5 真适配器） |
| `src/faculty/env/bootstrap.ts` | 修改（`findInPath` 实时 PATH 查找；detect 改用） |
| `src/faculty/env/adapters/conda.ts` | 修改（`resolveChannelBinary` 共享） |
| `src/faculty/env/adapters/index.ts` | 修改（`Renv` 分派、`manualSnapshot` 可选契约、删占位） |
| `src/faculty/env/activate.ts` | 修改（`.tools/bin` → `companion_tools_bin`；manual 分派） |
| `src/faculty/env/provision.ts` | 修改（工具解析接入、`env_bootstrap` session 询问） |
| `src/faculty/env/index.ts` | 修改（provide 增 Permission） |
| `src/faculty/env/registry.ts` | 修改（`tools?` 字段） |
| 测试：version（9）/tools（14）/adapters-renv（5） | 新增 |

## Spec 逐条对照（§16.5 内容 1-6）

1. **`version.ts`（§8.3）**：精确/通配/`>=`/`>`/`<=`/`<`/`^` 全支持；逐段数字比较、缺失补 0；caret 上界按首个非零段推进（`^1.2`→`<2`，`^0.2`→`<0.3`，`^0.0.3`→`<0.0.4`）；非法约束 → `satisfied: true` + `note`。✓
2. **`toolmap.ts`（§8.2）**：映射表与 spec 逐行一致（含 `g++`→`gcc`、`R`/`r`→`r-base`）；未收录 → `undefined` → 跳过+注记。✓
3. **`tools.ts`（§8.1/§8.2）**：探测（实时 PATH `findInPath` + `--version` 首个 `\d+(\.\d+)*` best-effort）→ system 满足记 `host: <ver>` 跳过 / 不满足/缺失转安装 / managed 直装；`create|update -y -p <envDir>/.tools -c conda-forge <mapped...>`；注记四词 + `degraded:` 入注册表 `tools` 字段。✓（`skipped: unparseable` 按 C19 优先于 §8.1「转安装」，见偏差。）
4. **`provision.ts` 收尾接入**：管理器安装成功、`installed` 标记前解析工具；工具失败 catch 收敛为降级注记、环境仍 `installed`（已测）。✓
5. **`adapters/renv.ts`（§7.5）+ 分派**：r-base（conda-forge）→ 前缀库；再 `R_LIBS_USER=<dir>/renv/library Rscript -e 'renv::restore(lockfile=...)'`；`hook` 手工构造 `PATH=<prefix>/bin:$PATH; R_LIBS_USER=...`；CRAN 不可达 → `failed`。`adapterFor` 接入。✓
6. **激活 `.tools/bin` 段**：`loadOrCompute` 统一产出 `companion_tools_bin`，§9.3 合并算法（E3）原样注入且排自身段之后。✓

## 边界核对

- 未动激活主合并算法结构（仅补段来源）；未做 HTTP/SDK/TUI/import 侦察（E5）。✓
- 未改既有测试使其通过（对既有测试零修改；仅新增）；未改生成代码。✓
- `Bun.which` 换 `findInPath` 的必要性已证（Bun.which 读进程启动 PATH 快照，运行时 PATH 变更无效，测试无法确定性屏蔽宿主二进制）；生产语义等价（启动后 PATH 不突变）。✓

## Findings

### 阻断项

无。自查发现问题均于提交前修复（见下）。

### 已修复的问题（自我审查迭代）

1. **Effect 生成器显式 `: Effect.Effect<...>` 返回注记破坏推断**：`probeTool`/`resolveTools`/`bootstrapConfirm` 初版在生成器上标注 Effect 类型，推断错乱；移除注记由 `Effect.fn(Untraced)` 自推，typecheck 转绿。
2. **`.tools` 阻断文件落在 `test.directory` 而非 cache envDir**：degrade 集成测初版把阻断写进临时实例目录，而 owned 环境装在 `Global.Path.cache/faculty-envs/<key>`，conda 真实装成功注记 `installed`；改写到真实 envDir 后降级路径生效。
3. **测试 PATH 替换破坏假脚本 shebang**：`usingPath(bin, ...)` 全量替换 PATH 使 `/usr/bin/env bash` 找不到 bash → 版本无法解析误判；改为 `bin:/usr/bin`（屏蔽 miniforge condabin 但仍可跑 bash/env）。另注意 `/opt/anaconda3/bin/conda` 同样具 conda 二进制，PATH 裁剪策略不可靠 → degrade 集成测试弃 PATH 方案改用 `.tools` 阻断文件，确定性更高。
4. **模块加载期 top-level fetch 仅在有通道二进制时执行**（conda 缺失短链短路），避免无网络宿主被 8s 超时拖慢。
5. **renv 真实 restore 的断言**：空 Packages lockfile 下 `renv/library` 不会含 `renv` 包（restore 不注入自身），断言改为 `prefix/lib/R/library/renv/DESCRIPTION` + `renv/library` 目录存在。
6. **lint 清理**：`caretUpperBound` 的 `upper[bumpAt]!`（no-unnecessary-type-assertion）与 renv provision 尾段 `consistent-return` 修掉；本包新增 warning 为 0（互除 E3 既有后总量还降 1）。

### 非阻断/记录在案

1. `findInPath` 不校可执行位（best-effort，work-log 遗留 1）。
2. 工具解析不含在 `install.timeout` 闸门（偏差 8）。
3. session `env_bootstrap` 询问在本宿主（conda/micromamba 齐全）无自动化用例，结构已就绪（work-log 遗留 3）。
4. `faculty handoff integration > isolate: zerotail ...` 5s 绑为既有定时敏感集成测，单跑/另一全量通过、同文件连跑 2 pass/1 fail，非本包路径；记录在案不阻断。

## 风格一致性检查

- 模块自导出（`export * as …`）：✓；Effect `const` 优先、绑定命名、无解构、无 import 别名、无 try/catch（除 `parseSnapshot` 既有容错）、无 `any`：✓
- 子进程一律 `Run.run`（ChildProcessSpawner + ChildProcess.make）：✓；超时沿用既有 provision 闸门：✓
- 测试 bun:test + testEffect + it.effect/live/instance，不 mock 全局对象，PATH/临时脚本/conda/R 全真实，守卫 `describe.skipIf` + repodata 探测：✓
- 未安装新依赖：✓

## 回归与证据

- `test/faculty/env/`：**111 pass / 0 fail**（E3 83 → +28）。
- `test/faculty/ test/session/ test/tool/ test/permission/`：**1031 pass / 7 skip / 1 todo / 1 fail**（失败 ⊆ 基线）。
- 全量 `packages/polymath`：**3495 pass / 22 skip / 1 todo / 6 fail**（E3 基 3468/22/1/5；+27 pass、+28 新增；5 项失败与基线名单逐名一致，第 6 项为摇摆的既有 handoff 集成测，见 work-log）。
- `bun typecheck`（polymath、core）：exit 0。
- `bun run lint`（根）：**4959 warnings / 1 error**（E3 基 4960/1；error 仍为既有生成代码 `client-error.ts`）。

## 结论

符合规格 E4 内容 1-6 项与验收 1-6 项；E3 遗留三项（`.tools` 段 / renv / bootstrap 询问）全部落实；基线回归达标（全量仅 1 项既有 flake 摇摆，非本包涉及路径）。无阻断问题，可提交。