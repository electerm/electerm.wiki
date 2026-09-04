# Use X11 forwarding in electerm

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

electerm does **not** have a built-in X11 renderer. It only *forwards* the X11 protocol through the SSH connection — the actual drawing is done by an X server running on your own OS (Xming / VcXsrv on Windows, XQuartz on macOS, X.org / XWayland on Linux). So before you can run remote GUI apps, you must install and start an X server locally.

### How it works

```
remote GUI app  →  sshd on the remote server  →  SSH X11 channel  →  electerm  →  local X server  →  your screen
```

- X11 forwarding is implemented for **SSH bookmarks only** (not telnet / serial / RDP / VNC / local terminals).
- It is a per-bookmark option, default is **off**.
- All X11 traffic travels inside the SSH connection, so it is encrypted.

### Requirements

**Local machine**

- An X server running before you connect (see the OS list below).

**Remote server (`sshd_config`)**

```bash
X11Forwarding yes
X11UseLocalhost yes    # default
```

`xauth` must be installed on the remote server as well (`apt install xauth` / `yum install xorg-x11-xauth`), otherwise sshd cannot set up the forwarded display.

### Enable it

1. Edit (or create) an SSH bookmark → **Settings** tab → turn on the **`x11`** switch → save.
2. Connect. X11 options only take effect at session start, so reconnect after changing it.
3. Check that the remote side got a display:

   ```bash
   echo $DISPLAY      # should print something like localhost:10.0
   ```

4. Run a GUI app, for example `xclock`, `gedit`, `xeyes`, `nautilus`.

### X server software by OS

#### Windows (no X server shipped with the OS — you must install one)

| App | Link | Free | Note |
| --- | --- | --- | --- |
| **VcXsrv** (recommended) | [sourceforge.net/projects/vcxsrv](https://sourceforge.net/projects/vcxsrv/) · [newer builds](https://github.com/marchaesen/vcxsrv/releases) | Yes | Start it with **XLaunch**: *Multiple windows* → *Start no client* → **check "Disable access control"** → finish. Keep display number **0** (TCP port 6000). |
| Xming | [straightrunning.com/XmingNotes](https://www.straightrunning.com/XmingNotes/) | Yes (public build, last release 2016) / paid updated build | Lightweight; launch Xming with display number 0 and access control disabled. |
| GWSL | [opticos.github.io/gwsl](https://opticos.github.io/gwsl/) · [Microsoft Store](https://apps.microsoft.com/store/detail/gwsl/9NL6KD1H33V3) | Yes | VcXsrv + a friendly dashboard, also handles WSL. |
| X410 | [x410.dev](https://x410.dev/) | Paid (Microsoft Store) | Best HiDPI/WSL integration; supports windowed / fullscreen / floating desktop modes. |
| MobaXterm (built-in X server) | [mobaxterm.mobatek.net](https://mobaxterm.mobatek.net/) | Yes (Home edition) | Its X server keeps running in the background; other SSH clients (including electerm) can use it. |
| Cygwin/X | [x.cygwin.com](https://x.cygwin.com/) | Yes | The `xorg-server` package of Cygwin; for people who already use Cygwin. |
| Xmanager (NetSarang) | [netsarang.com](https://www.netsarang.com/) | Paid | Commercial suite with X server + SSH client. |
| WSLg | built into Windows 11 / Windows 10 (WSL 2) | Yes | Only serves GUI apps *inside WSL 2*, it is not a Windows-side X server that electerm on Windows can reach. If you run the **Linux build of electerm inside WSL 2**, WSLg works as the local X server. |

> Windows notes: electerm cannot use unix sockets here, so it ends up connecting over TCP — your X server must listen on `127.0.0.1:6000` (display 0), and **Windows Defender Firewall must not block it** (allow *public* access for VcXsrv/others). There is no `xauth` on Windows, so electerm always sends an empty cookie — that is why "Disable access control" is required.

#### macOS

| App | Link | Free | Note |
| --- | --- | --- | --- |
| **XQuartz** | [xquartz.org](https://www.xquartz.org/) | Yes | The only practical option (2.8.6 requires macOS 10.13+). Install → **log out and log back in** so that `DISPLAY` is set for GUI apps. `xauth` lives in `/opt/X11/bin`. |
| X11.app (Apple, 10.5–10.7) | — | — | Obsolete, do not use. |

> macOS notes: if electerm was launched from Dock/Finder, its `PATH` normally does not contain `/opt/X11/bin`, so it cannot read the cookie and falls back to an empty one. In that case either disable access control (**XQuartz → Settings → Security → uncheck "Authenticate connections"**, or run `xhost +` in an xterm), or start electerm from a shell that has `/opt/X11/bin` in `PATH`. Electerm talks to XQuartz through `/tmp/.X11-unix/X0`, so "Allow connections from network clients" is not needed.

#### Linux

| App | Link | Free | Note |
| --- | --- | --- | --- |
| **X.org** (X11 session) | shipped by your distro | Yes | Nothing to install. Modern distros start it with `-nolisten tcp`, so only the unix socket `/tmp/.X11-unix/X0` works — which is what electerm tries first. |
| **XWayland** | shipped with GNOME/KDE Wayland sessions | Yes | If you are on a Wayland session, X11 forwarding depends on XWayland running; you may need `xhost +localhost` first. |
| Xephyr | distro package `xserver-xephyr` | Yes | Nested X server, useful for testing / isolating remote windows. |
| Xvfb | distro package `xvfb` | Yes | Virtual (invisible) X server, for automation/CI only. |

> Linux notes: electerm reads the cookie with `xauth list :0`, so if your session is not display `:0` (e.g. `:1`), the cookie will be empty and you need `xhost +localhost` or `xhost +`.

#### Other platforms

- **Web / mobile builds (electerm-web, iOS, Android, HarmonyOS)**: X11 forwarding is not available — there is no local X server for the app to talk to. Use the desktop app.

### How electerm finds your X server (technical details)

When a bookmark has `x11` enabled, at connect time electerm:

1. Runs `echo $DISPLAY` in **its own process environment** and keeps the value.
2. Runs `xauth list :0` and keeps the `MIT-MAGIC-COOKIE-1` value as the X11 cookie (hard-coded to display `:0`).
3. When the remote side opens an X11 channel, it tries, in order:
   - the `$DISPLAY` value itself if it contains `/tmp` (or `/tmp/.X11-unix/X0` when `DISPLAY` is empty), then `/tmp/.X11-unix/X1` … `X99`;
   - then TCP `127.0.0.1:6000` … `6099`.
   The first socket that connects is piped to the channel.

Consequences worth knowing:

- On Windows the 100 unix-socket attempts always fail and the connection is only made through TCP port 6000+, so **display number 0** matters.
- If `xauth` is missing from electerm's `PATH`, or the local display is not `:0`, the cookie is empty — the local X server then refuses the connection unless access control is disabled.

### Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `echo $DISPLAY` prints nothing in the remote shell | `x11` switch off in the bookmark, or `X11Forwarding no` on the server, or you did not reconnect after enabling it | Enable the switch, set `X11Forwarding yes` + reload sshd, reconnect |
| X11 works with `ssh -X` but not with electerm | electerm cannot reach the local X server | Start the X server first; on Windows make sure it listens on TCP 6000 and is allowed through the firewall |
| `Can't open display: localhost:10.0` | electerm probed `/tmp/.X11-unix/X0-99` and `127.0.0.1:6000-6099` and none answered | Start/adjust the local X server (see OS notes above) |
| `Authorization required, but no authorization protocol specified` | Empty/wrong cookie, X server access control on | `xhost +localhost` (or `xhost +`) on Linux/macOS; **Disable access control** in XLaunch/Xming on Windows; XQuartz → Settings → Security → uncheck *Authenticate connections* |
| `xauth: command not found` in the log | `xauth` not in the `PATH` electerm was started with | Add it to `PATH` (macOS: `/opt/X11/bin`), or disable access control |
| macOS: XQuartz installed but `DISPLAY` still empty | LaunchAgent not picked up yet | Log out and log back in (or reboot) after installing XQuartz |
| X11 enabled but ignored | The bookmark uses **connection hopping** (jump hosts) | Not supported: electerm skips X11 forwarding when connection hopping is configured — connect to the final host directly |
| Window opens but is black / GL apps crash | OpenGL / GLX | VcXsrv: uncheck *Native OpenGL*; XQuartz: enable GLX in preferences |
| Nothing happens at all | — | Run electerm from a command line to watch the error log (see [Troubleshoot](https://github.com/electerm/electerm/wiki/Troubleshoot)) |

### Security notes

- X11 forwarding is "trusted" forwarding: a remote GUI app can read your keyboard, other X windows and clipboard. Only enable it for servers you trust.
- `xhost +` disables access control for the whole X session — prefer `xhost +localhost` and keep the X server bound to loopback.

---

## 中文

electerm **没有内置 X11 渲染器**，它只负责通过 SSH 通道**转发** X11 协议，真正的画面绘制由你本机运行的 X server 完成（Windows 上如 Xming / VcXsrv，macOS 上如 XQuartz，Linux 上如 X.org / XWayland）。因此使用远程图形界面程序前，必须先在**本机安装并启动**一个 X server。

### 工作原理

```
远程图形程序 → 远程 sshd → SSH X11 通道 → electerm → 本机 X server → 你的屏幕
```

- X11 转发**只支持 SSH 书签**（telnet / 串口 / RDP / VNC / 本地终端不支持）。
- 它是**每个书签独立**的选项，默认关闭。
- 所有 X11 数据都走 SSH 连接，因此是加密的。

### 前置条件

**本机**

- 连接之前先启动一个 X server（见下面各系统的软件列表）。

**远程服务器（`sshd_config`）**

```bash
X11Forwarding yes
X11UseLocalhost yes    # 默认值
```

远程服务器也需要安装 `xauth`（`apt install xauth` / `yum install xorg-x11-xauth`），否则 sshd 无法建立转发用的 DISPLAY。

### 开启步骤

1. 编辑（或新建）SSH 书签 → **设置（Settings）** 标签页 → 打开 **`x11`** 开关 → 保存。
2. 重新连接（x11 只在会话建立时生效，改动后需要重连）。
3. 在终端里确认远程拿到了显示号：

   ```bash
   echo $DISPLAY      # 应该输出类似 localhost:10.0
   ```

4. 运行图形程序，例如 `xclock`、`gedit`、`xeyes`、`nautilus`。

### 各系统的 X server 软件

#### Windows（系统不带 X server，必须自行安装）

| 软件 | 链接 | 免费 | 说明 |
| --- | --- | --- | --- |
| **VcXsrv**（推荐） | [sourceforge.net/projects/vcxsrv](https://sourceforge.net/projects/vcxsrv/) · [较新构建](https://github.com/marchaesen/vcxsrv/releases) | 是 | 用 **XLaunch** 启动：*Multiple windows* → *Start no client* → **勾选 "Disable access control"** → 完成。显示号保持 **0**（对应 TCP 6000 端口）。 |
| Xming | [straightrunning.com/XmingNotes](https://www.straightrunning.com/XmingNotes/) | 是（公开版最后更新于 2016 年）／付费更新版 | 轻量；启动时显示号设为 0 并关闭访问控制。 |
| GWSL | [opticos.github.io/gwsl](https://opticos.github.io/gwsl/) · [Microsoft Store](https://apps.microsoft.com/store/detail/gwsl/9NL6KD1H33V3) | 是 | VcXsrv + 图形化面板，同时方便 WSL 使用。 |
| X410 | [x410.dev](https://x410.dev/) | 付费（Microsoft Store） | HiDPI 与 WSL 集成最好，支持窗口 / 全屏 / 浮动桌面模式。 |
| MobaXterm（自带 X server） | [mobaxterm.mobatek.net](https://mobaxterm.mobatek.net/) | 是（Home 版） | 它的 X server 会在后台常驻，electerm 等其他 SSH 客户端也能用。 |
| Cygwin/X | [x.cygwin.com](https://x.cygwin.com/) | 是 | Cygwin 的 `xorg-server` 包，适合本来就用 Cygwin 的人。 |
| Xmanager（NetSarang） | [netsarang.com](https://www.netsarang.com/) | 付费 | 商业套件，含 X server 与 SSH 客户端。 |
| WSLg | Windows 11 / Windows 10 的 WSL 2 自带 | 是 | 只服务于 **WSL 2 内部**的图形程序，Windows 上的 electerm 连不到它。如果你在 **WSL 2 里运行 Linux 版 electerm**，WSLg 就是现成的本机 X server。 |

> Windows 注意事项：electerm 在这里用不了 unix socket，最终会走 TCP，所以 X server 必须监听 `127.0.0.1:6000`（显示号 0），并且**不能被 Windows 防火墙拦截**（VcXsrv 等需要允许公用网络访问）。Windows 上没有 `xauth`，electerm 只能发送空 cookie，所以必须勾选 "Disable access control"。

#### macOS

| 软件 | 链接 | 免费 | 说明 |
| --- | --- | --- | --- |
| **XQuartz** | [xquartz.org](https://www.xquartz.org/) | 是 | 唯一实用选择（2.8.6 需要 macOS 10.13+）。安装后**注销再登录**，GUI 应用的 `DISPLAY` 才会被正确设置。`xauth` 位于 `/opt/X11/bin`。 |
| X11.app（Apple，10.5–10.7） | — | — | 已废弃，不要使用。 |

> macOS 注意事项：从 Dock / Finder 启动 electerm 时，它的 `PATH` 通常不含 `/opt/X11/bin`，读不到 cookie，只能发送空 cookie。此时要么关闭访问控制（**XQuartz → 设置 → 安全性 → 取消勾选"Authenticate connections"**，或在 xterm 里执行 `xhost +`），要么在 `PATH` 含 `/opt/X11/bin` 的 shell 里启动 electerm。electerm 通过 `/tmp/.X11-unix/X0` 连接 XQuartz，因此不需要勾选"Allow connections from network clients"。

#### Linux

| 软件 | 链接 | 免费 | 说明 |
| --- | --- | --- | --- |
| **X.org**（X11 会话） | 发行版自带 | 是 | 无需安装。现代发行版默认 `-nolisten tcp`，只有 unix socket `/tmp/.X11-unix/X0` 可用 —— 这正好是 electerm 首先尝试的路径。 |
| **XWayland** | GNOME / KDE 的 Wayland 会话自带 | 是 | Wayland 会话下能否转发取决于 XWayland，可能需要先执行 `xhost +localhost`。 |
| Xephyr | 发行版包 `xserver-xephyr` | 是 | 嵌套式 X server，适合测试 / 隔离远程窗口。 |
| Xvfb | 发行版包 `xvfb` | 是 | 虚拟（不可见）X server，只用于自动化 / CI。 |

> Linux 注意事项：electerm 用 `xauth list :0` 取 cookie，如果你的会话不是 `:0`（比如 `:1`），cookie 会是空的，需要执行 `xhost +localhost` 或 `xhost +`。

#### 其他平台

- **Web / 移动端版本（electerm-web、iOS、Android、HarmonyOS）**：不支持 X11 转发 —— 这些环境没有可供连接的本机 X server，请使用桌面版。

### electerm 如何找到你的 X server（技术细节）

书签开启 `x11` 后，建立连接时 electerm 会：

1. 在**自己的进程环境**里执行 `echo $DISPLAY` 并保留结果。
2. 执行 `xauth list :0`，取其中的 `MIT-MAGIC-COOKIE-1` 作为 X11 cookie（硬编码为显示号 `:0`）。
3. 当远程端打开 X11 通道时，依次尝试：
   - 若 `$DISPLAY` 含 `/tmp` 则直接用它（`DISPLAY` 为空时用 `/tmp/.X11-unix/X0`），然后 `/tmp/.X11-unix/X1` … `X99`；
   - 再尝试 TCP `127.0.0.1:6000` … `6099`。
   第一个连上的 socket 会与通道对接。

由此产生几个要点：

- Windows 上那 100 次 unix socket 尝试必然失败，最终只能通过 TCP 6000+ 连上，所以**显示号必须是 0**。
- 如果 electerm 的 `PATH` 里没有 `xauth`，或本机显示号不是 `:0`，cookie 就是空的，此时 X server 会拒绝连接，除非关闭访问控制。

### 常见问题排查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 远程 shell 里 `echo $DISPLAY` 为空 | 书签的 `x11` 开关没开、服务器 `X11Forwarding no`、或开启后没有重连 | 打开开关、设置 `X11Forwarding yes` 并重载 sshd、重新连接 |
| `ssh -X` 可以但 electerm 不行 | electerm 连不上本机 X server | 先启动 X server；Windows 上确认监听 TCP 6000 且未被防火墙拦截 |
| `Can't open display: localhost:10.0` | `/tmp/.X11-unix/X0-99` 与 `127.0.0.1:6000-6099` 都没连上 | 按上面各系统的说明启动 / 调整 X server |
| `Authorization required, but no authorization protocol specified` | cookie 为空或不匹配，X server 开了访问控制 | Linux/macOS 执行 `xhost +localhost`（或 `xhost +`）；Windows 在 XLaunch/Xming 勾选 **Disable access control**；XQuartz → 设置 → 安全性 → 取消勾选"Authenticate connections" |
| 日志里出现 `xauth: command not found` | 启动 electerm 的环境里没有 `xauth` | 把 `xauth` 加入 `PATH`（macOS 为 `/opt/X11/bin`），或关闭访问控制 |
| macOS 装了 XQuartz 但 `DISPLAY` 仍为空 | LaunchAgent 尚未生效 | 安装 XQuartz 后注销再登录（或重启） |
| 开了 x11 却完全没生效 | 书签配置了**连接跳板（connection hopping）** | 暂不支持：配置了跳板时 electerm 会跳过 X11 转发，请直连目标主机 |
| 窗口能打开但全黑 / GL 程序崩溃 | OpenGL / GLX 问题 | VcXsrv 取消勾选 *Native OpenGL*；XQuartz 在偏好设置里启用 GLX |
| 完全没反应 | — | 从命令行启动 electerm 查看错误日志（见 [Troubleshoot](https://github.com/electerm/electerm/wiki/Troubleshoot)） |

### 安全提示

- X11 转发属于"受信任转发"：远程图形程序可以读取你的键盘输入、其他 X 窗口和剪贴板，只对信任的服务器开启。
- `xhost +` 会关闭整个 X 会话的访问控制，建议用 `xhost +localhost`，并让 X server 只监听本机回环地址。
