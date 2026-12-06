# NJUPT Portal 自动登录

南京邮电大学校园网（Dr.COM ePortal）掉线自动重登。兼容 BusyBox，可在 OpenWrt 路由器上直接运行。

## 登录

只需 `portal_login.sh` 一个文件。

**依赖**：`sh`、`curl` 或 `wget`、`openssl`、`ip` 或 `ifconfig`

**配置**：编辑脚本顶部

```sh
PASSWORD="校园网密码"
ACCOUNTS_FILE="/path/to/accounts.txt"   # 每行一个学号，# 开头为注释
FORCE_IP=""       # 可选，留空自动检测
FORCE_MAC=""      # 可选，留空自动读取
```

多账号依次尝试，成功即止。

**运行**：

```cron
* * * * * /path/to/portal_login.sh >> /var/log/portal_login.log 2>&1
```

在线时只发一次探测请求即退出；掉线时自动登录。手动执行等价于一次 cron 触发。

**工作流程**：

1. 访问外网判断是否在线（响应含 portal 特征即为掉线）
2. 获取本机 IP、MAC
3. 请求 `loadConfig` 判断协议：有 `rcn` 走 AES，无则走明文 JSONP；请求失败时回落明文
4. 逐账号尝试登录

**排障**：

| 现象 | 原因 |
|------|------|
| `认证出现异常` | 参数表与服务端要求不符，见 [ANALYSIS.md](ANALYSIS.md) |
| `认证操作非本机终端` | 请求参数与实际终端不匹配 |
| `another login instance running` | 单实例锁生效，上一轮尚未结束，正常 |
| 代理环境下无法连接 | `p.njupt.edu.cn` 解析到内网，设 `HOST_IP=10.10.244.11` 绕过 DNS |

## 漂移监测（可选）

portal 的认证逻辑会不定期变动。三个独立脚本用于发现和记录变动，均不依赖登录脚本，可单独使用：

| 脚本 | 作用 | 建议 cron |
|------|------|-----------|
| `portal_probe.sh` | 拉取 portal 前端资源与 `loadConfig`，归一化后与 baseline 比对哈希；同时用假 IP、假凭据探测服务端校验响应，一并纳入指纹 | 每日一次 |
| `portal_capture.sh` | 掉线时抓取劫持页、登录页、JS、`loadConfig` 存档。在线时静默退出 | `*/5` |
| `drift_check.sh` | 汇总 `capture` 的目录事件与登录日志中的失败模式，写入状态文件并在跃变时告警 | `*/5` |

```cron
17 4 * * * /path/to/portal_probe.sh    >> /var/log/portal_login.log 2>&1
*/5 * * * * /path/to/portal_capture.sh >> /var/log/portal_login.log 2>&1
*/5 * * * * /path/to/drift_check.sh     >> /var/log/portal_login.log 2>&1
```

`portal_probe.sh` 首次运行会告警并落盘样本，确认无误后执行 `portal_probe.sh ack` 建立基线；此后再告警即表示 portal 有变化，处理完再次 `ack`。`drift_check.sh ack` 同理，用于确认已审阅新的抓取目录。

`drift_check.sh` 默认读取脚本同目录下的 `captures/` 与 `/var/log/portal_login.log`，可用环境变量 `CAPTURES`、`DRIFT_LOG` 覆盖。

## MAC 轮换（可选，OpenWrt）

`mac_rotate.sh` 每次执行完成一轮：注销当前会话 → 修改 WAN 口 MAC → 重拨获取新 IP → 调用登录脚本。

```cron
0 5 * * * /path/to/mac_rotate.sh
0 17 * * * /path/to/mac_rotate.sh
```

默认操作名为 `wan` 的接口，可通过环境变量覆盖：`WAN_IF`、`WAN6_IF`（留空则不处理 IPv6）、`WAN_DEV`（uci 设备节）、`LOGIN_SCRIPT`。脚本会自行对齐到每分钟第 2 秒启动，以避开登录脚本的整点触发。

## 文件

| 路径 | 说明 |
|------|------|
| `portal_login.sh` | 登录脚本 |
| `portal_probe.sh` `portal_capture.sh` `drift_check.sh` | 漂移监测 |
| `mac_rotate.sh` | MAC 轮换 |
| `ANALYSIS.md` | 协议分析：认证流程、参数、校验顺序、端点清单 |
| `reference/20261116/` | portal 前端脚本样本（`a41.js` 编排层、`a40.js` 业务层） |
| `reference/captures/` | 抓取样本（已脱敏） |
| `reference/legacy/` | 旧版前端脚本与请求样本 |

## 相关

- 认证协议细节与变更记录见 [ANALYSIS.md](ANALYSIS.md)
