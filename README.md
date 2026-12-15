# Uptime Kuma SSO Gateway

在 Uptime Kuma 之上增加 TOS 单点登录、访问审计与监控告警事件接入的 Deb 应用。

## 为什么

Uptime Kuma 是自托管监控工具，自带通知渠道，但：

- 没有 TOS 单点登录，用户要单独维护一套 Kuma 账号；
- 没有平台级访问审计；
- 告警事件只发到外部通知渠道（Telegram/Slack/邮件等），无法进入 NAS 的统一审计链路。

本应用把这三件事补上，不修改 Uptime Kuma 本身。

## 与 Wekan / PocketBase / Gitea 集成版的差异

| 维度 | Wekan | PocketBase | Gitea | Uptime Kuma |
|---|---|---|---|---|
| 健康检查 | `/api/info` | `/api/health` | `/api/healthz` | `/` |
| 事件模型 | card/list/board | collection/record | push/PR/issue/release | monitor down/up/pending/maintenance |
| 关键字段 | board/card/user | collection/record/action | ref/commits/PR/issue/tag | heartbeat.status/monitor.url/msg |
| 严重级别 | 统一 | 统一 | push/PR/issue 分档 | down=high、pending=medium、up=low |
| 审计语义 | 看板操作 | 数据记录变更 | 代码协作事件 | 监控状态变化 |

适配器、事件语义、健康检查、严重级别映射均独立。

## TOS 集成点

- `.sock` 模式：`/var/api/uptime-kuma-sso.sock`（0660），平台 nginx 8181 代理。
- 认证契约：`Cookie`（TMSESSNAME）+ `X-Csrf-Token`，缺失 401。
- iframe 管理页：`webui.bz2`，配置上游、查看健康与告警审计。
- 审计：JSONL，2MB 轮转。
- 打包：Deb 单包。

## 结构

```
gateway-kit/     # 共享组件（socket/认证/审计/适配器/打包）
app/             # 生成的 Uptime Kuma 集成应用包（Deb 源码）
```

## 构建与测试

```bash
python3 gateway-kit/generate.py \
  --app=uptime-kuma-sso --name='Uptime Kuma SSO Gateway' --adapter=uptime-kuma \
  --upstream=http://127.0.0.1:3001

# 本地 socket 测试
python3 test_uptime_kuma_sso.py   # down / up / auth / audit
```

## 配置

| 路径 | 用途 |
|---|---|
| `/var/api/uptime-kuma-sso.sock` | 平台代理 socket（0660） |
| `/usr/local/uptime-kuma-sso/data` | 配置与审计 |
| `/usr/local/uptime-kuma-sso/logs` | 日志 |
| Shared Folder: None | 不使用共享文件夹 |

webhook 地址：`/v2/proxy/uptime-kuma-sso/api/webhook/uptime-kuma`（在 Uptime Kuma 的通知里配置为 Webhook）。

## 隐私

不接收、不存储监控数据；审计只记录事件元数据（监控名、状态、消息摘要、时间）。数据留在 NAS 本地。

## 许可

- 应用代码：MIT（见 LICENSE）
- Uptime Kuma 上游：MIT（不作为本仓库代码分发）
