# Uptime Kuma SSO Gateway

TOS 7 Deb 应用（iframe / .sock）：uptime-kuma 的 TOS 认证网关、访问审计与 webhook 事件入口。

## 集成点

- 健康检查：`GET /api/status` 探测上游（默认 `http://127.0.0.1:3001`）
- 事件入口：`POST /v2/proxy/uptime-kuma-sso/api/webhook`（配置到 uptime-kuma 的 outgoing webhook）
- 审计：`GET /api/audit`，记录访问与 webhook 事件（JSONL，2MB 轮转）
- 认证：平台 `Cookie` + `X-Csrf-Token`（缺失返回 401）

## 构建与提交

```bash
python3 tos-apps/gateway-kit/generate.py --app=uptime-kuma-sso
# 产物：tos-apps/uptime-kuma-sso/（4 文件 + DEBIAN + bin + webui.bz2）
```

## 权限与运行时清单

| 权限/路径 | 用途 |
|---|---|
| Unix socket `/var/api/uptime-kuma-sso.sock` | 平台代理 |
| `/usr/local/uptime-kuma-sso/data` | 配置与审计日志 |
| User `uptime-kuma-sso` | 隔离运行 |
| Shared Folder: None | 不使用共享文件夹 |
