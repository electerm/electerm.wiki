# Quick Commands: Steps, Recording and Groups / 快速命令：步骤、录制与分组

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

A quick command is a small script you run in a terminal tab with one click: a
name, an ordered list of **steps**, and optionally a label and a shortcut. A
step can type text, press a key, wait for output, or ask you for a value — so
one button can carry a whole "log in, jump to the box, tail the log" sequence
instead of you typing it every time.

### Where it lives

| Where | What it does |
| --- | --- |
| `Q` button in the terminal footer | Opens the panel as a floating box over the terminal |
| Panel → pin icon | Keeps the box open while you work |
| Panel → move icon | Docks the panel into the right side panel, and back to the footer |
| Panel → pencil icon | Opens **Settings → Quick commands** |
| Right-click a quick command | **Execute** / **Run in terminals…** / **Edit** |
| Settings → Quick commands | Create, edit, delete, duplicate, reorder, import, export |

The panel only shows while a terminal tab is active, and it disappears when
the panel is docked into the right side panel — the `Q` button then opens and
closes that dock instead.

### The panel

| Control | What it does |
| --- | --- |
| Search box | Matches the name, and the text of every step (command, key, waited text, step name) |
| Labels dropdown | Shows only the quick commands carrying that label |
| **sort by frequency** | Orders by how often each command was run, most used first; the toggle is remembered |
| Tag icon (**group**) | Groups the list under label headings; each heading collapses, and that is remembered too |
| Red dot button | Starts recording (see [Recording](#recording)) |
| Pencil button | Jumps to the settings list |

Hover a quick command to see its steps, delay and shortcut. Drag a command by
its button to reorder it — dragging is off while the list is sorted by
frequency or grouped by label, because that order is not the stored one.

### A quick command, field by field

| Field | Meaning |
| --- | --- |
| name | What the button says, 60 characters max |
| steps | What runs, top to bottom |
| labels | Zero or more labels; one command can sit in several groups |
| shortcut | Optional key combination that runs the command in the active terminal |

**Settings → Quick commands** holds the same list with add, duplicate, delete,
drag-to-reorder, and JSON import/export. There is also an **AI** tab in the form
when AI is configured: describe what you want, and the generated name, steps and
labels are written into the manual form for you to check and save.

### Step types

Every row is one step: type, optional step name, the value, one option, and a
delay. The header row appears as soon as there is at least one step.

| Type | What it sends | Option column | Reach for it when |
| --- | --- | --- | --- |
| **command** | The text in the value cell, plus Enter unless you untick it | Enter checkbox | You would type a command and press Enter |
| **key** | One named key | Repeat ×1–100 | You need Ctrl+C, Tab, an arrow key, F5 |
| **wait for text** | Nothing — it only pauses the run | Timeout in seconds | The next step must not run before the shell prints something |
| **ask for input** | What you type into the dialog, plus Enter unless you untick it | Enter checkbox | A password, a hostname, a ticket number |

Add steps with the four `+` buttons under the list. Each row has insert-above,
insert-below and delete buttons, and a drag handle on the left; the `#` column
is the order the steps run in.

#### command

The text is sent as-is, so multi-line input is allowed — a command step can
paste a whole here-document. On Windows the line breaks are sent as `\n\r`.
Untick **Enter** when the next step should continue the same line, or when the
text is only part of an interactive answer.

`{{...}}` templates are expanded when the step is sent, not when it is saved
(see [Templates](#templates)).

#### key

The value is a key name: `Enter`, `Tab`, `Esc`, `Space`, `Backspace`, `Delete`,
`Insert`, `Up`, `Down`, `Left`, `Right`, `Home`, `End`, `PageUp`, `PageDown`,
`F1`–`F12`, or `Ctrl+A` … `Ctrl+Z`. Arrow keys and Home/End follow the tab's
cursor-key mode, so they work inside `vi` and `less` as well. `Repeat` sends the
key several times in a row, which is how you page through a `--More--` prompt.

A key name that is not in that list sends nothing. Typing `Ctrl+C` into a
**command** step sends the six characters `Ctrl+C`, not the key — use a key step.

#### wait for text

The run stops at this step until the tab prints the text, then continues.

- Matching is **plain text, case-insensitive**. It is not a regular expression —
  for regexp matching use a [trigger](#wait-step-or-trigger) instead.
- Colors and other escape sequences are stripped before matching, including the
  case where ssh splits one escape sequence across two chunks.
- Only output that arrives **after the previous step was sent** counts, so a wait
  never matches the prompt that was already on screen when you started.
- A match consumes the output up to its end: two wait steps in a row need two
  separate matches, not one line containing both texts.
- **Timeout** is in seconds, blank means 10, and `0` waits with no limit. When it
  runs out the run ends with `timed out waiting for "..." (name)` and the
  remaining steps are not sent.
- A wait step with an empty value is skipped, and the form refuses to save one.

#### ask for input

The value is the question shown in the dialog, or a description of the value you
want. The answer is typed into the terminal **at that step**, exactly as if you
had typed it: it is not stored in the quick command, and later steps cannot use
it. **hidden** (the eye button) turns the field into a password input; the eye
toggles it back so you can check what you typed.

- **Enter** decides whether Enter is sent after the answer. Untick it to answer a
  prompt that only wants a single keystroke, or to continue on the same line.
- Cancelling the dialog ends the run as cancelled: nothing after that step is
  sent.
- An empty answer is allowed — with Enter ticked it sends a bare Enter.

Running in several terminals at once, one dialog asks for all of them by
default, and **mirror input to all terminals** is ticked. Untick it and each
terminal gets its own dialog, shown one at a time in a short queue. Ticking it
again folds the pending questions back into one.

#### delay

The delay is in milliseconds and runs **before** the step. Blank means 100 ms,
`0` is allowed. Use it when a shell is slow to redraw: after a big `ls`, or
before typing into a prompt that appears a moment after the command.

### Running

| Action | Result |
| --- | --- |
| Click a quick command | Runs in the active tab |
| Right-click → **Run in terminals…** | Pick any number of tabs, then run the same steps in all of them |
| Right-click → **Execute** | Same as clicking |
| Footer chip → **stop** | Stops every quick command running in that tab |
| Right-click a running tab | Also offers **stop quick command** |

- Steps run one after another, each with its own delay, and the run is bound to
  the tab it started in: switching tabs does not move it, and closing the tab
  ends it.
- A run shows a chip in the footer only if it lasts longer than half a second,
  so one-shot commands do not flash the UI. The chip shows the name, the step
  progress `3/7`, the text being waited for or **ask for input**, and `+N` when
  more than one run is going in the same tab. Clicking stop stops all of them.
- Several runs can overlap in one tab; each keeps its own step position.
- **Stop quick command** is a shortcut in **Settings → Shortcuts**, unbound by
  default. Bind it if you stop long runs often.
- Setting a shortcut on a quick command itself makes it run in the active
  terminal without opening the panel. A quick command shortcut is checked before
  the built-in shortcuts, so it shadows one that uses the same keys — the
  shortcut editor warns when the keys are already taken.

### Recording

Recording turns what you type into steps, so you do not have to build a long
sequence by hand.

1. Open the panel and click the red dot. The floating box closes so it does not
   cover the terminal (a pinned box stays).
2. Work normally in that tab. Every chunk of input is captured: typed text,
   pasted text, keys.
3. Enter ends a **command** step. Typing a few characters and then pressing, say,
   Tab, saves them as a command step without Enter plus a key step. Consecutive
   identical keys become one key step with a repeat count. Backspace edits the
   text that has not been sent yet, and a Backspace after a sent command becomes
   a key step.
4. Escape sequences that are not a known key are dropped, so terminal replies
   such as cursor-position reports are not replayed.
5. The footer chip shows the live step count, and names the tab when you are
   recording in a tab other than the one on screen.
6. **Save** (check mark) opens the quick command form filled with the recorded
   steps and the label `recorded` — review them, give it a name, save. **×**
   discards the recording.

Everything you typed is kept, passwords included, and the steps are saved to
your data (and synced if sync is on). Check the steps before saving; electerm
warns you when recording starts for this reason. Recorded steps start with a
delay of `0`.

### Labels, groups and search

- A quick command can carry several labels and appears under each of them; a
  command with no label appears last, under **default**.
- Grouping is a toggle in the panel and is off by default. Headings sort by name,
  each one can be collapsed, and the collapsed set is remembered.
- Typing in the search box opens every heading, so a match is never hidden
  inside a collapsed group.
- The label dropdown filters to one label; it composes with the search box.
- The settings list groups the same way, so it reads like the panel.

### Templates

Inside a **command** step, `{{time}}`, `{{date}}` and `{{clipboard}}` are
replaced when the step is sent: epoch milliseconds, the local date, and the
current clipboard text. See
[Quick Command Templates](quick-command-templates) for the details.

### Older quick commands

Quick commands saved before steps existed hold one command string. They still
run: the string becomes a single command step, and the old **input only**
setting becomes an unticked **Enter** on that step. Nothing needs migrating by
hand — open one and it appears as an ordinary step row.

### Wait step or trigger?

Both watch terminal output, but they answer different questions.

|  | wait for text (step) | trigger (Settings → Triggers, Beta) |
| --- | --- | --- |
| Belongs to | One quick command run | The session, always on |
| Blocks the next step | Yes | No |
| Match | Plain text, case-insensitive | Text or regular expression, case switch |
| Action | Nothing, it only gates the run | Send text, or notify only |
| Repeats | Once per step | Every match, every match with a cooldown, or once per session |
| Timeout | Yes | No |
| Set up | Inside the command | A rule, applied to terminals |

Use a **wait step** when the sequence is scripted and you only run it on
demand. Use a **trigger** when the same reaction should happen every time the
text shows up, in every session, without anyone clicking anything.

### Troubleshooting

- **A wait step timed out even though the text is on screen.** The text was
  printed before the previous step was sent, so it does not count. Add a delay to
  the step before the wait, or wait for a later marker such as the prompt.
- **The wait matched too early.** It matches the first occurrence after the last
  sent step, so keep the waited text specific (`Password:`, not `Pass`).
- **Steps arrive faster than the shell can take them.** Raise the delay on the
  following step to 300–500 ms.
- **A command step did nothing useful.** Check that it is a `command` step and
  not a `key` step, and that Enter is ticked.
- **The prompt dialog did not show up.** It is rendered above the app, so check
  the window you are in; a dialog per terminal also queues, one at a time.
- **Two clicks ran it twice.** They don't: the run call is debounced. But two
  different commands can run at the same time in one tab, and the chip shows the
  latest with `+N`.

### See also

- [Quick Command Templates](quick-command-templates)
- **Settings → Shortcuts** for `stop quick command` and per-command shortcuts
- **Settings → Triggers** for always-on output matching
- The `?` next to **steps** in the quick command form opens this page

---

## 中文

快速命令就是"点一下就在当前终端里跑一小段脚本"：一个名字、一串有序的**步骤**，
可选标签和快捷键。一个步骤可以输入文本、按键、等待输出，或者弹框问你一个值，
所以一个按钮就能跑完"登录 → 跳板 → 看日志"这类操作，不用每次手打。

### 入口在哪

| 位置 | 作用 |
| --- | --- |
| 终端底部的 `Q` 按钮 | 打开悬浮在终端上方的快速命令面板 |
| 面板上的图钉图标 | 让面板一直开着 |
| 面板上的移动图标 | 把面板停靠到右侧面板，也可以移回底部 |
| 面板上的铅笔图标 | 打开**设置 → 快速命令** |
| 右键一个快速命令 | **执行** / **在终端中运行…** / **编辑** |
| 设置 → 快速命令 | 新建、编辑、删除、复制、拖动排序、导入导出 |

面板只在终端标签处于激活状态时出现；面板停靠到右侧之后，`Q` 按钮改成开关那个
侧边栏，不再弹出悬浮框。

### 面板上的控件

| 控件 | 作用 |
| --- | --- |
| 搜索框 | 匹配名称，也匹配每一步的内容（命令、按键、等待的文本、步骤名） |
| 标签下拉框 | 只看带某个标签的命令 |
| **按频率排序** | 按运行次数从多到少排；这个开关会被记住 |
| 标签图标（**分组**） | 按标签分组显示，每组可以折叠，折叠状态也会被记住 |
| 红点按钮 | 开始录制（见[录制](#录制)） |
| 铅笔按钮 | 跳到设置里的列表 |

鼠标悬停能看到该命令的步骤、延迟和快捷键。按住命令按钮拖动可以排序——按频率
排序或按标签分组时拖不动，因为那时显示的并不是存储顺序。

### 一个快速命令由什么组成

| 字段 | 含义 |
| --- | --- |
| 名称 | 按钮上显示的字，最多 60 字符 |
| 步骤 | 从上到下依次执行的内容 |
| 标签 | 0 个或多个；一个命令可以同时出现在几个分组里 |
| 快捷键 | 可选，在当前终端里直接触发该命令 |

**设置 → 快速命令**里是同一份列表，可以新建、复制、删除、拖动排序，也可以导入导出
JSON。配好 AI 之后，表单里还有一个 **AI** 标签页：描述你想要什么，生成的名称、步骤
和标签会写回手动表单，你确认后再保存。

### 步骤类型

每一行就是一个步骤：类型、可选的步骤名、值、一个选项、一个延迟。只要有至少一个
步骤，列表上方就会出现表头。

| 类型 | 发送什么 | 选项列 | 什么时候用 |
| --- | --- | --- | --- |
| **命令** | 值里的文本，加不加 Enter 看你勾不勾 | Enter 勾选框 | 相当于你手打一条命令并回车 |
| **按键** | 一个具名按键 | 重复 ×1–100 | 需要 Ctrl+C、Tab、方向键、F5 |
| **等待文本** | 什么都不发，只是让流程暂停 | 超时秒数 | 必须等 shell 打印出某段文字才能走下一步 |
| **请求输入** | 你在弹框里输入的内容，加不加 Enter 看你勾不勾 | Enter 勾选框 | 密码、主机名、工单号 |

用列表下方的四个 `+` 按钮添加步骤。每行左侧有拖动柄，右侧有"在上方插入""在下方
插入""删除"，`#` 那一列就是执行顺序。

#### 命令

文本原样发送，所以支持多行——一个命令步骤可以粘一整个 here-document。Windows 上
换行会按 `\n\r` 发送。下一步要接着同一行写、或者这段文本只是交互回答的一部分时，
把 **Enter** 去掉。

`{{...}}` 模板是在**发送时**展开的，不是保存时（见[模板](#模板)）。

#### 按键

值是按键名：`Enter`、`Tab`、`Esc`、`Space`、`Backspace`、`Delete`、`Insert`、
`Up`、`Down`、`Left`、`Right`、`Home`、`End`、`PageUp`、`PageDown`、
`F1`–`F12`，以及 `Ctrl+A` … `Ctrl+Z`。方向键和 Home/End 会跟随该终端的
光标键模式，所以在 `vi`、`less` 里也对。**重复**会把同一个键连发多次，翻
`--More--` 这类分页就靠它。

不在列表里的键名什么都不发。把 `Ctrl+C` 写进**命令**步骤，发出去的是这六个字符，
不是按键——要用**按键**步骤。

#### 等待文本

流程停在这一步，直到该终端打印出这段文字才继续。

- 匹配是**纯文本、忽略大小写**，不是正则——要正则请用[触发器](#等待文本还是触发器)。
- 匹配前会去掉颜色等转义序列，包括 ssh 把一整个转义序列拆成两个数据块发过来的情况。
- 只有**上一步发送之后**到达的输出才算，所以等待永远不会匹配到开跑前就已经在屏幕上的
  提示符。
- 一次匹配会消耗到匹配结尾为止的输出：连着两个等待步骤，需要两次独立的匹配，而不是
  一行里同时出现两段文字。
- **超时**单位是秒，留空等于 10，`0` 表示一直等。超时后这次运行以
  `等待超时 "..."（名称）` 结束，剩下的步骤不再发送。
- 值为空的等待步骤会被跳过，表单也不允许保存这样的步骤。

#### 请求输入

值是弹框里显示的问题，或者对你要填的值的说明。答案会**在这一步**直接输入到终端，
跟你自己手打一样：不会存进快速命令，后面的步骤也用不到它。**隐藏**（眼睛按钮）把
输入框变成密码框，再点一次可以看清自己输了什么。

- **Enter** 决定答案之后要不要回车。只想要一个按键、或者要接着同一行继续时，把
  Enter 去掉。
- 取消弹框会以"已取消"结束这次运行，这一步之后的步骤都不再发送。
- 允许空答案——勾着 Enter 时就发一个纯回车。

同时在多个终端里运行时，默认只弹一个框，对所有终端生效，并勾着
**将输入镜像到所有终端**。去掉勾，每个终端各弹一个框，按顺序一个一个问。再勾回去，
待回答的问题会重新合并成一个。

#### 延迟

延迟单位是毫秒，在步骤**之前**等待。留空等于 100 ms，可以填 `0`。shell 重绘慢的
时候用它：一大串 `ls` 之后，或者命令发出后提示符要等一会儿才出现的时候。

### 运行

| 操作 | 结果 |
| --- | --- |
| 单击一个快速命令 | 在当前标签里运行 |
| 右键 → **在终端中运行…** | 挑任意多个标签，同一套步骤在每个标签里各跑一遍 |
| 右键 → **执行** | 跟单击一样 |
| 底部状态条 → **停止** | 停掉该标签里所有正在跑的快速命令 |
| 右键正在运行的标签 | 也会有**停止快速命令** |

- 步骤按顺序执行，每一步先等自己的延迟。运行绑定在发起它的标签上：切标签不会跟过去，
  关掉标签就结束。
- 只有运行超过半秒才在底部显示状态条，所以瞬间跑完的命令不会闪一下。状态条上显示
  名称、步骤进度 `3/7`、正在等待的文本或**请求输入**，同一标签里有多个运行时显示
  `+N`。点停止会把它们全停掉。
- 同一个标签里可以同时跑多个运行，各自记各自的步骤位置。
- **停止快速命令**在**设置 → 快捷键**里，默认没有绑定。经常需要中断长流程就绑一个。
- 给快速命令本身设了快捷键，就能不打开面板、直接在当前终端里触发。快速命令的快捷键
  先于内置快捷键匹配，所以会盖掉用同一组键的内置项——快捷键编辑器在键已被占用时会提示。

### 录制

录制把你实际敲的东西变成步骤，省得手工拼一长串。

1. 打开面板，点红点。悬浮框会自动收起，免得挡住终端（钉住的面板不收）。
2. 在那个标签里正常操作。每一次输入都会被记下来：手打的文本、粘贴的文本、按键。
3. 回车结束一个**命令**步骤。打几个字符再按 Tab 之类的键，会存成"不带回车的命令步骤
   + 一个按键步骤"。连续按同一个键会合并成一个带重复次数的按键步骤。Backspace 编辑
   还没发出去的文本；已经发过命令之后再按 Backspace，就是一个按键步骤。
4. 认不出来的转义序列会被丢弃，所以光标位置报告之类终端自己发的回复不会被回放。
5. 底部状态条实时显示步骤数；在别的标签里录制时会标出是哪个标签。
6. **保存**（对勾）会打开快速命令表单，步骤已填好，标签是 `recorded`——检查一遍、
   起个名字再保存。**×** 丢弃这次录制。

你输入的所有内容都会被记录，包括密码，而且会存进你的数据（开了同步还会同步走）。
保存前检查步骤，electerm 在开始录制时专门提醒过这一点。录制出来的步骤延迟都是 `0`。

### 标签、分组与搜索

- 一个快速命令可以有多个标签，每个标签分组里都会出现；没有标签的排在最后，归在
  **默认**里。
- 分组是面板上的开关，默认关闭。分组标题按名称排序，可以逐个折叠，折叠状态会被记住。
- 搜索框里有内容时所有分组都会展开，命中项不会被折叠藏起来。
- 标签下拉框只筛一个标签，可以和搜索框叠加使用。
- 设置里的列表也按同样的方式分组，两边看起来一致。

### 模板

在**命令**步骤里，`{{time}}`、`{{date}}`、`{{clipboard}}` 会在发送时替换成
时间戳毫秒数、本地日期、当前剪贴板文本。细节见
[快速命令模板](quick-command-templates)。

### 老版本的快速命令

在"步骤"出现之前保存的快速命令只有一条命令字符串。它们照常能跑：字符串变成一个
命令步骤，原来的**仅输入**变成这一步不勾 **Enter**。不需要手动迁移——打开就是普通
的步骤行。

### 等待文本还是触发器

两者都盯着终端输出，但回答的是不同的问题。

|  | 等待文本（步骤） | 触发器（设置 → 触发器，Beta） |
| --- | --- | --- |
| 属于 | 某一次快速命令运行 | 整个会话，一直生效 |
| 阻塞后续 | 会 | 不会 |
| 匹配方式 | 纯文本、忽略大小写 | 文本或正则，可选大小写 |
| 动作 | 什么都不做，只控制流程 | 发送文本，或者只通知 |
| 重复 | 每个步骤一次 | 每次匹配、带冷却的每次匹配、或每会话一次 |
| 超时 | 有 | 没有 |
| 配置位置 | 命令内部 | 一条规则，作用于终端 |

流程是写死的、只在你要的时候跑一次，就用**等待步骤**；同一段文字每次出现都该有同样
的反应、每个会话都要、而且不需要任何人点任何东西，就用**触发器**。

### 常见问题

- **文字明明在屏幕上，等待还是超时了。** 那段文字是在上一步发送之前打印的，不算。
  给等待前面那一步加个延迟，或者改成等更靠后的标记（比如提示符）。
- **等待匹配得太早。** 它匹配的是上一步发送之后的第一次出现，所以等待文本要写具体
  （写 `Password:`，别写 `Pass`）。
- **步骤发得太快，shell 跟不上。** 把后面那一步的延迟调到 300–500 ms。
- **命令步骤没起作用。** 确认它是**命令**类型而不是**按键**类型，并且勾了 Enter。
- **弹框没出现。** 它渲染在应用最上层，先确认你看的是哪个窗口；每个终端各问一次时
  是排队一个一个来的。
- **点两下会不会跑两次？** 不会，运行调用做了防抖。但同一个标签里跑两个不同的命令是
  可以的，状态条显示最新的那个并带上 `+N`。

### 相关链接

- [快速命令模板](quick-command-templates)
- **设置 → 快捷键**：`停止快速命令` 和每条命令自己的快捷键
- **设置 → 触发器**：常驻的输出匹配
- 快速命令表单里 **steps** 旁边的 `?` 打开的就是本页
