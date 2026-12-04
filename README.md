| | `subagentAttemptLimit-20261126` | 补折子代理尝试上限放宽到 3 |
| | `backfillProviderFix-20261126` | 补折路由显式指定 spawn 后端 |
| **dsh-client-auto-continue** | `refusalTemplateRetry-20261122` | 模板兜底句自动重试 |
| | `dsmlLeakContinue-20261204` | 正文尾部残留 DSML / `</invoke>` 控制标记时按未完成续写 |
| **dsh-connect-trae** | `soloClientIdFallback-20261204` | 国内 SOLO 账号刷新令牌时自动切换 OAuth clientId（原写死桌面版，被拒 10101） |
| **dsh-connect-trae** | `webLoginCard-20261204` | 账号面板新增「网页登录」：在 DSH 浏览器打开 Trae 登录页，页面内完成 GetRefreshToken→ExchangeToken，登录后自动导入账号池 |
| **dsh-connect-trae** | `deviceProfileCard-20261204` + `devicePoolFix-20261205` | 每账号独立虚拟设备 ID（Trae 签到按设备判定，避免多账号同机互相顶掉）；账号行「设备」入口支持随机生成 / 跟随本机 / 全部账号随机 |
| | `webLoginBootstrap-20261205` | 设备弹窗改为居中模态框；网页登录按钮与其他操作对齐；未运行浏览器时通过 DSH 浏览器接口启动登录页 |
| **dsh-wechat** | — | 原版（无本地补丁） |
| **dsh-tool-compact-context** | — | 新增插件：`compact_context` 工具 |

\* 标 * 的在 upstream chunk 文件中

## 校验

```bash