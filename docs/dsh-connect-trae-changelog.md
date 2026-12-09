# dsh-connect-trae 补丁改动追溯（2026-12-04 ~ 2026-12-09）

本文件记录本仓库维护的 `dsh-connect-trae` 全部本地补丁：每个版本的基线、改动点、涉及文件、验证方式与对应提交。所有 tarball 位于 `dist/`，SHA256 见 `SHA256SUMS.txt`。

## 版本总览

| 版本 | 上游基线 | 核心改动 | 提交 |
|---|---|---|---|
| 4.18.5-r2 | 4.18.5 | 每账号独立虚拟设备 ID（签到隔离）+ 账号面板网页登录（CDP 取 token） | 72c7210 / addc39c / a334aca / 3e0a736 |
| 4.18.5-r4 | 4.18.5 | 设备参数弹窗修复（portal）+ 网页登录按钮对齐 + 后端浏览器打开 | 31d9b79 / ae66944 |
| 4.19.10 | 4.19.10 | rebase 上游 4.19.10，仅保留 web-login patch | ac35616 |
| 4.19.10-r2 | 4.19.10 | 网页登录改为「链接 + 复制/打开」弹窗；每账号签到 UI 修复 | 269505e |
| 4.19.10-r3 | 4.19.10 | 网页登录改走 Trae 官方 OAuth2 + PKCE（本机 127.0.0.1 回调自动导入） | f23fb8d / 62b5845 |
| 4.19.10-r4 | 4.19.10 | 签到遇 9074 自动换设备号重试 | 4e241c1 |
| 4.19.10-r5 | 4.19.10 | 手动签到每次点击递增 round，生成全新设备号 | 8254115 |
| 4.19.10-r7 | 4.19.10 | 网页登录回调兼容 authCodeInfo | 94f45ee |

## 逐版本详情

### 4.18.5-r2（2026-12-04）
**基线**：dsh-connect-trae 4.18.5

**改动**：
1. `lib/index.js`：新增每账号独立虚拟设备 ID。`checkinDeviceIdOf(base, accountId)` 用 `sha256("trae-checkin\0" + 真实deviceId + "\0" + accountId)` 生成 16 位数字设备号（修复 issue #106：32 位 hex 设备号必被 9074 拒，真实客户端是 16 位数字形状）。
2. `lib/index.js`：账号面板网页登录（旧版走 CDP 页面内 `localStorage.getItem("Cloud-IDE-Token")` → `GetRefreshToken` → `ExchangeToken`）。
3. `lib/client.js`：设备参数 UI 格式整理。

**补丁标记**：`deviceProfiles-20261204`（后端）、客户端 UI 无标记名。

**涉及文件**：`lib/index.js`、`lib/client.js`

**验证**：账号池开启「每账号独立签到设备号」后，各账号 `deviceId` 不同；签到不再返回 9095（同设备已签）。

**提交**：72c7210、addc39c、a334aca、3e0a736

### 4.18.5-r4（2026-12-05）
**改动**：
1. `lib/client.js`：`DeviceProfileDialog` 改用 `react_dom.createPortal` 挂 `document.body`，加 `.dsm-trae-device-overlay` 遮罩（z-index 10000），修复「设备按钮点击无反应」。
2. `lib/client.js`：`WebLogin` 组件加 `flat` 参数与 `dsm-trae-transfer-flat` 类，去掉旧区顶部分隔横条，修复按钮对齐。
3. `lib/index.js`：新增 `traeOpenWebLoginInBrowser(req)`：无 CDP port 时 POST 同源 `/api/bcdp/navigate`（body `{url: TRAE_WEB_LOGIN_URL, space:"default"}`，转发 cookie），成功后轮询 `traeBrowserCdpPort()` 最多 15 秒。

**验证**：设备弹窗可打开；网页登录按钮无横条；点击后浏览器启动。

**提交**：31d9b79、ae66944

### 4.19.10（2026-12-05）
**改动**：rebase 到上游 4.19.10，删除 4.18.5-r4 产物，只保留 web-login patch。

**提交**：ac35616

### 4.19.10-r2（2026-12-05）
**改动**：
1. `lib/client.js`：网页登录改为「链接 + 复制链接 / 打开浏览器」弹窗（参照 Workbuddy `OAuthSignIn` 的 `verificationUri` 交互）：`navigator.clipboard.writeText` 复制、`window.open(login.loginUrl)` 打开。
2. `lib/client.js`：`deviceClaimedToday` 不再把任一账号 `didCheckedIn===true` 扩散成全池「本设备今日已用」；改为尊重 `pool.perAccountCheckinDevice`。

**验证**：弹窗显示链接；复制按钮工作；三个账号签到按钮不互相置灰。

**提交**：269505e

### 4.19.10-r3（2026-12-05）
**背景**：旧实现是「后取 token」——先开页面拿 `Cloud-IDE-Token` 再换 refresh token。与 Trae 客户端真实的官方 OAuth2 + PKCE 流程不一致，且需要 DSH 浏览器 / CDP。

**改动**（`lib/index.js`）：
1. 新增官方授权模块：`TRAE_OFFICIAL_AUTHORIZE_URL`（cn=`https://www.trae.cn/authorization`，ai=`https://www.trae.ai/authorization`）、`TRAE_OFFICIAL_API_HOST`、`TRAE_OFFICIAL_CLIENT_ID={cn:ono9krqynydwx5, ai:ono9krqynydwx5}`、`officialLoginSessions` Map、`traeOfficialPkce()`（randomBytes(48).base64url + sha256）、`ensureOfficialCallbackServer()`（127.0.0.1:0，路径 `/authorize`）、`officialExchangeAndStore()`、`officialPublicKeyOf()`。
2. `/web-login` 的 start/open/poll 三个分支改走官方流程：state=`login_trace_id`，回调兼容 `state`/`login_trace_id` 与 `code`/`auth_code`，state 找不到时回退「唯一未完成 session」。
3. `stacks[panel]` 暴露 `identity`，deps 增加 `identityOf`。
4. 回调 server 实测：`GET /authorize?state=fake&code=fake` → HTTP 400「登录会话不存在或已过期，请回到 DSH 重新发起。」

**验证**：start 返回含 `auth_callback_url=http://127.0.0.1:<port>/authorize`、`code_challenge_method=S256` 的官方 URL；浏览器登录后回调自动导入账号。

**补丁标记**：`officialAuth-20261205`

**提交**：f23fb8d、62b5845

### 4.19.10-r4（2026-12-05）
**背景**：签到按钮点击后「闪过领取中又跳回签到按钮」——上游返回 9074「当前参与用户太多」。

**改动**（`lib/index.js`）：
1. `stacks[panel].claimCheckinOf(accountId)` 从「单次 `client.claimCheckin()`」改为走 `claimWithBusyRetry`：遇 `CHECKIN_BUSY`(9074) 按 `CHECKIN_BUSY_RETRIES=2`、`CHECKIN_BUSY_RETRY_GAP_MS=5000` 重试，每次传 attempt 给 `checkinDeviceIdFor`，由 `checkinRetryDeviceIdOf` 换设备号（源码注释实测：被 9074 拒的 exact 设备号当天会一直被拒，换号下一次即成功）。

**验证**：账号池签到接口实测 `claimed:true, code:0`。

**补丁标记**：`checkinBusyRetry-20261205`

**提交**：4e241c1

### 4.19.10-r5（2026-12-05）
**背景**：r4 的 `checkinRound` 固定为 0，一个账号当天可用的「新号」只有 attempt 1/2 两个；用尽后仍 9074。第三个账号实测 r4 后仍失败。

**改动**（`lib/index.js`）：
1. 新增 `manualCheckinRounds` Map 与 `nextManualCheckinRound(panel, accountId)`：`round = 天数 * 1000 + 当日点击序号`，每次点击递增。
2. `claimCheckinOf` 的 `checkinRound: 0` 改为 `nextManualCheckinRound(panel, accountId)`，让每次点击的 attempt 1/2 都生成上游从未见过的设备号。

**验证**：三个账号全部签到成功（`claimed:true, code:0`）；账号池 `checkedInToday` 全为 true。

**补丁标记**：`manualCheckinRound-20261205`

**提交**：8254115

## 复现与校验

### 从源码重新打包
```powershell
# 必须从实际安装目录打（该目录 package.json 版本正确；~/.dsh/patches 下的 package.json 版本可能是旧的）
Set-Location C:/Users/Enkonya/.dsh/profiles/desktop/node_modules/dsh-connect-trae
npm pack --ignore-scripts --pack-destination E:/Documents/deepseek-harness/模块开发/patched-tarballs
```

### 校验 tarball
```powershell
$b = [IO.File]::ReadAllBytes("dist/dsh-connect-trae-4.19.10-r5.tgz")
([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($b)).Replace("-","").ToLower())
```

### 依赖指向（profile）
`C:/Users/Enkonya/.dsh/profiles/desktop/` 下三份文件必须同步指向同一版本：
- `package.json`（dependencies）
- `pnpm-lock.yaml`（specifier/version/resolution，共 5 处）
- `package-lock.json`（resolved/integrity，共 2+1 处）

## 补丁标记速查
在 `lib/index.js` 中搜索以下标记可定位补丁代码：

| 标记 | 功能 |
|---|---|
| `deviceProfiles-20261204` | 每账号独立虚拟设备 ID |
| `officialAuth-20261205` | 官方 OAuth2 + PKCE 网页登录 |
| `checkinBusyRetry-20261205` | 签到 9074 自动重试换设备号 |
| `manualCheckinRound-20261205` | 手动签到每次点击递增 round |
| `authCodeInfo-20261209` | 网页登录回调解析 authCodeInfo.AuthCode |

## 已知限制
- 9074 是上游活动限流，不能保证 100% 一次成功；r5 通过每次点击换新设备号尽量规避「同号当天一直拒」。
- 官方 OAuth 回调绑定本机 `127.0.0.1` 随机端口，登录期间不能关闭 DSH。
- 设备号由真实 machineId 派生，不随机存储；跨机器不会碰撞。

## 4.19.10-r6（2026-12-06）

标记：`pollBackoff-20261206`

**问题**：`foldCheckin` 在 `failures=0` 时把 `retryAt` 设为 `now + 30s`，外层又是 `setInterval(tick, 3e4)`，
导致一天签完之后仍每 30 秒调用一次签到接口（对内是重复请求，对外是无谓轮询）。

**改动**（`lib/index.js`，5 处）：

1. 新增 `nextCheckinDayStart(now)`：下一个本地签到日 0 点。
2. `tick` 内本轮无失败时把 `retryAt` 直接排到次日 0 点（+0–10 分钟抖动），跨天前不再碰上游。
3. `createAutoCheckin` 新增 `idleToday()`：开关关 / 设备封禁 / 已排到次日 都视为今天无事。
4. 外层 `setInterval` → 递归 `setTimeout`：有待签最快 60s，今天无事降到 1h 兜底，`unref()`。
5. `loader/volatile-update` 里 `automaticCheckin.wake()` 立刻唤醒（账号/设置变更时恢复）。

**验证**：`node --check` 通过；对真实代码切片跑四场景单测（all-claimed 排次日且 idle；has-failed 保持短重试；disabled 完全不跑；no-accounts 排次日）。

**产物**：`dist/dsh-connect-trae-4.19.10-r6.tgz`，sha256 `99da167e75c1c16e38738e9201fe24063bf2617517394566063e3b79fe1e6aee`。

## 4.19.10-r7（2026-12-09）

**基线**：dsh-connect-trae 4.19.10（r6 之上追加）

标记：`authCodeInfo-20261209`

**现象**：点「网页登录」走完 Trae 授权页后，回调页显示「授权页没有返回 code」，账号没有导入。

**根因**：Trae 授权回调带的是 `authCodeInfo`（JSON：`{"AuthCode":"…","ExpireAt":…,"ExpireDuration":600000}`），旧回调只读 `code` / `auth_code`，取值恒为空，于是命中 `code === ""` 分支。

**改动**（`lib/index.js`，3 处）：

1. 新增 `traeAuthorizationCode(url)`：依次取 `code` → `auth_code` → `authCodeInfo.AuthCode` / `authCode` / `code`，`authCodeInfo` 非 JSON 时把原值当授权码。
2. `state` 兼容回调里的驼峰 `loginTraceID`。
3. 多个未完成登录会话时取最近发起的一个（原逻辑要求恰好 1 个；回调的 `loginTraceID` 由上游生成 `trae_…`，与我们发出的 `login_trace_id` 不一致，实际全靠这条兜底）。

**验证**：

- `node --check lib/index.js` 通过。
- 用真实回调 URL 跑 `traeAuthorizationCode`，取到 `AuthCode`（PASS）；同一 URL 用旧逻辑取到空串，复现了缺陷。
- 热重载 `unlag_refresh` 返回 `status=done, rebuild=safe, page=not-reloaded`，补丁标记仍在。
- 注意：热重载后 57059 仍处于 LISTEN（旧回调 server 未显式关闭），是否已由新模块接管未验证；以重新登录的实际结果为准。

**未验证**：拿 `AuthCode + CodeVerifier` 调 `/trae/api/v3/oauth/ExchangeToken` 是否被接受；若被拒，错误会变成 `ExchangeToken 失败（HTTP xxx）`。

**重放脚本**：`codearts-credit-guard-20261119/fix-trae-authcode-callback.mjs`（幂等，插件升级覆盖 `lib/` 后重跑）。

**产物**：`dist/dsh-connect-trae-4.19.10-r7.tgz`，sha256 `0d4fbc6988cb3a86515048f0d847a71f6c16aabaa60f8eae1296bc13c00b96d9`。
