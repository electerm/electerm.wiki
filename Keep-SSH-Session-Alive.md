# Keep SSH Session Alive

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

### Why Sessions Disconnect

When an SSH connection is idle for too long, the server or network equipment (firewall, router) may silently drop the connection. This results in a "frozen" terminal that no longer responds.

### Method 1: Set Keep Alive Interval in Settings

You can configure electerm to automatically send keep alive packets at a regular interval:

1. Open **Settings** (the gear icon in the top right).
2. Find the **SSH Keep Alive Interval** option.
3. Set a value in seconds (e.g., `60`). Electerm will send a keep alive message to the server every N seconds during idle connections.
4. Save the settings.

This is a passive, low-overhead approach that works well for most cases.

### Method 2: Use the Keep Alive Icon

If you need a more active keep alive mechanism, use the **keep alive icon** in the terminal toolbar:

1. Open an SSH session.
2. Click the **keep alive icon** in the terminal toolbar:

   ![Keep Alive Icon](https://github.com/user-attachments/assets/29eff597-c236-4078-a390-475939f0fd15)

3. Once activated, electerm will send an **Enter key** to the server **every 3 seconds** to keep the session active.
4. Click the icon again to deactivate.

> **Note:** Sending Enter every 3 seconds is more aggressive and may interfere with interactive commands (e.g., editing in `vim`). Use this method when the session is idle or in a shell prompt.

### Which Method to Use?

| Scenario | Recommended Method |
|---|---|
| Normal usage, preventing timeout | Settings: Keep Alive Interval |
| Very restrictive network / firewall | Keep Alive Icon (Enter every 3s) |
| Long-running background tasks | Either method works |

---

## 中文

### 为什么 SSH 会话会断开

当 SSH 连接长时间处于空闲状态时，服务器或网络设备（防火墙、路由器）可能会悄悄断开连接。这会导致终端"卡住"，不再响应。

### 方法一：在设置中配置保活间隔

你可以配置 electerm 在固定间隔自动发送保活数据包：

1. 打开**设置**（右上角齿轮图标）。
2. 找到 **SSH 保活间隔** 选项。
3. 设置一个以秒为单位的值（例如 `60`）。electerm 会在连接空闲时每 N 秒向服务器发送一次保活消息。
4. 保存设置。

这是一种被动、低开销的方式，适用于大多数场景。

### 方法二：使用保活图标

如果你需要更主动的保活机制，可以使用终端工具栏中的**保活图标**：

1. 打开一个 SSH 会话。
2. 点击终端工具栏中的**保活图标**：

   ![保活图标](https://github.com/user-attachments/assets/29eff597-c236-4078-a390-475939f0fd15)

3. 激活后，electerm 会**每 3 秒**向服务器发送一个**回车键**来保持会话活跃。
4. 再次点击该图标即可关闭。

> **注意：** 每 3 秒发送回车键比较激进，可能会干扰交互式命令（例如在 `vim` 中编辑）。建议在会话空闲或处于 shell 提示符时使用此方法。

### 应该使用哪种方法？

| 场景 | 推荐方法 |
|---|---|
| 正常使用，防止超时 | 设置：保活间隔 |
| 严格的网络环境 / 防火墙 | 保活图标（每 3 秒发送回车） |
| 长时间运行的后台任务 | 两种方法都可以 |
