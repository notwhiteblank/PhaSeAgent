# opencode → polymath 重命名白名单

> 重命名完成判据：`git grep -i opencode` 清零，以下为逐条登记的白名单例外（均为**外部引用**或**历史文档**，不改动）。

## 外部引用（保留 "opencode"）

| 类别 | 示例 | 原因 |
|---|---|---|
| 第三方 npm 包 | `opencode-gitlab-auth`、`opencode-poe-auth`、`@gitlab/opencode-gitlab-auth` | 发布在 npm 的第三方插件，改名即断依赖 |
| 上游仓库 | `sst/opencode`（`.github/workflows/docs-update.yml`、`github-remote.test.ts` 等） | SST 上游仓库，非本 fork |
| 外部服务 | `social-cards.sst.dev/opencode-share` | SST 社交卡片服务 |
| 上游域名 | `opencode.ai`、`models.opencode.ai`、`console.opencode.ai`、`app.opencode.ai` | opencode.ai 云服务（模型目录/控制台/Web 应用），外部基础设施 |
| 上游 AI provider | `ProviderV2.ID.opencode`、`"opencode"`、`"opencode-go"`、`"opencode zen"`、`OpencodePlugin`、`opencode-cli` | opencode.ai 托管模型 provider，其 ID 为稳定标识 |
| vendor 快照 | `@opencode-ai/client`（`packages/app/vendor/opencode-ai-client-*.tgz`，导出 `OpenCode`/`OpenCodeClient`/`OpenCodeEvent`） | 旧客户端 SDK 快照，内部未改名 |
| 假阳性 | `openCode()` 函数（`packages/session-ui/src/components/markdown-stream.ts`） | 意为「展开代码块」，与产品名无关 |

## 历史/二进制（不改动）

| 类别 | 说明 |
|---|---|
| 设计文档 | `docs/polymath/specs/2026-09-08-faculty-environment-redesign.md`、`docs/polymath/plans/2026-09-08-faculty-environment-redesign-plan.md` 中记录「opencode → polymath」映射的表格与步骤 |
| 品牌二进制 | `opencode-brand-assets.zip`、`opencode-logo-*.png/svg`、`opencode-*.mp4` 等（已 `git mv` 为 polymath 文件名，内部内容为二进制不改） |

## 决策说明（需用户复核）

- **opencode.ai 域名与 "opencode" AI provider 保留为 "opencode"**（外部 SST 基础设施）。若后续为 polymath 自建云服务并迁移域名，可将 `opencode.ai` → `polymath.ai`、provider ID `opencode` → `polymath` 全局替换（涉及 schema 枚举、provider 文件、`models.opencode.ai`、CORS 白名单、i18n 等）。
- **客户端身份标识已改为 polymath**：`@polymath-ai/*` scope、`polymath` 二进制、`.polymath/` 目录、`POLYMATH_*` 环境变量、第三方请求头（`X-Title: polymath` 等）、`USER_AGENT: polymath/...`。
