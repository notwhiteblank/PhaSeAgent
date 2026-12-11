# E1 Code Review

> 按 §16.0 协议第 5 步执行。E1 会话未配置 subagent 派发通道（无 task 工具），故审查由实施 session 在本包全量 diff 上按同一标准执行：对照规格 §4/§5/§6/§14、仓库与 `packages/polymath` 风格、基线回归证据；阻断级发现须在提交前修复。

## Review Scope

`git diff` + 未跟踪新增文件（`docs/superpowers/` 除外，非本包）— E1 全部 diff。

## Files Reviewed

| File | Type |
|------|------|
| `packages/polymath/src/faculty/env/schema.ts` | 新增 |
| `packages/polymath/src/faculty/env/hash.ts` | 新增 |
| `packages/polymath/src/faculty/env/registry.ts` | 新增 |
| `packages/polymath/src/faculty/env/index.ts` | 新增 |
| `packages/polymath/src/faculty/index.ts` | 修改 |
| `packages/core/src/v1/config/faculty.ts` | 修改 |
| `packages/polymath/test/faculty/env/{schema,registry,hash,status}.test.ts` | 新增 |

## Findings

### 阻断项

**无。** 实施中发现的以下问题已在提交前修复或确认非阻断。

### 已修复的问题

1. **Effect API 版本差异导致类型整体崩溃（阻断）**：effect 4.0.0-beta.83 的 `Schema.Literals`/`Schema.Union` 仅接受数组形参（`Schema.Literals([...])`），初版误用变参形式，连带 `Config.Info`/`Faculty.Info` 的全量 `Decoder<unknown, never>` 类型检查失败。已全部改为数组形参（`schema.ts`、`registry.ts`、`core/config/faculty.ts`）。
2. **`Effect.catchAll` 不存在（阻断）**：版本导出租为 `Effect.catch`/`catchCause` 等管道操作符。`registry.ts:read` 已改 `Effect.catch`。
3. **`FacultyEnv.Interface` R/Error 通道泄漏（阻断）**：`status()` 因 `Hash.hashEnv`/`resolveMode` 从环境拉取 `FSUtil.Service` 使 `Effect<…, Service>` 不满足 Interface 的 `Effect<…, never>`。已在调用点 `Effect.provideService(FSUtil.Service, fsys)` 绑定层内实例。
4. **`hashEnv` 文件哈希拼接顺序不满足 §5.6**：（参与文件名需排序后拼接，renv 集 `["renv.lock","DESCRIPTION"]` 非字典序）。已对 `names` 排序后再读。
5. **测试层 FSUtil 可见性**：`LayerNode.compile(FacultyEnv.node)` 不把内部依赖暴露进测试环境；已按 `discovery.test.ts` 模式改 `LayerNode.compile(LayerNode.group([…, FSUtil.node]))`（schema.test 同理组入 `EventV2Bridge.node`）。
6. **C8/C9 事件消息提取路径**：`NamedError.Unknown.toObject()` 形如 `{name, data:{message}}`，断言原取 `.message` 失效；已改取 `.data?.message`。
7. **测试间注册表污染**：registry.json 进程内共享，`beforeEach` 清文件保证每测独立。
8. **未使用参数/危险 fallback**：InstanceState init 去掉未用 `ctx`；schema.test 的 `String(data.error)` 基底转换告警移除。

### 非阻断/建议

1. `EnvStatus.managerAvailable` 用 `Bun.which` 轻量探针——E1 信息性，正式 detect 归 E2（work-log 遗留 4）。
2. `resolveLayout`/manifest 相对解析基址细节见 work-log 偏差 3（source-aware 待 E2/E3）。
3. `hash.ts` 的 `value as string[]` 等断言触发 `no-unsafe-type-assertion` warning（9 条新 warning 均属此类/`no-unused`），与既有 tests/session/prompt 同款写法一致；非 error，未压制。

### 风格一致性检查

| 检查项 | 结果 |
|--------|------|
| `export * as <Namespace> from "<self>"` 模块自导出（AGENTS 约定） | ✓ |
| Effect `const` 优先、无解构、无 import 别名、Generator 绑定命名 | ✓ |
| 避免 `try/catch`、回避 `any`（仅保留既有 `delete (configVal as any).name`） | ✓ |
| FSUtil.Service + LayerNode + InstanceState 组合符合仓库约定 | ✓ |
| 测试用 `bun:test` + `testEffect` + `it.instance`，不 mock 全局对象（全真实 fs） | ✓ |
| 未安装任何依赖；未改 `prompt.ts/shell.ts/system.ts`；未加 CLI/事件/工具；未改既有测试 | ✓ |

## 回归与证据

- 新增测试：`test/faculty/env/` **40 pass / 0 fail**。
- 相关回归：`test/faculty/ test/config/` **311 pass / 3 skip / 0 fail**。
- 全量：**3423 pass / 22 skip / 1 todo / 5 fail**（基线 3381/22/1/7；5 个失败 ⊆ 基线 7 项既有失败名单，另两项本次通过；无新增失败）。
- `bun typecheck`（polymath 与 core）：exit 0。
- `bun run lint`（根）：**4936 warnings / 1 error**，唯一 error 为生成代码 `packages/client/src/generated/client-error.ts` 既有问题。

## 结论

符合规格 E1 验收 1-4 与基线回归要求，无阻断问题，可提交。