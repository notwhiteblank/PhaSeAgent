# M6 Code Review

## Review Scope

`git diff HEAD` — 对照仓库风格与既有 `skills.urls` 机制一致性。

## Files Reviewed

| File | Type |
|------|------|
| `packages/core/src/v1/config/config.ts` | 修改 |
| `packages/polymath/src/faculty/discovery.ts` | 新增 |
| `packages/polymath/src/faculty/index.ts` | 修改 |
| `packages/polymath/src/cli/cmd/faculty.ts` | 修改 |
| `packages/polymath/test/faculty/discovery.test.ts` | 新增 |
| `packages/polymath/test/faculty/export.test.ts` | 新增 |
| `packages/tui/src/component/dialog-faculty.tsx` | 修改 |

## Findings

### 阻断项

**无。** 所有阻断项已在实施中修复。

### 已修复的非阻断问题

1. **`Effect.catch` 回调中日志未执行** (`faculty/index.ts:156`)：原本 `Effect.logWarning` 在 `Effect.catch` 回调中作为 `yield*` 表达式但外层缺少 `yield*`，导致 fire-and-forget。已修复为正确链式调用。

### 风格一致性检查

| 检查项 | 结果 |
|--------|------|
| `discovery.ts` 与 `skill/discovery.ts` 模式一致（pull/fetch/cache/version） | ✓ |
| 测试模式与 `test/skill/discovery.test.ts` 一致（Bun.serve fixture, testEffect） | ✓ |
| 配置 schema 使用 `Schema.optional(Schema.Array(Schema.String))` 与 skills.urls 一致 | ✓ |
| 移除 `import { uniq } from "remeda"` 未使用的导入 | ✓ |
| CLI 命令使用 `effectCmd` 与既有模式一致 | ✓ |
| TUI 组件使用 `createMemo` 与 `DialogSelectOption` 类型一致 | ✓ |

### 建议（非阻塞）

1. `faculty_urls` 字段名与 `skills.urls` 嵌套风格不对称。理由见 work-log M6.md 方案选择理由。
2. `FacultyExportCommand` 的 `--out` 选项未在测试中覆盖 CLI 集成（但导出结构已在测试中验证）。
3. `FacultyImportExportCommand` 重构了原有的 `FacultyImportCommand`，将 `faculty-export` 分类逻辑内联。原有 `FacultyImportCommand` 被移除——如果 downstream 有直接引用，需要更新。

## 结论

代码风格一致，无阻断问题。可提交。