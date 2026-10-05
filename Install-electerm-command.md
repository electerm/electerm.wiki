# Install electerm command / 安装 electerm 命令

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

### What it does

Adds an `electerm` command to your `PATH`, so you can start electerm from any terminal instead of hunting for the app icon:

```sh
electerm                      # just open the app
electerm user@example.com     # open the app and connect
```

### Where to find it

**Settings** (the gear icon) → **Common** → **electerm Command**.

The row shows a status tag:

| Tag | Meaning |
|---|---|
| **Installed** | The command exists and points at this app. |
| **Outdated** | A command exists but points somewhere else — usually because you moved or reinstalled electerm. Click **Install** again to repoint it. |
| **Not installed** | Nothing is there yet. |
| **Blocked** | Something already occupies that path and electerm did not create it. Electerm will not touch it. Remove it yourself first if you want the command. |

The row also shows which directory it uses, and warns you if that directory is not on your `PATH`.

### What it actually creates

| Platform | What is created | Where |
|---|---|---|
| macOS | a small **wrapper script** — deliberately *not* a symlink, see below | the first writable of `/usr/local/bin`, `/opt/homebrew/bin`, `~/.local/bin`, `~/bin` |
| Linux | a **symlink** named `electerm` | the first writable of `/usr/local/bin`, `~/.local/bin`, `~/bin` |
| Linux (AppImage) | a symlink to the **`.AppImage` file you launched**, not to the temporary mount it runs from | as above |
| Windows | **no file is created** — the folder containing `electerm.exe` is appended to your *user* `PATH` (`HKCU\Environment`) | — |

If none of those directories exists and is writable, electerm creates `~/.local/bin`.

Installation is idempotent and safe to repeat. Reinstalling rewrites the entry atomically, so there is never a moment where the command does not exist. electerm only ever replaces an entry it created itself.

### Why macOS gets a script instead of a symlink

This is worth knowing, because a symlink is the obvious thing to try and it **breaks the app**.

Electron works out where its Helper processes live from the path of its own executable: it takes the executable path and walks up two levels looking for a `.app` bundle. On macOS, `_NSGetExecutablePath()` returns a symlink *unresolved* — unlike Linux, where `/proc/self/exe` is resolved by the kernel. So a symlink at `/opt/homebrew/bin/electerm` makes Electron look for `/opt/Contents/Frameworks/...`, fail to find the Helper apps, and abort:

```
FATAL:electron/shell/app/electron_main_delegate_mac.mm:66] Unable to find helper app
```

A wrapper script that `exec`s the real binary keeps the executable inside the bundle, so the lookup succeeds. This is the same shape VS Code ships (`/usr/local/bin/code` is a script, not a symlink).

The wrapper also clears `ELECTRON_RUN_AS_NODE`, because terminals started from inside another Electron app (an IDE's integrated terminal) export it, and an Electron binary that sees that variable starts a Node runtime instead of the app.

### Removing it

Click **Uninstall** in the same row. It removes only the entry electerm created. On Windows it removes the folder from your user `PATH`.

### Notes

- Desktop app only. The web version has no such setting.
- Only a **packaged** build can install the command. Running from source shows an explanation instead of buttons, because `process.execPath` is then the Electron binary rather than electerm — installing from there would point your `electerm` command at bare Electron.
- On Windows, terminals that are already open keep the old `PATH` until you open a new one. Electerm broadcasts the environment change, but not every shell picks it up.
- On Linux, distribution packages (deb/rpm/snap) often install their own `electerm` launcher. If one is already present the row shows **Blocked**; that is expected — use the launcher your package manager installed.

### Doing it manually

Useful if you want a system-wide command, or prefer to manage it yourself. The settings button writes exactly this.

**macOS** — the wrapper, at whatever path you choose:

```sh
sudo tee /usr/local/bin/electerm >/dev/null <<'EOF'
#!/bin/sh
# electerm command wrapper
unset ELECTRON_RUN_AS_NODE
exec "/Applications/electerm.app/Contents/MacOS/electerm" "$@"
EOF
sudo chmod 755 /usr/local/bin/electerm
```

Do **not** replace this with a symlink — see "Why macOS gets a script" above.

**Linux**:

```sh
ln -sf /opt/electerm/electerm ~/.local/bin/electerm
```

**Windows** (PowerShell), using `[Environment]` rather than `setx`, which truncates `PATH` at 1024 characters and expands `%VAR%` references:

```powershell
$d = "$env:LOCALAPPDATA\Programs\electerm"
$cur = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$cur;$d", "User")
```

## 中文

### 功能说明

把一个 `electerm` 命令加入 `PATH`，这样你就可以在任意终端里启动 electerm，而不用去找应用图标：

```sh
electerm                      # 直接打开应用
electerm user@example.com     # 打开应用并连接
```

### 在哪里找到它

**设置**（齿轮图标）→ **通用** → **electerm Command**。

这一行会显示一个状态标签：

| 标签 | 含义 |
|---|---|
| **Installed** | 命令已存在，并指向当前应用。 |
| **Outdated** | 命令存在，但指向别处 —— 通常是因为你移动或重装了 electerm。再次点击 **Install** 即可重新指向。 |
| **Not installed** | 该路径下还没有任何东西。 |
| **Blocked** | 该路径已被占用，且不是 electerm 创建的。electerm 不会动它。如果你想使用该命令，请先自行移除。 |

这一行还会显示它使用的目录，并在该目录不在 `PATH` 中时给出提示。

### 它实际创建了什么

| 平台 | 创建什么 | 位置 |
|---|---|---|
| macOS | 一个很小的**包装脚本** —— 刻意*不用*符号链接，原因见下 | `/usr/local/bin`、`/opt/homebrew/bin`、`~/.local/bin`、`~/bin` 中第一个可写的 |
| Linux | 名为 `electerm` 的**符号链接** | `/usr/local/bin`、`~/.local/bin`、`~/bin` 中第一个可写的 |
| Linux（AppImage） | 指向**你启动的那个 `.AppImage` 文件**的符号链接，而不是它运行时所在的临时挂载点 | 同上 |
| Windows | **不创建文件** —— 把包含 `electerm.exe` 的目录追加到你的*用户* `PATH`（`HKCU\Environment`） | —— |

如果这些目录都不存在或不可写，electerm 会创建 `~/.local/bin`。

安装是幂等的，可以安全地重复执行。重新安装会以原子方式重写该条目，因此不会出现命令短暂消失的时刻。electerm 只会替换它自己创建的条目。

### 为什么 macOS 用脚本而不是符号链接

这一点值得了解，因为符号链接是最容易想到的做法，而它**会让应用崩溃**。

Electron 通过自身可执行文件的路径来推断 Helper 进程的位置：它取可执行文件路径并向上查找两级，寻找 `.app` bundle。在 macOS 上，`_NSGetExecutablePath()` 返回的符号链接**不会被解析** —— 这与 Linux 不同，Linux 的 `/proc/self/exe` 由内核解析。因此在 `/opt/homebrew/bin/electerm` 放一个符号链接，会让 Electron 去查找 `/opt/Contents/Frameworks/...`，找不到 Helper 应用，然后中止：

```
FATAL:electron/shell/app/electron_main_delegate_mac.mm:66] Unable to find helper app
```

一个 `exec` 真实二进制文件的包装脚本能让可执行文件保持在 bundle 内部，查找即可成功。VS Code 用的也是同样的形式（`/usr/local/bin/code` 是脚本，不是符号链接）。

包装脚本还会清除 `ELECTRON_RUN_AS_NODE`，因为从其他 Electron 应用（例如 IDE 的集成终端）里启动的终端会导出这个变量，而看到该变量的 Electron 二进制会启动 Node 运行时而不是应用本身。

### 移除它

在同一行点击 **Uninstall**。它只会移除 electerm 创建的条目。在 Windows 上，它会把该目录从用户 `PATH` 中移除。

### 注意事项

- 仅限桌面版。网页版没有这个设置。
- 只有**打包版本**才能安装该命令。从源码运行时，这里会显示一段说明而不是按钮，因为此时 `process.execPath` 是 Electron 二进制而不是 electerm —— 从那里安装会让你的 `electerm` 命令指向裸 Electron。
- 在 Windows 上，已经打开的终端会保留旧的 `PATH`，直到你新开一个终端。electerm 会广播环境变更，但并非所有 shell 都会响应。
- 在 Linux 上，发行版包（deb/rpm/snap）通常会自带 `electerm` 启动器。如果已经存在，这一行会显示 **Blocked**，这是预期行为 —— 请使用你的包管理器安装的启动器。

### 手动操作

如果你想安装到系统级，或者偏好自己管理，可以参考下面的做法。设置里的按钮写的就是这些内容。

**macOS** —— 包装脚本，路径随意：

```sh
sudo tee /usr/local/bin/electerm >/dev/null <<'EOF'
#!/bin/sh
# electerm command wrapper
unset ELECTRON_RUN_AS_NODE
exec "/Applications/electerm.app/Contents/MacOS/electerm" "$@"
EOF
sudo chmod 755 /usr/local/bin/electerm
```

**不要**把它换成符号链接 —— 原因见上面「为什么 macOS 用脚本而不是符号链接」。

**Linux**：

```sh
ln -sf /opt/electerm/electerm ~/.local/bin/electerm
```

**Windows**（PowerShell），使用 `[Environment]` 而不是 `setx` —— `setx` 会在 1024 字符处截断 `PATH`，并展开 `%VAR%` 引用：

```powershell
$d = "$env:LOCALAPPDATA\Programs\electerm"
$cur = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$cur;$d", "User")
```
