| | `subagentAttemptLimit-20261126` | 补折子代理尝试上限放宽到 3 |
| | `backfillProviderFix-20261126` | 补折路由显式指定 spawn 后端 |
| **dsh-client-auto-continue** | `refusalTemplateRetry-20261122` | 模板兜底句自动重试 |
| | `dsmlLeakContinue-20261204` | 正文尾部残留 DSML / `</invoke>` 控制标记时按未完成续写 |
| **dsh-connect-trae** 4.19.10-r5 | `officialAuth-20261205` + `checkinBusyRetry-20261205` | 基于上游 4.19.10：网页登录改走 **Trae 官方 OAuth2 + PKCE 授权流程**（与 Trae 客户端相同）——点击生成官方授权链接，任意浏览器打开登录后经本机 127.0.0.1 回调自动导入账号，不再需要 DSH 浏览器 / CDP / localStorage 取 token；保留每账号独立签到设备号与账号池签到状态修复；**签到按钮遇 9074 忙时自动换设备号重试 2 次（5 秒间隔），且每次点击递增 round 生成全新设备号（避免同号当天一直 9074）** |
| | `perAccountCheckinUi-20261205` | 配合上游 `pool.perAccountCheckinDevice`：开关打开后不再把一个账号的「本设备今日已用」扩散到整个账号池，其余账号恢复可签到 |
| | （上游自带，无需补丁） | solo clientId 分叉修复上游 3.1.0 已含；签到设备号用上游 `pool.perAccountCheckinDevice`（账号池设置里打开，16 位纯数字设备号，issue #106 实测有效），本地 deviceProfileCard 补丁不再携带 |
| **dsh-wechat** | — | 原版（无本地补丁） |
| **dsh-tool-compact-context** | — | 新增插件：`compact_context` 工具 |

\* 标 * 的在 upstream chunk 文件中

## 校验

```bash

> trae 全部补丁的逐版本改动、验证方式与提交对应关系见 [docs/dsh-connect-trae-changelog.md](docs/dsh-connect-trae-changelog.md)。
