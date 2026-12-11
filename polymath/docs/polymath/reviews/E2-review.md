# E2 Code Review

> 按 §16.0 协议第 5 步执行。本 session 运行环境无子派发通道（无 task 工具），故由实施 session 在本包全量 diff 上按同一标准执行严格自查：对照规格 §7/§11/§12/§13.1/§14、仓库与 `packages/polymath` 风格、E1 遗留 A/B/C、基线回归证据；阻断级发现须在提交前修复。

## Review Scope

`git diff`（11 个已跟踪文件）+ 未跟踪新增（`docs/superpowers/` 除外，非本包）+ 新增源码/测试文件 — E2 全部 diff。

## Files Reviewed

| File | Type |
|------|------|
| `packages/schema/src/v1/session.ts` | 修改（三事件 + 清单） |
| `packages/polymath/src/faculty/env/run.ts` | 新增（子进程助手） |
| `packages/polymath/src/faculty/env/bootstrap.ts` | 新增（§7.7） |
| `packages/polymath/src/faculty/env/layout.ts` | 新增（基址/布局/解析） |
| `packages/polymath/src/faculty/env/provision.ts` | 新增（编排） |
| `packages/polymath/src/faculty/env/adapters/{index,venv,uv,pixi,conda}.ts` | 新增（契约+4 适配器） |
| `packages/polymath/src/faculty/env/index.ts` | 修改（status/provision/remove/prune/activate 壳） |
| `packages/polymath/src/faculty/index.ts` | 修改（source-aware 基址标记，E1 遗留 A） |
| `packages/polymath/src/config/faculty.ts` | 修改（md 来源注入） |
| `packages/polymath/src/effect/app-runtime.ts` | 修改（AppLayer 挂 FacultyEnv.node） |
| `packages/polymath/src/cli/cmd/faculty.ts` | 修改（install/remove/env 命令树） |
| 测试：`adapters-venv`、`adapters-others`、`provision`、`events`、`bootstrap`、`source-base`（新增）；schema/polymath 的 event-manifest、legacy-event、help-snapshots（golden 更新） | 新增/修改 |

## E1 遗留 A/B/C 复查

- **A（source-aware 相对解析）**：`options.__faculty_base` 标记在 md（`config/faculty.ts` → `source_base` → `fromConfig`）、远程（pull 缓存目录直注）、`write()`（运行态）三处落位；`Layout.baseFor` 优先标记、回退 worktree 根；`status`/`provision` 同源同路。`source-base.test.ts` 两个方向断言通过。✓
- **B（注册表缓存失效）**：`index.ts` 已移除 InstanceState 注册表缓存，`status`/`provision`/`remove`/`prune` 全直读磁盘；provision 写后 status 同进程可见（provision 幂等/漂移测覆盖）。✓
- **C（适配器 detect）**：`status` 的 `managerAvailable` 改经 `adapterFor(manager).detect(spec)`，`mode` 经适配器 `mode()`（共享 `pointerDetection` 承接 E1 `resolveMode` 语义，see §7.6）。✓

## Findings

### 阻断项

**无。** 自查中发现的问题均在提交前修复（见下）。

### 已修复的问题

1. **适配器忽略非零退出（行为级，提交前修复）**：初版 venv 适配器只 `Run.run` 到 pip/venv 命令但不断言退出码 → `__nonexistent_pkg__` 安装失败仍被标 `installed`。已增加 `Run.runChecked`（非零退出 → typed Error），venv/uv/pixi/conda 的主安装命令全部改用；失败路径测试（provision-fail/events-fail）由此转绿。
2. **effect 4.0.0-beta.83 的 timeout tag 类型/运行时漂移（提交前修复）**：`catchTag("TimeoutError")` 类型可过但运行时失败对象 `_tag:"TimeoutException"` 永不命中（实测验证）。改经 `Effect.exit` + `Cause.findErrorOption` 探测运行时 tag（TimeoutException/TimeoutError 双认），保留"timed out after Ns"文案；超时路径测试断言通过。
3. **generator 不能带 `: Effect<A, ...>` 返回注记**（beta `Effect.fn` 重载把注记误解为 Generator 类型）：bootstrap `detect/download/ensure`、conda `resolveBinary`、provision `run` 全部移除，改用带显式返回类型的辅助函数（`installed/failed`）收敛字面量类型。
4. **`Effect.catchAll` 不存在**：interface 层捕获改 `Effect.catch`（与 E1 认知一致）。
5. **test layer 缺 `CrossSpawnSpawner.node`/`Faculty.node`**：直连 `Run.runChecked`/`Faculty.all()` 的测试文件在 testEffect layer 显式补入。
6. **CLI 帮助 golden 更新**：新命令合法改变 `polymath faculty --help` 输出 + 新增 3 条子命令快照（`faculty install/remove/env status`）；同时 `event-manifest`（polymath/schema）与 `legacy-event` 的清单计数/类型表随三事件更新——均为 surface 新增的登记，非弱化断言。
7. **conda adapter 依赖 host conda 不炸**：conda/micromamba 缺失时 `Bootstrap.ensure(confirm)` 负责接管（confirm 为 false → 明确 fail 消息）；renv 用占位适配器防 `adapterFor` 抛错。

### 非阻断/记录在案

1. `Effect.cached` 首次并发 miss 窗口（极小）：CLI 串行、E3 后台逐 env 串行，不构成实际并发；work-log 已记录。
2. `input.manager as "conda"|"micromamba"` 类型断言（conda.ts）触发 `no-unsafe-type-assertion` warning，实为适配器变体限定语义；与仓库既有同类警告一致，未压制。
3. bootstrap 真实网络下载未入测试（避免外网/镜像依赖）；`POLYMATH_MICROMAMBA_URL` 覆盖 + `ensure(confirm=false)` 降级路径已测。
4. lint 新增 14 warnings（no-unused-vars / no-unsafe-type-assertion / restrict-template-expressions / consistent-return / no-unnecessary-type-arguments），均为风格类别、非 error；与 E1 的 +9 同类。

### 风格一致性检查

| 检查项 | 结果 |
|--------|------|
| `export * as <Namespace> from "<self>"` 模块自导出（AGENTS 约定） | ✓（run/bootstrap/layout/provision/adapters 各文件） |
| Effect `const` 优先、无解构、无 import 别名、Generator 绑定命名 | ✓ |
| 子进程一律 ChildProcessSpawner + ChildProcess.make；超时 Effect.timeout（§16.3） | ✓ |
| 避免 `try/catch`（仅 config/faculty 既有同款存在；新代码无新增 try） | ✓ |
| 回避 `any`（仅沿袭既有 `delete (configVal as any).name`，未新增） | ✓ |
| FSUtil.Service / CrossSpawnSpawner / EventV2Bridge 依赖在调用点 provide | ✓ |
| 测试用 bun:test + testEffect + it.instance/live，不 mock 全局对象（全真实子进程/fs） | ✓ |
| 未安装新依赖；未改 prompt.ts/shell.ts/tool.ts；未改生成代码 | ✓ |
| 边界：不接 session/prompt、不做 renv（E4 占位仅保 ID）、不做 HTTP/SDK/TUI | ✓ |

## 回归与证据

- 包内新增测试：`test/faculty/env/` **61 pass / 0 fail / 167 expect()**（E1 40 + 新增 21）。
- 相关回归：`test/faculty/ test/config/` **332 pass / 3 skip / 0 fail**；`packages/schema` 全量 **15 pass / 0 fail**。
- 全量：**3444 pass / 22 skip / 1 todo / 5 fail**（基线 3423/22/1/5；+21 新增；5 项失败 ⊆ 基线 7 项名单：cf-ai-gateway 3 项、`tool.write > file permissions`、`polymath acp lifecycle > stdin EOF exits cleanly`；无新增失败）。
- `bun typecheck`（polymath、schema、core）：exit 0。
- `bun run lint`（根）：**4950 warnings / 1 error**，唯一 error 为生成代码 `packages/client/src/generated/client-error.ts` 既有问题。
- CLI 人工冒烟（ts 入口）：install → import six → status → env remove → faculty remove(保留 env) → env prune，行为符合 §13.1。

## 结论

符合规格 E2 内容 1-6 项、验收 1-7 项与基线回归要求；E1 遗留 A/B/C 均已解决并各有测试/实现佐证；无阻断问题，可提交。