| | `subagentAttemptLimit-20261126` | 补折子代理尝试上限放宽到 3 |
| | `backfillProviderFix-20261126` | 补折路由显式指定 spawn 后端 |
| **dsh-client-auto-continue** | `refusalTemplateRetry-20261122` | 模板兜底句自动重试 |
| | `dsmlLeakContinue-20261204` | 正文尾部残留 DSML / `</invoke>` 控制标记时按未完成续写 |
| **dsh-connect-trae** 4.19.10-r2 | `webLoginLink-20261205` | 基于上游 4.19.10 重做「网页登录」：点击只生成登录链接，弹窗内可**复制链接**或**打开 DSH 浏览器**，不再强依赖已运行的浏览器；由 DSH 浏览器打开的页面自动完成 GetRefreshToken→ExchangeToken 并导入账号池 |
| | `perAccountCheckinUi-20261205` | 配合上游 `pool.perAccountCheckinDevice`：开关打开后不再把一个账号的「本设备今日已用」扩散到整个账号池，其余账号恢复可签到 |
| | （上游自带，无需补丁） | solo clientId 分叉修复上游 3.1.0 已含；签到设备号用上游 `pool.perAccountCheckinDevice`（账号池设置里打开，16 位纯数字设备号，issue #106 实测有效），本地 deviceProfileCard 补丁不再携带 |
| **dsh-wechat** | — | 原版（无本地补丁） |
| **dsh-tool-compact-context** | — | 新增插件：`compact_context` 工具 |

\* 标 * 的在 upstream chunk 文件中

## 校验

```bash