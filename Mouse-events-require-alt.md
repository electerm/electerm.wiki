# Mouse Event Requires Alt Key / 鼠标事件需要按下 Alt 键

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

### The problem it solves

When a program inside the terminal asks for mouse reports (`ESC[?1000h`,
`ESC[?1006h`), xterm.js **turns local text selection off** — not merely deprioritises
it. A drag that would have started a selection is instead encoded as a mouse report
and pushed to the pty, so nothing survives mouseup.

That is the contract, not a bug. It is also why `tmux` with `set -g mouse on`,
`less`, `vim` with `set mouse=a` and `htop` all "lose" drag-selection.

**mouse event requires alt key** reverses the default: local selection always stays
enabled, and only the moments when you actually hold **Alt** are forwarded to the
program. The wheel is never gated.

- Set the global default under **Settings → Terminal → Mouse event requires alt key**.
- For the current tab, open **Session toolbar → ⋮ → Mouse event requires alt key**. The reset arrow beside the option makes this tab follow the global setting again.
- Default: **off**
- Since: **v5.5.66**

### When to turn it on

Use it when you want the wheel and the click for the program, but you also need to
copy out of what is on screen. That is exactly the tmux case: the wheel is how you
read history, and you still copy commands out of it.

Do not turn it on if you mostly click buttons inside full-screen TUIs — you will be
holding Alt for those, which is slower than the modifier-gesture other terminals use
(see the comparison below).

### What each gesture does

| Gesture | Setting off (default) | Setting on |
| --- | --- | --- |
| plain drag | sent to the app, **no** local selection | **selects locally**, survives mouseup |
| wheel | sent to the app | **still sent to the app**, no modifier needed |
| plain right click | uses the configured right-click action (menu, paste or pass through to the app) | local only — no report reaches the app |
| Alt+click | sent to the app | sent to the app |
| Alt+drag | sent to the app | sent to the app, **no** local selection |
| no app asking for mouse events | local selection | identical — the option is inert |

### The details that matter

**The wheel is not part of what Alt unlocks.** Clicks, drags and moves are gated;
the wheel report is forwarded either way, so `tmux` keeps paging history with the
same two fingers you already use.

**The Alt bit is stripped from click and drag reports.** The program receives an
unmodified report — you are choosing *when* the pointer belongs to the program, not
remapping anything. If a binding of yours relies on mouse modifier bits, it will
see them stripped; that is xterm's documented behaviour, not an electerm choice.

**One exception: the wheel keeps the real Alt bit.** Hold Alt while scrolling and
the wheel report carries it. Programs that treat Alt+wheel as a distinct gesture
will see the difference.

**The option is inert when no program wants mouse events.** electerm only consults
it while mouse mode is actually on, so a plain shell behaves exactly as before.

**Block (rectangular) selection is unavailable while a program holds the mouse.**
Alt+drag normally starts a block selection in xterm.js; with mouse mode on,
column select is off the table either way — and with this option on, Alt is
additionally reserved for forwarding. Use double/triple click plus Shift+arrow,
or the program's own copy mode.

**Alt+click no longer doubles as "move the shell prompt cursor".** xterm's
`altClickMovesCursor` only fires when a local selection actually started, so it
was never available while a program held the mouse; with this option on, Alt is
spent on forwarding instead.

**The cursor tells you who owns the pointer.** Hold Alt while mouse mode is on and
the caret becomes the standard arrow (`cursor: default`); release it and you are
selecting text again. The state resets when the window loses focus, so the arrow
never gets stuck if you alt-tab away with Alt held.

### It applies without reconnecting

This is one of a handful of terminal options pushed straight into the live xterm
instance instead of being fixed at boot. Toggle it in a running SSH session with
tmux already open and it takes effect immediately — no reconnect, no new tab, no
lost scrollback. The global preference can sync across machines. A toolbar override applies only to the current tab.

### How this compares to other terminals

Most terminals solve the same conflict with the **opposite polarity**: the program
owns the mouse, and a modifier takes the pointer back for selection.

| Terminal | Default owner | Modifier |
| --- | --- | --- |
| iTerm2 | the app | **Option** temporarily disables mouse reporting |
| kitty | the app | **Shift** selects even when the mouse is grabbed |
| WezTerm | the app | **Shift** bypasses mouse reporting (configurable to Alt/Ctrl) |
| xterm / GNOME Terminal / Konsole / Windows Terminal | the app | **Shift**+drag selects |
| electerm, with this option on | **you** | **Alt** hands the pointer over |

So Option/Alt is the established "give me my selection back" key elsewhere, and
this option deliberately uses it in the opposite direction: selection by default,
Alt to give the pointer up. It is an opt-in, because for most people the
established behaviour is the better trade.

### Other ways to get selection back

Before turning this on, try these — they cost nothing:

- Disable mouse reporting in the program: `:set mouse=` in vim, `set -g mouse off`
  in tmux, `-m` in less.
- Hold **Shift** while dragging. While mouse mode is on and this option is **off**,
  Shift+drag forces a local selection on Linux/Windows; on macOS xterm's
  `macOptionClickForcesSelection` is off by default, so nothing does.
- Use the program's own copy mechanism (tmux copy mode, `prefix + [`).

### See also

- Blog post: [Keep tmux Scrolling and Get Your Selection Back](https://electerm.org/blogs/mouse-events-require-alt/)
- Config key: `mouseEventsRequireAlt` in `src/app/common/config-default.js` (default `false`)
- The option is an official xterm.js option of the same name; electerm passes it through

---

## 中文

### 它解决什么问题

当终端里的程序申请鼠标报告（`ESC[?1000h`、`ESC[?1006h`）时，xterm.js 会**直接关掉**
本地文本选中——不是降级，而是不再由终端处理。本该开始选中的那次 mousedown 被编码成
鼠标报告推给了 pty，于是松手时没有任何东西需要保留。

这不是 bug，是约定。但也正是它让 `set -g mouse on` 的 tmux、开了 `set mouse=a` 的
`vim`、`less`、`htop` 全部"失去"了拖选复制。

**鼠标事件需要按下 Alt 键**把默认关系反过来：本地选中一直保持可用，只有你**按住
Alt** 的那一刻才转发给远端程序。滚轮永远不被门禁。

- 在 **设置 → 终端 → 鼠标事件需要按下 Alt 键** 中设置全局默认值。
- 要只修改当前标签页，请打开 **会话工具栏 → ⋮ → 鼠标事件需要按下 Alt 键**。点击选项旁的重置箭头，即可恢复跟随全局设置。
- 默认：**关闭**
- 起始版本：**v5.5.66**

### 什么时候该打开

当你既要滚轮和点击留给程序，又要从屏幕上复制内容时。典型就是 tmux：滚轮是你读历史的
方式，你同时还要从回滚区里复制命令。

如果你的主要操作是点全屏 TUI 里的按钮，就别打开——那些操作都得按住 Alt，比其他终端
用的修饰键手势更慢（见下面的对比）。

### 各手势的实际行为

| 手势 | 设置关闭（默认） | 设置打开 |
| --- | --- | --- |
| 普通拖拽 | 发给远端程序，**没有**本地选中 | **本地选中**，松手保留 |
| 滚轮 | 发给远端程序 | **依然发给远端程序**，不需要按修饰键 |
| 普通右键点击 | 按右键设置处理（打开菜单、粘贴或交给远端程序） | 本地处理——右键报告不再发给远端 |
| Alt+点击 | 发给远端程序 | 发给远端程序 |
| Alt+拖拽 | 发给远端程序 | 发给远端程序，**没有**本地选中 |
| 没有程序申请鼠标事件 | 本地选中 | 完全相同——这个选项是惰性的 |

### 值得在意的细节

**滚轮不属于 Alt 能解锁的范围。** 点击、拖拽、移动被门禁，滚轮报告无论如何都会转发，
所以 tmux 还是用你原本那两根手指翻历史。

**点击和拖拽的报告里 Alt 位会被剥掉。** 远端程序收到的是无修饰键的报告——你只是在决定
指针这一刻归谁，不是在重新映射什么。如果你有依赖鼠标修饰键位的绑定，它看到的位会被剥掉，
这是 xterm 的文档化行为，不是 electerm 的选择。

**一个例外：滚轮会保留真实的 Alt 位。** 按住 Alt 滚动时，滚轮报告里带着它。把 Alt+滚轮
当作独立手势的程序会看出这个差别。

**没有程序想要鼠标事件时，这个选项是惰性的。** electerm 只在鼠标模式真的开着时才去看它，
普通 shell 的行为一点不变。

**程序抓走鼠标时，矩形（块）选区不可用。** xterm.js 里 Alt+拖拽通常是块选；鼠标模式开着时
列选本来就没了，本选项打开后 Alt 还被额外保留给转发。这个状态下可以用双击/三击加
Shift+方向键，或者用程序自带的复制模式。

**Alt+点击也不再兼任"把 shell 光标移到点击处"。** 程序抓走鼠标时 xterm 的
`altClickMovesCursor` 本来就不会触发；本选项打开后，Alt+点击改为交给远端程序。

**光标会告诉你指针归谁。** 鼠标模式开着时按住 Alt，光标变成标准箭头（`cursor: default`）；
松开就回到选文字的状态。窗口失焦时这个状态会复位，所以按住 Alt 切走窗口也不会把箭头卡住。

### 不用重连就生效

这是少数几个被直接写进运行中终端实例的选项之一，而不是在启动时定死的。在跑着 tmux 的
SSH 会话里直接切换立刻生效——不用重连、不用开新标签、丢不了回滚区。全局设置可以同步到其他设备；工具栏中的临时设置只对当前标签页生效。

### 和其他终端的对比

多数终端解决同一个冲突时用的是**相反的极性**：程序拥有鼠标，修饰键把指针抢回给终端选中。

| 终端 | 默认归谁 | 修饰键 |
| --- | --- | --- |
| iTerm2 | 远端程序 | **Option** 临时关闭鼠标报告 |
| kitty | 远端程序 | **Shift** 在鼠标被抢时也能选中 |
| WezTerm | 远端程序 | **Shift** 绕过鼠标报告（可配成 Alt/Ctrl） |
| xterm / GNOME Terminal / Konsole / Windows Terminal | 远端程序 | **Shift**+拖拽 选中 |
| electerm 打开本选项 | **你** | **Alt** 把指针交出去 |

也就是说，Option/Alt 在别处是"把选区还给我"的成熟按键，而本选项刻意用它的反方向：
默认选中，按 Alt 交出指针。这是可选的，因为对多数人来说，业界既有的行为是更好的取舍。

### 拿回选中的其他办法

打开本选项之前，先试试这些——都是零成本的：

- 在程序里关掉鼠标报告：vim 里 `:set mouse=`，tmux 里 `set -g mouse off`，less 用 `-m`。
- **按住 Shift 拖拽**。鼠标模式开着且本选项**关闭**时，Linux/Windows 上 Shift+拖拽会强制
  本地选中；macOS 上 xterm 的 `macOptionClickForcesSelection` 默认关闭，所以没有可用的手势。
- 用程序自带的复制机制（tmux copy mode、`prefix + [`）。

### 相关链接

- 博客文章：[既保留 tmux 滚轮，又拿回拖选复制](https://electerm.org/blogs/mouse-events-require-alt/cn/)
- 配置键：`mouseEventsRequireAlt`，见 `src/app/common/config-default.js`（默认 `false`）
- 本选项是 xterm.js 的同名官方选项，electerm 只是透传