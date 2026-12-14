# dsh-patched-releases

DSH Desktop 插件的本地补丁分发。每个包按 `npm pack` 打成 tarball 放在 `dist/`，profile 的 `package.json` 用 raw URL 直接引用，不走市场更新（市场操作会清空 `~/.dsh/patches/`，是历次故障根因）。

## 补丁一览

| 包 | 补丁标记 | 说明 |
|---|---|---|
| **dsh-codearts** 1.4.8-r2 | `creditExhaust-20261121` / `queueRotate-20261121` / `softRateRotate-20261121` / `providerSelfHeal-20261121` / `catalogCache-20261122` / `catalogWarmup-20261121` / `shimSecretPersist-20261121` / `keepalive-20261121` / `oversizeGuard-20261121` / `contextOverflowProbe-20261123` / `contextOverflowCode-20261123` / `localOverflowProbe-20261123` / `explicitWindowWins-20261123` / `imagePruneOrder-20261121` / `upstreamCauseDiag-20261205` | 积分耗尽立即禁用账号；队列 / 拒答 / 软限流自动换号；provider 自愈与目录缓存；上下文溢出探针；**新增：`fetch failed` 类错误补出 `err.cause` 链（code / syscall / hostname），可区分 RST / 超时 / DNS / 证书** |
| **dsh-gokifu-compact** 1.19.1 | `tokenMeterHeader-20261123` / `realUsagePressure-20261127` / `stalePressureFix-20261126` / `softPressureNudge-20261126` / `nudgeCompact-20261126` / `emptySummaryGuard-20261126` / `deferredCompact-20261127` / `subagentProviderProbe-20261126` / `subagentAttemptLimit-20261126` / `backfillProviderFix-20261126` | 上下文压力按真实 usage 计算；空摘要守卫；子代理路由与尝试上限；阈值处注入提醒模型自行调用 `compact_context` 静默压缩 |
| **dsh-unlag** 1.17.10 | `unlagRefresh-20261120` | 刷新按钮重建页面 |
| **dsh-client-auto-continue** 0.20.2-r3 | `refusalTemplateRetry-20261122` / `dsmlLeakContinue-20261204` / `toolCallLeak-20261214` | 模板兜底句自动重试；正文尾部残留 DSML / 控制标记时按未完成续写；**新增：正文里出现 `await tools.xxx(...)` 形式的 run_code 伪工具调用（包在 ``` 围栏里也认）且该消息之后本回合没有对应的真实调用时，按未完成续写**。r2 的两处补丁原先只打在 `lib/`，r3 已全部反推回 `src/`，由源码构建 |
| **dsh-connect-trae** 4.19.10-r6 | `officialAuth-20261205` / `checkinBusyRetry-20261205` / `perAccountCheckinUi-20261205` / `pollBackoff-20261206` | 网页登录走 Trae 官方 OAuth2 + PKCE；签到遇 9074 忙时自动换设备号重试；开关打开后不再扩散「本设备今日已用」；**自动签到改为自适应调度（有待签最快 60s，当日签完/设备封禁降到 1h 兜底并直接把下次尝试排到次日 0 点），不再每 30s 重复请求已签完账号** |
| **dsh-mobile-use** 1.4.40-r2 | `mobileUseBackoff-20261206` | 设备掉线后不再固定 120 ms 无限重连：spawn 前先 `adb devices` 预检，设备不在就只挂低频探针；连续失败按 120/120/1s/2s/4s/8s/16s/30s 退避；收到首帧或录满正常退出即清零。修掉掉线设备每秒 5～8 次 fork adb+ffmpeg、整机 CPU 打到 50% 的问题 |
| **dsh-our-free-model** 2.8.2-r1 | `pollBackoff-20261206` | magpie 模型目录轮询由 15s 放宽到 60s：engine ready 时每 15s 会真发一次 GET /v1/models（240 次/小时），对本地 loopback gateway 是净浪费；目录更新延迟 1 分钟无感知 |
| **dsh-wechat** 0.16.3 | — | 原版（无本地补丁） |
| **dsh-tool-compact-context** 0.1.1 | — | 新增插件：`compact_context` 工具 |
| **@dmh2002/dsh-connect-qoder** 1.27.1-r1 | `queuedRetry3-20261207` | 真排队（含 `queueCount>0`）最多等 3 轮；`serviceAvailable:false` 且队列空时保留上游快速失败，不空等 |

\* 标 * 的在 upstream chunk 文件中

## 校验

```bash
sha256sum -c SHA256SUMS.txt
```

> trae 全部补丁的逐版本改动、验证方式与提交对应关系见 [docs/dsh-connect-trae-changelog.md](docs/dsh-connect-trae-changelog.md)。
