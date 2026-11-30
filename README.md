# aclclouds-Run

ACLClouds 免费服务器自动续期（GitHub Actions + Playwright）。

## 单账号（兼容旧配置）

在仓库 `Settings → Secrets and variables → Actions` 添加：

- `ACL_EMAIL`：邮箱
- `ACL_PASSWORD`：密码
- `ACL_SERVER_ID`：服务器 ID，多个用英文逗号分隔

## 多账号（推荐）

添加一个 `ACL_ACCOUNTS` Secret，值为 JSON 数组：

```json
[
  {
    "name": "主账号",
    "email": "a@example.com",
    "password": "password-a",
    "server_ids": ["uuid-1", "uuid-2"]
  },
  {
    "name": "小号",
    "email": "b@example.com",
    "password": "password-b",
    "server_ids": ["uuid-3"]
  }
]
```

- `name` 可选，仅用于日志和 Telegram 区分。
- `server_ids` 可以是数组，也可以是英文逗号分隔的字符串；单服务器也可用 `server_id`。
- 设置 `ACL_ACCOUNTS` 后，旧的 `ACL_EMAIL` / `ACL_PASSWORD` / `ACL_SERVER_ID` 和 `ACL_EXTRA_ACCOUNTS` 都不再生效。
- 账号按顺序执行；某个账号登录失败不会影响后续账号，最终只要有一个失败，工作流就标记为失败。

### 保留现有单账号，只追加账号

不想迁移原有 `ACL_EMAIL` / `ACL_PASSWORD` / `ACL_SERVER_ID` 时，只需新增 `ACL_EXTRA_ACCOUNTS` Secret，值同样是上面的 JSON 数组。脚本会先运行原有单账号，再依次运行追加账号。

## Telegram（可选）

- `TG_BOT_TOKEN`
- `TG_CHAT_ID`
