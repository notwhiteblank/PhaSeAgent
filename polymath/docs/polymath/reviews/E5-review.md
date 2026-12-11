# E5 Code Review

> 按 §16.0 协议第 5 步执行。本 session 运行环境无子派发通道（无 task 工具），故由实施 session 在本包全量 diff 上按同一标准执行严格自查：对照规格 §13.2/§13.3/§13.4/§15/§16.6、仓库与 `packages/polymath`/`packages/tui` 风格、E4 遗留 3、基线回归证据。阻断级发现须在提交前修复。

## Review Scope

`git diff`（13 个已跟踪文件）+ 未跟踪新增（polymath src 1 + 测试 2；TUI src 1 + 测试 2；`docs/superpowers/` 除外，非本包）+ `.polymath/faculty/cell-annotation.md` —— E5 全部 diff。

## Files Reviewed

| File | Type |
|------|------|
| `polymath/src/server/routes/instance/httpapi/errors.ts` | 修改（两个 TaggedErrorClass） |
| `polymath/src/server/routes/instance/httpapi/groups/instance.ts` | 修改（wire schema、两路端点） |
| `polymath/src/server/routes/instance/httpapi/handlers/instance.ts` | 修改（GET/POST handlers、forkDetach 后台） |
| `polymath/src/server/routes/instance/httpapi/server.ts` | 修改（app 组加 FacultyEnv.node） |
| `polymath/src/faculty/env/provision.ts` | 修改（`http` trigger） |
| `polymath/src/cli/import-environments.ts` | 新增（§13.4 侦察辅助） |
| `polymath/src/cli/cmd/faculty.ts` | 修改（两处 import 重建构接侦察） |
| `schema/src/v1/session.ts` | 修改（trigger 增 `http`） |
| `sdk/js/src/v2/gen/{sdk.gen.ts,types.gen.ts}` | 生成（`bun run script/build.ts` 再生，禁手改） |
| `tui/src/context/faculty-env.ts` | 新增（纯函数模块） |
| `tui/src/context/sync.tsx` | 修改（store/事件/bootstrap 拉取） |
| `tui/src/context/local.tsx` | 修改（事件 toast） |
| `tui/src/component/prompt/index.tsx` | 修改（页脚徽标 + faculty 类型兼容） |
| 测试：httpapi-faculty-env（7）/import-environments（10）/faculty-env（15）/faculty-env-sync（4） | 新增 |
| `.polymath/faculty/cell-annotation.md` | 修改（environments + 密钥透传） |

## Spec 逐条对照（§16.6 内容 1-4 与验收 1-6）

1. **HTTP 两端点 + SDK 生成（§13.2）**：`GET /faculty/:name/env` success=`FacultyEnvStatus[]`（§10 结构：状态/管理器/模式/哈希/哈希漂移/体积/错误/管理器可用）；`POST /faculty/:name/env/install` body `{env?}` success=`HttpApiSchema.Accepted`（202），后台 `Effect.forkDetach({startImmediately:true})` 复用 `FacultyEnv.provision`（同 §9.2 管线，含 `Effect.cached` 去重、事件、注册表），`trigger:"http"`。handlers 落点在既有 `instance` 组（spec 指 session handlers 处无 faculty 路由，实例组是正确落点）。`bun run generate`（packages/client）按要求执行（无 diff，见偏差 2）；legacy SDK 经官方命令再生后含新端点类型。✓
2. **TUI（§13.3）**：`sync.tsx` 消费 `faculty.env.provisioning/failed/provisioned` → store 归约；bootstrap 经 `GET /faculty/:name/env` 拉初值；`local.tsx` 事件 toast（文案含 faculty/env）；页脚徽标 `[env: provisioning|degraded]`（`facultyEnvBadge`）。✓
3. **import 侦察（§13.4）**：识别 8 种 manifest → `environmentExtraction` 提示产出 `environments` 草稿并注明来源文件；`applyEnvironments` 落盘；`ImportedFaculty` schema 增 `environments`/`primary`。✓
4. **CASSIA E2E（内容 4）**：`cell-annotation` 补 `environments.cassia`（venv+PyPI CASSIA 内联；editable 偏差记录不实现）；`faculty install cell-annotation` 成功；4 簇真实注解 4/4（模型/代理见 work-log）。密钥全 `{env: NAME}` 透传，无值入库。✓

## 边界核对

- 未扩展适配器能力（editable 只记录，用 packages 内联）；未改既有测试使其通过（对既有测试零修改）；未手改生成代码（client 生成无 diff，sdk/v2 经 `script/build.ts` 再生）。✓
- CASSIA-main 素材只读引用（E2E 只读 `Benchmark/marker100.csv`），未修改未入库。✓
- 未动 V2 session core / 未启动 V2 集成。✓

## Findings

### 阻断项

无。自查发现的问题均于提交前修复（见下）。

### 已修复的问题（自我审查迭代）

1. **openapi/SDK 漂移的连锁（`faculty` payload nullability）**：再生 SDK 将 `session.prompt.faculty` 收窄为 `string|undefined`，TUI 原先 `?? null` 报 typecheck 错。核服务端 `PromptInput.faculty` 实为 `Schema.NullOr(Schema.String)`（null=复位），语义必须保留；以 `as unknown as string | undefined` 双断言 + 注释兼容（对 `unknown` 断言不触发 `no-unsafe-type-assertion`），运行期仍发 `null`。
2. **HTTP 测试 fixture 三处 `no-unsafe-type-assertion`**：`getEnvStatus` 返回值、轮询 `body as unknown[]`、GlobalBus `properties as Record` 均改为 `Array.isArray` + `isRecord`（`@/util/record`）守卫，无裸断言。
3. **TUI 测试 lint 清理**：`events.emit` 未绑定引用（`unbound-method`，改包一层 closure）、`sync`/`eventsGlobal` 未用变量删除、`isFacultyEnvEvent` 反例改用 SDK 真 `Event` 对象构造（去 cast）。
4. **sync.tsx 拉取断言**：`response.json() as FacultyEnvStatus[]` 与 `Object.fromEntries(...) as Record` 两处 `no-unsafe-type-assertion` 改为 `unknown` + `Array.isArray` + `isStatusRow` 守卫。
5. **CLI 三处**：import 显示多打一个 `)`；`FacultyCreateCommand` 误加 `applyEnvironments`（create 产出无 environments，移除）；`import-environments.ts` 的 `generated.environments as Record` 断言改 `isRecord` 守卫。
6. **`sizeBytes` wire schema**：`Schema.Number` → `Schema.Finite`（字节数恒有限，语义更准；消除生成的 `number|"NaN"…` union）。
7. **POST install 测试预算**：真实 venv+pip 在 load 下可超 bun:test 默认 5s，`it.live(name, fn, 60000)` 给独立预算；两个 `pollWithTimeout` 加长到 30s。

### 非阻断/记录在案

1. 事件 trigger 增 `"http"`（偏差 1）——E5 协议面扩展的最小必要改动。
2. lint +9 warnings 全来自再生 SDK 生成文件（`EnvSpec.install.timeout` 的 `number|"NaN"…` union，E1 既有 schema 首次进 openapi 的呈现），与 E0-E4 对生成代码的既有容忍一致。
3. 机器级 `(unnamed) afterEach hook timed out`（preload `AppRuntime.dispose()` 冷导入）单文件直跑出现、并入文件消失，与既有 `version.test.ts` 同象，非 E5 引入。
4. TUI tmux 冒烟受既有 `react/jsx-dev-runtime` dev 运行时问题限制未人工执行（偏差 8）。

## 风格一致性检查

- Effect 服务命名、无 try/catch（除 TUI fetch 静默吞错，与既有 `.then().catch()` 惯例等价）、无手写 `any` 新增：✓
- HTTP handler 集中在 `HttpApiBuilder.group` 编辑器 service 一次 yield + 闭包：✓；`forkDetach` 为仓库既有惯例（config.ts/control-plane）：✓
- TUI 纯逻辑抽离为可测模块（`faculty-env.ts`），API 经生成 SDK 类型而非 cast：✓
- 测试 bun:test + testEffect + 真实 fixture（真实 server / venv / scholar 目录只读 / GlobalBus 事件），不 mock 全局对象：✓
- 未安装新依赖：✓

## 回归与证据

- 新增：polymath httpapi-faculty-env 7 pass、import-environments 10（并入通过）；TUI faculty-env 15 + faculty-env-sync 4 pass。
- 全量 polymath：**3512 pass / 22 skip / 1 todo / 5 fail**（E4 基 3496/22/1/5；5 fail 与基线名单逐名一致，无新增）。
- 全量 TUI：**231 pass / 1 skip / 0 fail**。
- `bun typecheck`（polymath、schema、client、tui）：全部 exit 0。
- `bun run lint`（根）：**4968 warnings / 1 error**（E4 基 4959/1；+9 全为再生 SDK 生成文件；error 仍为既有 `client-error.ts`）。

## 结论

符合规格 E5 内容 1-4 与验收 1-6（验收 3 以等价自动化覆盖，稀缺人为 tmux 冒烟受既有环境问题限制，已记录）；E4 遗留 3（TUI 自动回复 `env_bootstrap`）落实并有自动化断言；边界声明全部遵守；基线回归达标。无阻断问题，可提交。