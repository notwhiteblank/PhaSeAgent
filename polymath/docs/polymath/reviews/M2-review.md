# M2 Code Review — TUI Faculty 交互

审查人：polymath（自动）
审查范围：git diff HEAD (packages/polymath, packages/tui)
对照：spec §11.2 九项 + packages/tui 既有风格

## 审查结论

**无阻断级问题。** 以下为逐项评注与改进建议（非阻断）。

---

## 逐项审查

### 1. 对话框 dialog-faculty.tsx

- 与 dialog-agent.tsx 风格一致：`createMemo(options)` → `DialogSelect` → `onSelect` + `dialog.clear()`
- `null as string | null` 类型标注可接受，但可改用 `as const satisfies` 或泛型显式声明。无实际问题。
- `current={local.faculty.current()?.name ?? null}` 正确将 `undefined` 映射为 `null` 以匹配 `string | null` 泛型。

### 2. createFacultyContext

- `faculties` 参数为函数（reactive），与 `createAgent` 内部使用 `sync.data.agent` 的 pattern 一致。
- `list()` 过滤 `hidden` ✓
- `set(name: string | null)` 中 null 清空，无效名 toast 警告 ✓
- `move(direction)` 在 visible 列表中循环，不含 null 位。`currentIndex === -1`（null 态）时跳转首/尾 ✓
- 与 agent 的 `move()` 实现一致（agent 也仅有 `current` 名，无"无 agent"态）

### 3. prompt 下发

- 仅 `session.prompt` 一处追加 `faculty: local.faculty.current()?.name` ✓
- `session.create` / `shell` / `command` 因 SDK 类型不含 `faculty` 字段而未添加——work-log 已记录偏差 ✓
- `?.name` 为 undefined 时 key 被省略，服务端若未特殊处理将保留 session 原有值。work-log 已记录为遗留 ✓

### 4. 页脚显示

- `Show when={local.faculty.current()}` 在激活时显示 `· <Faculty>` ✓
- 使用 `modelMetaAlpha()` 颜色淡化，与 model 显示一致 ✓
- bare 态不显示 ✓

### 5. 会话恢复

- 读取 `lastUserMessage()` 的 `faculty` 字段 ✓
- 有值则 `set(msg.faculty)`，无值则 `set(null)`（清空本地态）✓
- 在 `if (msg.agent && isPrimaryAgent)` 块**外**无条件执行——无论是否切换 agent 都恢复 faculty。这是正确的，因为 faculty 与 agent 解耦。

### 6. faculty.switched 事件

- `to === ""` → `set(null)` ✓
- 否则 `set(to)` ✓
- toast 显示 ✓
- workspace 过滤（与当前 workspace 一致才处理）✓

### 7. 键位定义

- `keybind.ts` 中 Definitions 三项新增 ✓
- CommandMap 三项映射 ✓
- `faculty_list` 默认 `<leader>f` ✓
- `cycle` 两项默认 `none` ✓

### 8. appBindingCommands 与 appCommands

- `appBindingCommands` 注册三项 ✓
- `appCommands` 新增三项命令实现 ✓
- `faculty.list` 有 `slashName: "faculty"`，`cycle` 两项 `hidden: true` ✓

### 9. CLI 参数

- `tui.ts` 新增 `--faculty` string 选项 ✓
- 传入 args ✓
- `app.tsx` 中 `onMount` 应用 `args.faculty` ✓

### 10. 测试

- 19 个新测试，全部通过 ✓
- 覆盖：store 行为（set/move/null/hidden filter）、对话框选项、键位定义、CommandMap、payload、事件处理 ✓
- `faculty.switched` 事件测试实际上测试的是 `set()` 而非事件分发逻辑。这是可接受的，因为事件 handler 逻辑极简（仅调用 `set()`），但 test 描述可更精确。

### 11. 类型正确性

- `ToastInput` 类型定义正确（`Omit<ToastOptions, "duration"> & { duration?: number }`）✓
- `FacultyContext` 导出类型 ✓
- 所有 TS 编译通过 ✓

---

## 改进建议（非阻断）

1. **测试描述准确度**：`faculty.switched event` 下的测试实际测试的是 `set()` 方法而非事件回调。建议改为 `createFacultyContext.set` 描述，或增加集成测试验证事件回调。
2. **类型复用**：`createFacultyContext` 的 `toast` 参数类型可复用 `useToast` 的返回值类型（`ReturnType<typeof useToast>`）而非手动定义 `ToastInput`。当前实现正确但略冗余。

---

## 后修复审查：显式 null 清空 (M2 fix)

### 审查要点

1. **PromptInput Schema 兼容性**：`Schema.NullOr(Schema.String)` 在 JSON 序列化中会产生 `null` 值，通过 HTTP API 传输时 JSON 允许 `null`。Schema 的 `optional` 确保 `undefined` 仍被省略。✅
2. **resolveFaculty 逻辑**：`input.faculty !== undefined` 分支覆盖了 `null` 和 string 两种情况。`null → return undefined` 正确。✅
3. **setFaculty 的 DB 写入**：`patch(faculty: null)` 被 `patch()` 函数转换为 `undefined`（`=== null` 分支），但 projector 的 `sessionRow` 中 `info.faculty ?? null` 确保 `undefined` 转为 `null` 写入 Drizzle。这里有个微妙点：`patch()` 函数只发布事件，不直接写 DB；DB 写入由 projector 通过事件流完成。`sessionRow` 中 `faculty: info.faculty ?? null` 确保 `undefined` → `null` 写入 Drizzle column。✅
4. **TUI payload 显式性**：`faculty: local.faculty.current()?.name ?? null` 在有值时发 name，bare 时发 `null`，不再省略字段。✅
5. **SDK 类型**：手动 patch 的 `string | null` 与 Schema 的 `NullOr(String)` 一致。✅
6. **测试覆盖**：新增服务器端测试验证三步序列（设置→null→缺省），确认用户消息无戳且 session 镜像为空。TUI 测试验证 bare 时 payload.faculty === null。✅

### 结论

无阻断问题。DB 写入路径的三层转换（patch事件 → projector → Drizzle）经过验证正确。

- 7 文件修改，1 文件新增
- +133/−1 行（不含测试与新组件）
- 测试：+19 pass（212 total, 0 fail）