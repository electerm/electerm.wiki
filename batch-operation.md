# Batch Operation Widget

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

### Overview

The Batch Operation widget allows you to define and execute multi-step SSH/SFTP workflows with progress tracking. It runs entirely in the frontend without requiring server-side components.

Click the **Batch Operation** button on the left sidebar to open the widget panel, then define your workflow as a JSON array and execute it.

### Features

- **JSON-based workflow definition** - Define steps in a simple JSON array
- **Progress tracking** - Visual feedback for each step's execution status (✓ success, ✗ error, → running)
- **Multiple action types** - Connect SSH, run commands, upload/download files via SFTP, zmodem transfers (trzsz/rzsz)
- **Full SSH auth support** - Password, private key, passphrase, certificate, profiles, tunnels, connection hopping
- **Template support** - Load example workflows and SSH auth reference directly in the editor
- **CLI support** - Run workflows from command line with `electerm -bo "/path/to/workflow.json"`

### Workflow JSON Format

A workflow is a JSON array of steps. Each step must have a `name` and `action` field.

#### Action: `connect` — Connect SSH

Connect to a remote SSH server.

```json
{
  "name": "Connect to Server",
  "action": "connect",
  "host": "192.168.1.100",
  "port": 22,
  "username": "root",
  "authType": "password",
  "password": "your_password",
  "enableSftp": true
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `host` | string | Yes | SSH server address |
| `port` | number | No | SSH port (default: 22) |
| `username` | string | No | SSH username |
| `authType` | string | No | `password`, `privateKey`, or `profiles` (default: password) |
| `password` | string | No | Password for authentication |
| `privateKey` | string | No | Private key content or path for key-based auth |
| `passphrase` | string | No | Passphrase for private key/certificate |
| `certificate` | string | No | Certificate content |
| `profile` | string | No | Profile ID to reuse saved auth |
| `enableSftp` | boolean | No | Enable SFTP (default: true) |
| `enableSsh` | boolean | No | Enable SSH (default: true) |
| `useSshAgent` | boolean | No | Use SSH agent (default: true) |
| `sshAgent` | string | No | SSH agent path |
| `term` | string | No | Terminal type (default: xterm-256color) |
| `encode` | string | No | Charset (default: utf8) |
| `envLang` | string | No | ENV LANG (default: en_US.UTF-8) |
| `setEnv` | string | No | Environment variables: `KEY1=VALUE1 KEY2=VALUE2` |
| `startDirectoryRemote` | string | No | Remote starting directory |
| `startDirectoryLocal` | string | No | Local starting directory |
| `proxy` | string | No | Proxy address (socks5://...) |
| `x11` | boolean | No | Enable X11 forwarding (default: false) |
| `displayRaw` | boolean | No | Display raw output (default: false) |
| `color` | string | No | Tag color, like `#000000` |
| `sshTunnels` | array | No | SSH tunnel definitions |
| `connectionHoppings` | array | No | Connection hopping definitions |

#### Action: `command` — Run Terminal Command

Execute a command in the terminal.

```json
{
  "name": "List Files",
  "action": "command",
  "command": "ls -la /tmp",
  "wait": true
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `command` | string | Yes | Command to execute |
| `wait` | boolean\|number | No | Wait after command. `true` = 2000ms, or specify milliseconds |
| `tabId` | string | No | Specific tab ID (uses active tab if not specified) |

#### Action: `sftp_upload` — Upload via SFTP

Upload a local file or folder to the remote server via SFTP.

```json
{
  "name": "Upload Config File",
  "action": "sftp_upload",
  "localPath": "/local/config/app.json",
  "remotePath": "/etc/app/config.json"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `localPath` | string | Yes | Local file/folder path to upload |
| `remotePath` | string | Yes | Remote destination path |
| `tabId` | string | No | Specific tab ID |

#### Action: `sftp_download` — Download via SFTP

Download a remote file or folder from the server via SFTP.

```json
{
  "name": "Download Log File",
  "action": "sftp_download",
  "remotePath": "/var/log/app.log",
  "localPath": "/local/logs/app.log"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `remotePath` | string | Yes | Remote file/folder path to download |
| `localPath` | string | Yes | Local destination path |
| `tabId` | string | No | Specific tab ID |

#### Action: `zmodem_upload` — Upload via trzsz/rzsz

Upload local files to the remote server using trzsz (trz) or rzsz (rz) protocol.

```json
{
  "name": "Upload via trzsz",
  "action": "zmodem_upload",
  "files": ["/local/file1.txt", "/local/file2.txt"],
  "protocol": "trzsz"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `files` | array | Yes | List of local file paths to upload |
| `protocol` | string | No | `trzsz` or `rzsz` (default: rzsz) |
| `tabId` | string | No | Specific tab ID |

#### Action: `zmodem_download` — Download via trzsz/rzsz

Download remote files from the server using trzsz (tsz) or rzsz (sz) protocol.

```json
{
  "name": "Download via trzsz",
  "action": "zmodem_download",
  "remoteFiles": ["/remote/output1.txt", "/remote/output2.txt"],
  "saveFolder": "/local/downloads",
  "protocol": "trzsz"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `remoteFiles` | array | Yes | List of remote file paths to download |
| `saveFolder` | string | Yes | Local folder path to save downloaded files |
| `protocol` | string | No | `trzsz` or `rzsz` (default: rzsz) |
| `tabId` | string | No | Specific tab ID |

#### Action: `wait` — Wait

Pause execution for a specified duration.

```json
{
  "name": "Wait for Processing",
  "action": "wait",
  "duration": 5000
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `duration` | number | No | Wait time in milliseconds (default: 1000) |

### Complete Workflow Example

```json
[
  {
    "name": "Step 1: Connect to Production Server",
    "action": "connect",
    "host": "prod.example.com",
    "port": 22,
    "username": "deploy",
    "authType": "privateKey",
    "privateKey": "~/.ssh/id_rsa",
    "passphrase": "my-secret",
    "enableSftp": true
  },
  {
    "name": "Step 2: Check Disk Space",
    "action": "command",
    "command": "df -h",
    "wait": 2000
  },
  {
    "name": "Step 3: Upload Deploy Script",
    "action": "sftp_upload",
    "localPath": "/home/user/deploy.sh",
    "remotePath": "/tmp/deploy.sh"
  },
  {
    "name": "Step 4: Make Script Executable",
    "action": "command",
    "command": "chmod +x /tmp/deploy.sh",
    "wait": 1000
  },
  {
    "name": "Step 5: Download Deployment Log",
    "action": "sftp_download",
    "remotePath": "/var/log/deploy.log",
    "localPath": "/home/user/deploy.log"
  }
]
```

### How to Use

1. **Open the Widget**: Navigate to Widgets > Batch Operation in the left sidebar
2. **Edit Workflow**: Use the built-in JSON editor to define your workflow
3. **Load Template**: Click "Load Template" to insert an example workflow
4. **SSH Auth Reference**: Click "SSH Auth Reference" to view all available SSH authentication options
5. **Execute**: Click "Execute Workflow" to run the steps sequentially

During execution, the widget displays progress for each step:
- ✓ Success: Step completed successfully
- ✗ Error: Step failed (error message shown)
- → Running: Current step being executed

### Command Line Usage

Run a workflow from the command line:

```bash
electerm -bo "/path/to/workflow.json"
```

The workflow executes automatically on startup. Progress and results are logged to the console.

### SSH Tunnels Format

```json
"sshTunnels": [
  {
    "sshTunnel": "forwardRemoteToLocal",
    "sshTunnelLocalHost": "127.0.0.1",
    "sshTunnelLocalPort": 8080,
    "sshTunnelRemoteHost": "127.0.0.1",
    "sshTunnelRemotePort": 80,
    "name": "Web Forward"
  }
]
```

Tunnel types:
- `forwardRemoteToLocal` — Forward remote port to local
- `forwardLocalToRemote` — Forward local port to remote
- `dynamicForward` — Dynamic SOCKS proxy

### Connection Hopping Format

```json
"connectionHoppings": [
  {
    "host": "jump-server.example.com",
    "port": 22,
    "username": "jumpuser",
    "password": "jumppass",
    "privateKey": "",
    "passphrase": "",
    "certificate": "",
    "authType": "password",
    "profile": ""
  }
]
```

### Notes

- Steps execute sequentially in order
- If a step fails, execution stops and the error is shown
- The `tabId` field is auto-populated from the previous connect step
- For SFTP file transfers, ensure `enableSftp` is true in the connect step
- Zmodem requires the target protocol (trz/rz/tsz/sz) to be installed on the remote server

---

## 中文

### 概述

批量操作小部件允许您定义和执行多步骤 SSH/SFTP 工作流，并提供进度跟踪功能。它完全在前端运行，无需服务器端组件。

在左侧侧边栏单击**批量操作**按钮，打开小部件面板，然后将工作流定义为 JSON 数组并执行。

### 功能

- **基于 JSON 的工作流定义** — 在简单的 JSON 数组中定义步骤
- **进度跟踪** — 每个步骤执行状态的可视化反馈（✓ 成功、✗ 错误、→ 运行中）
- **多种操作类型** — 连接 SSH、运行命令、SFTP 上传/下载、trzsz/rzsz 文件传输
- **完整的 SSH 认证支持** — 密码、私钥、密码短语、证书、配置文件、隧道、跳板
- **模板支持** — 在编辑器中直接加载示例工作流和 SSH 认证参考
- **命令行支持** — 使用 `electerm -bo "/path/to/workflow.json"` 从命令行运行工作流

### 工作流 JSON 格式

工作流是一个 JSON 数组，每个步骤必须有 `name` 和 `action` 字段。

#### 操作类型：`connect` — 连接 SSH

连接到远程 SSH 服务器。

```json
{
  "name": "连接服务器",
  "action": "connect",
  "host": "192.168.1.100",
  "port": 22,
  "username": "root",
  "authType": "password",
  "password": "your_password",
  "enableSftp": true
}
```

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `host` | string | 是 | SSH 服务器地址 |
| `port` | number | 否 | SSH 端口（默认：22） |
| `username` | string | 否 | SSH 用户名 |
| `authType` | string | 否 | `password`、`privateKey` 或 `profiles`（默认：password） |
| `password` | string | 否 | 认证密码 |
| `privateKey` | string | 否 | 私钥内容或路径 |
| `passphrase` | string | 否 | 私钥/证书的密码短语 |
| `certificate` | string | 否 | 证书内容 |
| `profile` | string | 否 | 用于重用已保存认证的配置文件 ID |
| `enableSftp` | boolean | 否 | 启用 SFTP（默认：true） |
| `enableSsh` | boolean | 否 | 启用 SSH（默认：true） |
| `useSshAgent` | boolean | 否 | 使用 SSH 代理（默认：true） |
| `sshAgent` | string | 否 | SSH 代理路径 |
| `term` | string | 否 | 终端类型（默认：xterm-256color） |
| `encode` | string | 否 | 字符集（默认：utf8） |
| `envLang` | string | 否 | 环境变量 LANG（默认：en_US.UTF-8） |
| `setEnv` | string | 否 | 环境变量：`KEY1=VALUE1 KEY2=VALUE2` |
| `startDirectoryRemote` | string | 否 | 远程起始目录 |
| `startDirectoryLocal` | string | 否 | 本地起始目录 |
| `proxy` | string | 否 | 代理地址（socks5://...） |
| `x11` | boolean | 否 | 启用 X11 转发（默认：false） |
| `displayRaw` | boolean | 否 | 显示原始输出（默认：false） |
| `color` | string | 否 | 标签颜色，如 `#000000` |
| `sshTunnels` | array | 否 | SSH 隧道定义 |
| `connectionHoppings` | array | 否 | 连接跳板定义 |

#### 操作类型：`command` — 运行终端命令

在终端中执行命令。

```json
{
  "name": "列出文件",
  "action": "command",
  "command": "ls -la /tmp",
  "wait": true
}
```

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `command` | string | 是 | 要执行的命令 |
| `wait` | boolean\|number | 否 | 命令执行后等待时间。`true` = 2000ms，或指定毫秒数 |
| `tabId` | string | 否 | 指定标签页 ID（不指定则使用当前活动标签页） |

#### 操作类型：`sftp_upload` — SFTP 上传

通过 SFTP 将本地文件或文件夹上传到远程服务器。

```json
{
  "name": "上传配置文件",
  "action": "sftp_upload",
  "localPath": "/local/config/app.json",
  "remotePath": "/etc/app/config.json"
}
```

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `localPath` | string | 是 | 要上传的本地文件/文件夹路径 |
| `remotePath` | string | 是 | 远程目标路径 |
| `tabId` | string | 否 | 指定标签页 ID |

#### 操作类型：`sftp_download` — SFTP 下载

通过 SFTP 从远程服务器下载文件或文件夹到本地。

```json
{
  "name": "下载日志文件",
  "action": "sftp_download",
  "remotePath": "/var/log/app.log",
  "localPath": "/local/logs/app.log"
}
```

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `remotePath` | string | 是 | 要下载的远程文件/文件夹路径 |
| `localPath` | string | 是 | 本地目标路径 |
| `tabId` | string | 否 | 指定标签页 ID |

#### 操作类型：`zmodem_upload` — trzsz/rzsz 上传

使用 trzsz (trz) 或 rzsz (rz) 协议将本地文件上传到远程服务器。

```json
{
  "name": "通过 trzsz 上传",
  "action": "zmodem_upload",
  "files": ["/local/file1.txt", "/local/file2.txt"],
  "protocol": "trzsz"
}
```

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `files` | array | 是 | 要上传的本地文件路径列表 |
| `protocol` | string | 否 | `trzsz` 或 `rzsz`（默认：rzsz） |
| `tabId` | string | 否 | 指定标签页 ID |

#### 操作类型：`zmodem_download` — trzsz/rzsz 下载

使用 trzsz (tsz) 或 rzsz (sz) 协议从远程服务器下载文件。

```json
{
  "name": "通过 trzsz 下载",
  "action": "zmodem_download",
  "remoteFiles": ["/remote/output1.txt", "/remote/output2.txt"],
  "saveFolder": "/local/downloads",
  "protocol": "trzsz"
}
```

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `remoteFiles` | array | 是 | 要下载的远程文件路径列表 |
| `saveFolder` | string | 是 | 保存下载文件的本地文件夹路径 |
| `protocol` | string | 否 | `trzsz` 或 `rzsz`（默认：rzsz） |
| `tabId` | string | 否 | 指定标签页 ID |

#### 操作类型：`wait` — 等待

暂停执行指定的时间。

```json
{
  "name": "等待处理完成",
  "action": "wait",
  "duration": 5000
}
```

| 字段 | 类型 | 必填 | 描述 |
|------|------|------|------|
| `duration` | number | 否 | 等待时间，单位毫秒（默认：1000） |

### 完整工作流示例

```json
[
  {
    "name": "步骤 1：连接生产服务器",
    "action": "connect",
    "host": "prod.example.com",
    "port": 22,
    "username": "deploy",
    "authType": "privateKey",
    "privateKey": "~/.ssh/id_rsa",
    "passphrase": "my-secret",
    "enableSftp": true
  },
  {
    "name": "步骤 2：检查磁盘空间",
    "action": "command",
    "command": "df -h",
    "wait": 2000
  },
  {
    "name": "步骤 3：上传部署脚本",
    "action": "sftp_upload",
    "localPath": "/home/user/deploy.sh",
    "remotePath": "/tmp/deploy.sh"
  },
  {
    "name": "步骤 4：设置脚本可执行权限",
    "action": "command",
    "command": "chmod +x /tmp/deploy.sh",
    "wait": 1000
  },
  {
    "name": "步骤 5：下载部署日志",
    "action": "sftp_download",
    "remotePath": "/var/log/deploy.log",
    "localPath": "/home/user/deploy.log"
  }
]
```

### 使用方法

1. **打开小部件**：导航到 小部件 > 批量操作
2. **编辑工作流**：使用内置 JSON 编辑器定义工作流
3. **加载模板**：点击"加载模板"插入示例工作流
4. **SSH 认证参考**：点击"SSH 认证参考"查看所有可用的 SSH 认证选项
5. **执行**：点击"执行工作流"按顺序运行步骤

执行期间会显示每个步骤的进度：
- ✓ 成功：步骤已完成
- ✗ 错误：步骤失败（显示错误消息）
- → 运行中：当前正在执行的步骤

### 命令行用法

从命令行运行工作流：

```bash
electerm -bo "/path/to/workflow.json"
```

工作流在启动时自动执行。进度和结果会输出到控制台。

### SSH 隧道格式

```json
"sshTunnels": [
  {
    "sshTunnel": "forwardRemoteToLocal",
    "sshTunnelLocalHost": "127.0.0.1",
    "sshTunnelLocalPort": 8080,
    "sshTunnelRemoteHost": "127.0.0.1",
    "sshTunnelRemotePort": 80,
    "name": "Web 转发"
  }
]
```

隧道类型：
- `forwardRemoteToLocal` — 远程端口转发到本地
- `forwardLocalToRemote` — 本地端口转发到远程
- `dynamicForward` — 动态 SOCKS 代理

### 连接跳板格式

```json
"connectionHoppings": [
  {
    "host": "jump-server.example.com",
    "port": 22,
    "username": "jumpuser",
    "password": "jumppass",
    "privateKey": "",
    "passphrase": "",
    "certificate": "",
    "authType": "password",
    "profile": ""
  }
]
```

### 注意事项

- 步骤按顺序依次执行
- 如果某个步骤失败，执行将停止并显示错误
- `tabId` 字段会自动从前面的连接步骤获取
- 对于 SFTP 文件传输，请确保在连接步骤中 `enableSftp` 为 `true`
- Zmodem 需要在远程服务器上安装对应的协议（trz/rz/tsz/sz）
