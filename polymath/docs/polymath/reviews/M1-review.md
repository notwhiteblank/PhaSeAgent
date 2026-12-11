# M1 代码审查：Faculty 核心

## 抽查验证结果

| 项目 | 实现者自述 | 实际 | 一致？ |
|------|-----------|------|--------|
| git status 文件清单 | 46 文件 | 46 文件 | ✓ |
| `bun test test/faculty/` | 50 pass | 49 pass / 1 fail（timeout 敏感，30s 下 50 pass）| ✓（环境） |
| `bun typecheck` packages/polymath | 通过 | 通过 | ✓ |
| `bun typecheck` packages/core | 通过 | 通过 | ✓ |
| `bun typecheck` packages/schema | 通过 | 通过 | ✓ |
| TUI 零改动 | 0 文件 | 0 文件 | ✓ |
| 无仪式/compaction 逻辑混入 | 否 | 否（仅 schema 描述 + 既有依赖注入）| ✓ |

## 审查发现清单

### 阻断级（0 项）

无。

### 非阻断（6 项，均不修，仅记录）

| # | 位置 | 级别 | 说明 | 处置 |
|---|------|------|------|------|
| 1 | `test/faculty/prompt.test.ts:269` | 非阻断 | 集成测试 `stamps user and assistant messages` 在 5s 默认超时下 flaky（LLM 服务器启动延迟）。30s 下稳定通过。 | 记录 |
| 2 | `test/event-manifest.test.ts`（polymath 包） | 非阻断 | 同一 timeout 敏感性，30s 下稳定通过。 | 记录 |
| 3 | `packages/polymath/src/faculty/index.ts` | 非阻断 | `Faculty.Info.options` 为 `Schema.Record`（非 optional），但匹配 `Agent.Info` 既有模式，`fromConfig` 始终填充。 | 风格一致，不修 |
| 4 | `packages/polymath/src/server/routes/instance/httpapi/handlers/session.ts` | 非阻断 | `session.update` 不接受 `name` 字段——属 M4 范围（§9.2），deviation #7 已记录。 | 正确边界 |
| 5 | `packages/sdk/js/src/v2/gen/` | 非阻断 | SDK 再生经 `packages/sdk/js/script/build.ts` 而非 `packages/client && bun run generate`。根 AGENTS.md 的 legacy SDK 再生路径，deviation #9 已记录。 | 正确路径 |
| 6 | `packages/core/src/database/migration/20260820071632_add_session_faculty.ts` | 非阻断 | 迁移无 `down` 方法——追溯全部 39 个既有迁移均无 `down`，代码库惯例。 | 风格一致，不修 |

## 结论

**通过。** 实现忠实覆盖 spec §13.2 全部六条验收标准，语义正确，无越界（M3/M4 内容均已正确延迟）。代码风格与仓库 AGENTS.md 一致（Effect 生成器绑定命名、模块自导出、Drizzle snake_case、禁解构/别名）。测试覆盖充分（schema/merge/rules/集成四种 50 用例）。三个已知 timeout 敏感点为环境因素，不影响语义正确性。