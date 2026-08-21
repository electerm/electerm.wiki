# SSH Proxy Command and NetBird Support (SSH 代理命令与 NetBird 支持)

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

Since electerm supports connecting to SSH servers through an external **proxy command**, just like the OpenSSH `ProxyCommand` option. This also enables automatic support for [NetBird](https://netbird.io/) SSH (identity-aware SSH over the NetBird network) with zero configuration.

### What is a proxy command?

A proxy command is an external program that establishes the SSH connection for you and speaks the SSH protocol on its standard input/output. electerm spawns the command and tunnels the whole SSH session (terminal, SFTP, port forwarding) through it. This is the same mechanism OpenSSH uses for `ProxyCommand`.

Common use cases:

- [NetBird SSH](https://docs.netbird.io/manage/peers/ssh) — browser SSO based, identity-aware SSH to NetBird peers
- [cloudflared access](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/use-cases/ssh/) — SSH through Cloudflare Access
- `aws ssm session-manager-plugin`, `kubectl exec`, corporate jump agents, or any stdio-based SSH connector

### NetBird: automatic, zero configuration

If the `netbird` binary is installed and you connect to a NetBird peer address (the `100.64.0.0/10` range, e.g. `100.99.0.1`), electerm:

1. Runs `netbird ssh detect <host> <port>` to check whether the target is a NetBird SSH server requiring JWT authentication.
2. If yes, spawns `netbird ssh proxy <host> <port>` and tunnels the SSH session through it — exactly what the plain `ssh` client does via the config NetBird writes to `/etc/ssh/ssh_config.d/99-netbird.conf`.

You will see a notification with the SSO login URL when NetBird asks for authentication — click the link to complete the login in your browser, and the connection continues automatically.

Notes:

- Host key verification is skipped for proxied connections: NetBird's proxy serves an ephemeral host key per run (same reason NetBird's own OpenSSH config sets `StrictHostKeyChecking no`). Security is provided by the NetBird tunnel and JWT identity, not by host keys.
- If `netbird` is not installed, or the target is not a NetBird server, electerm connects directly — nothing changes for regular connections.
- If your `netbird` binary is not in `PATH`, set the environment variable `ELECTERM_NETBIRD_BIN` to its full path before starting electerm.

### Generic proxy command: per-bookmark option

Any SSH bookmark can use an explicit proxy command:

1. Open the bookmark editor and go to the **Settings** tab.
2. Find the **proxy command** field.
3. Enter the command. Placeholders are expanded like in OpenSSH:
   - `%h` — host
   - `%p` — port
   - `%r` — username
4. Save and connect.

Examples:

```text
netbird ssh proxy %h %p
cloudflared access ssh --hostname %h
```

Notes:

- The command runs on the machine where electerm runs, with your user permissions.
- The explicit proxy command takes precedence for that bookmark; the SOCKS/HTTP `proxy` field and the auto NetBird detection do not apply when it is set.
- Host key verification is skipped for proxied connections (the command provides the transport).
- The command's stderr is shown in a notification, which is where NetBird prints the SSO login URL.

### Troubleshooting

- **No proxy used?** Check the host: auto-detection only runs for `100.64.0.0/10` addresses. For other hosts, use the explicit `proxy command` field.
- **`netbird` not found?** Install NetBird or point `ELECTERM_NETBIRD_BIN` to the binary.
- **Connection fails through the command?** Run the command manually to see its error: `netbird ssh proxy <host> <port>` should print the SSO URL or an error message.

---

## 中文

electerm 支持通过外部**代理命令**(proxy command)连接 SSH 服务器,与 OpenSSH 的 `ProxyCommand` 选项类似。同时基于该机制实现了对 [NetBird](https://netbird.io/) SSH(基于 NetBird 网络的身份感知 SSH)的自动支持,无需任何配置。

### 什么是代理命令?

代理命令是一个外部程序,由它负责建立到目标的 SSH 连接,并通过自己的标准输入/输出传输 SSH 协议数据。electerm 会启动这个命令,并把整个 SSH 会话(终端、SFTP、端口转发)通过它传输。这与 OpenSSH 使用 `ProxyCommand` 的机制完全相同。

常见使用场景:

- [NetBird SSH](https://docs.netbird.io/manage/peers/ssh) — 通过浏览器 SSO 登录的、身份感知的 NetBird peer SSH 访问
- [cloudflared access](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/use-cases/ssh/) — 通过 Cloudflare Access 的 SSH 连接
- `aws ssm session-manager-plugin`、`kubectl exec`、企业跳板代理,或任何基于 stdio 的 SSH 连接器

### NetBird:全自动,零配置

只要安装了 `netbird` 命令,当你连接 NetBird peer 地址(`100.64.0.0/10` 网段,例如 `100.99.0.1`)时,electerm 会:

1. 运行 `netbird ssh detect <host> <port>` 检测目标是否为需要 JWT 认证的 NetBird SSH 服务器。
2. 如果是,则启动 `netbird ssh proxy <host> <port>`,并通过它传输 SSH 会话 —— 与系统 `ssh` 命令通过 NetBird 写入 `/etc/ssh/ssh_config.d/99-netbird.conf` 的配置进行连接的行为完全一致。

当 NetBird 需要认证时,你会看到一个包含 SSO 登录 URL 的通知 —— 点击链接在浏览器中完成登录,连接会自动继续。

说明:

- 走代理的连接会跳过 host key 校验:NetBird 代理每次运行使用临时 host key(这也是 NetBird 自己的 OpenSSH 配置设置 `StrictHostKeyChecking no` 的原因)。安全性由 NetBird 隧道和 JWT 身份保证,而非 host key。
- 如果未安装 `netbird`,或目标不是 NetBird 服务器,electerm 会直接连接 —— 普通连接行为完全不变。
- 如果 `netbird` 不在 `PATH` 中,可在启动 electerm 前设置环境变量 `ELECTERM_NETBIRD_BIN` 指向它的完整路径。

### 通用代理命令:书签级选项

任何 SSH 书签都可以显式指定代理命令:

1. 打开书签编辑器,进入 **Settings(设置)** 标签页。
2. 找到 **proxy command(代理命令)** 输入框。
3. 填入命令。占位符与 OpenSSH 一致:
   - `%h` — 主机
   - `%p` — 端口
   - `%r` — 用户名
4. 保存并连接。

示例:

```text
netbird ssh proxy %h %p
cloudflared access ssh --hostname %h
```

说明:

- 命令在 electerm 运行的机器上以当前用户权限执行。
- 显式代理命令对该书签优先;设置后 SOCKS/HTTP `proxy` 字段和 NetBird 自动检测都不生效。
- 走代理的连接会跳过 host key 校验(传输由命令提供)。
- 命令的 stderr 会显示在通知中,NetBird 的 SSO 登录 URL 就是从这里展示的。

### 故障排查

- **没有走代理?** 检查主机地址:自动检测只对 `100.64.0.0/10` 网段地址生效。其他主机请使用显式 `proxy command` 字段。
- **找不到 `netbird`?** 安装 NetBird,或设置 `ELECTERM_NETBIRD_BIN` 指向该程序。
- **通过命令连接失败?** 手动运行命令查看错误:`netbird ssh proxy <host> <port>` 应输出 SSO URL 或错误信息。
