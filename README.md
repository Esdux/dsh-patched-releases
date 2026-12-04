# dsh-patched-releases

DSH 插件的**本地补丁版**预编译包。每个 tgz 都是在官方原版基础上打好了本地修复后直接打包的产物，安装后**不需要再跑任何补丁脚本**。

## 为什么有这个仓库

DSH 插件市场的安装/更新操作会清空 `~/.dsh/patches/`，导致所有用 `file:` 协议挂载的补丁插件失效（已发生两次，2026-11-23 与 2026-11-27）。改为 `https:` 直连本仓库的 tgz 后，市场操作不会影响已声明的依赖来源。

## 安装

```bash
cd ~/.dsh/profiles/desktop
```

把 `package.json` 里对应依赖改成下面的 URL（或新增）：

```json
{
  "dependencies": {
    "dsh-codearts": "https://github.com/Esdux/dsh-patched-releases/releases/download/v1.0.0/dsh-codearts-1.4.8.tgz",
    "dsh-unlag": "https://github.com/Esdux/dsh-patched-releases/releases/download/v1.0.0/dsh-unlag-1.17.10.tgz",
    "dsh-gokifu-compact": "https://github.com/Esdux/dsh-patched-releases/releases/download/v1.0.0/dsh-gokifu-compact-1.19.1.tgz",
    "dsh-client-auto-continue": "https://github.com/Esdux/dsh-patched-releases/releases/download/v1.0.0/dsh-client-auto-continue-0.20.2.tgz",
    "dsh-connect-trae": "https://github.com/Esdux/dsh-patched-releases/releases/download/v1.0.0/dsh-connect-trae-4.18.5.tgz",
    "dsh-wechat": "https://github.com/Esdux/dsh-patched-releases/releases/download/v1.0.0/dsh-wechat-0.16.3.tgz",
    "dsh-tool-compact-context": "https://github.com/Esdux/dsh-patched-releases/releases/download/v1.0.0/dsh-tool-compact-context-0.1.1.tgz"
  }
}
```

然后：

```bash
npm install --legacy-peer-deps --no-audit --no-fund
```

## 包含的补丁

| 包 | 补丁标记 | 作用 |
|---|---|---|
| **dsh-codearts** | `keepalive-20261121` | loopback shim 保活 |
| | `shimSecretPersist-20261121` | shim 密钥持久化 |
| | `queueRotate-20261121` | 排队时自动换号 |
| | `softRateRotate-20261121` | 429 自动换号（2 处） |
| | `creditExhaust-20261121` | 积分耗尽立即禁用该号（3 处） |
| | `imagePruneOrder-20261121` | 图片裁剪顺序修正 |
| | `providerSelfHeal-20261121` | 模型选择器自愈（2 处） |
| | `catalogWarmup-20261121` | 目录预热 |
| | `catalogCache-20261122` | 目录缓存（空目录时保住 CodeArts 条目） |
| | `contextOverflowCode-20261123` | 超限错误码改为 `context_length_exceeded` |
| | `contextOverflowProbe-20261123` | 本地估算超限时先真发上游（3 处） |
| | `explicitWindowWins-20261123` | 显式 contextWindow 覆盖优先于学习值 |
| | `contentFilterRelax-20261122`* | upstream：内容过滤放宽 |
| | `localOverflowProbe-20261123`* | upstream：去掉本地拦截 |
| **dsh-unlag** | `unmanagedPass-20261123` | 热重载放行 `file:` 插件的 unmanaged-plugin pending |
| **dsh-gokifu-compact** | `tokenMeterHeader-20261123` | `measure()` 补上 requestHeader（工具定义计入阈值） |
| | `nudgeCompact-20261126` | 压力提示改为建议模型调用 `compact_context` |
| | `softPressureNudge-20261126` | 到阈值不再外部强制折叠，改为提示 + 强制线兜底 |
| | `stalePressureFix-20261126` | 压力快照超 5 分钟不采信 |
| | `realUsagePressure-20261127` | 压力改用真实 usage 输入侧（修复 450% vs 45%） |
| | `deferredCompact-20261127` | 模型登记压缩请求，回合边界执行（2 处） |
| | `emptySummaryGuard-20261126` | 摘要实质为空时拒绝提交 |
| | `subagentProviderProbe-20261126` | 用 `getProvider` 探测后端（原 `list()` 不存在） |
| | `subagentAttemptLimit-20261126` | 补折子代理尝试上限放宽到 3 |
| | `backfillProviderFix-20261126` | 补折路由显式指定 spawn 后端 |
| **dsh-client-auto-continue** | `refusalTemplateRetry-20261122` | 模板兜底句自动重试 |
| | `dsmlLeakContinue-20261204` | 正文尾部残留 DSML / `</invoke>` 控制标记时按未完成续写 |
| **dsh-connect-trae** | `soloClientIdFallback-20261204` | 国内 SOLO 账号刷新令牌时自动切换 OAuth clientId（原写死桌面版，被拒 10101） |
| **dsh-connect-trae** | `webLoginCard-20261204` | 账号面板新增「网页登录」：在 DSH 浏览器打开 Trae 登录页，页面内完成 GetRefreshToken→ExchangeToken，登录后自动导入账号池 |
| **dsh-connect-trae** | `deviceProfileCard-20261204` | 每账号独立虚拟设备 ID（Trae 签到按设备判定，避免多账号同机互相顶掉）；账号行「设备」入口支持随机生成 / 跟随本机 / 全部账号随机 |
| **dsh-wechat** | — | 原版（无本地补丁） |
| **dsh-tool-compact-context** | — | 新增插件：`compact_context` 工具 |

\* 标 * 的在 upstream chunk 文件中

## 校验

```bash
sha256sum -c SHA256SUMS.txt
```

## 更新流程

1. 修改 `~/.dsh/patches/<pkg>/` 下的文件
2. `cd ~/.dsh/patches/<pkg> && npm pack --ignore-scripts`
3. 把新 tgz 放进 `dist/`，更新 `SHA256SUMS.txt`
4. 打 tag 并发布 Release：`v1.0.x`
5. 更新安装 URL 里的 tag
