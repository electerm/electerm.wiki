# SSH Key: Content vs Path / SSH 密钥：内容还是路径

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

The private key field of an SSH bookmark can be filled two ways: with the key
**content** itself, or with the **path** of the file to read it from. Same for the
certificate field. Each field has one button per way, right under it.

| Button | What it does |
| --- | --- |
| **import from file** | Opens the file picker and pastes the file's **content** into the field |
| **select file path** | Shows the path input under the buttons and fills it with the file you pick |

The path input stays hidden until you click **select file path**, so a bookmark that
uses content never grows a second, empty row. A saved path is shown again — and stays
editable — the next time you open that bookmark.

### What electerm does with them

1. If the **content** field is not empty, that content is used. A path set next to it
   is **ignored** — no file is read, not even to check it.
2. If the content field is empty and a path is set, electerm reads that file **at
   connect time** and uses what is in it. Reading a file is the exact equivalent of
   pasting its content: the connection itself only ever sees key material.
3. If the file cannot be read, the connection stops with the real reason
   (`cannot read privateKey file /home/me/.ssh/id_rsa: ENOENT ...`) instead of a bare
   "All configured authentication methods failed".

So filling in both is allowed and never ambiguous: **content wins, the path is dead
weight until you clear the content.**

### Which one to use

|  | content | path |
| --- | --- | --- |
| stored in the bookmark | the whole key text | one line, the path |
| works on another machine | yes, the bookmark is self-contained | only where that file exists |
| travels with data sync | yes (bookmarks and profiles are synced) | only the path travels |
| key rotation | edit the bookmark | replace the file, nothing to edit |
| key never leaves `~/.ssh` | no — the text is in electerm's data | yes |
| shared bookmark, different OSes | yes | no, paths are per-platform |

Use **content** when the bookmark has to work anywhere: a new laptop, a synced
profile, a shared bookmark file. It is what the app has always done.

Use **path** when the key file is the single source of truth — a key with a
passphrase you unlock per machine, a key you rotate often, or one that should not be
copied into electerm's own data (the `bookmarks` and `profiles` tables are encrypted at
rest, and with data sync on they go to your sync repo).

Both are editable by hand, so you can also type a path without opening a dialog.

### Profiles

A profile holds the same fields, so a profile can carry a path just as well as
content. Bookmarks that authenticate with the profile take the profile's values,
which is the point: one key file per profile instead of per bookmark.

### Path details

- A leading `~` is expanded, so `~/.ssh/id_rsa` works. Anything else is handed to the
  OS as written. A relative path resolves against the app's process working directory,
  which you do not control — use absolute paths.
- The path is read on the machine running the session. In the desktop app that is your
  machine; in electerm-web it is the server's, so it is the server's filesystem that
  has to have the file.
- Reading happens at connect time, once per session. Replacing the file takes effect
  on the next connection, no restart.

### Certificates

The certificate field takes a path the same way (`~/.ssh/id_rsa-cert.pub`), with the
same rule: certificate content, when present, wins over `certificatePath`. See also
[SSH Certificate Authentication Guide for electerm](SSH-Certificate-Authentication-Guide-for-electerm).

### Command line

`-i, --private-key-path <path>` already opens a session with a key file, and keeps
working unchanged. There is no certificate equivalent on the command line.

### See also

- Bookmark form: **auth** tab → private key / certificate section
- Profile: **Settings → Profiles → ssh**
- Inline help: the `?` icon next to the two buttons opens this page

---

## 中文

SSH 书签的私钥字段有两种填法：直接填私钥**内容**，或者填要读取的**文件路径**。
证书字段同理。每个字段下面各有一个按钮对应一种填法。

| 按钮 | 作用 |
| --- | --- |
| **从文件导入** | 打开文件选择框，把文件**内容**粘进字段 |
| **选择文件路径** | 在按钮下方展开路径输入框，并填入你选中的文件路径 |

路径输入框在你点**选择文件路径**之前一直隐藏，所以用内容的书签不会多出一行空的
输入框。已经保存过的路径下次打开书签时会照常显示，也可以继续手动修改。

### electerm 实际怎么用这两个字段

1. **内容**字段非空时，就用内容。旁边那个路径被**忽略**——连读都不会去读一下。
2. 内容为空而填了路径时，electerm 会在**连接时**读取该文件，用读到的内容。读文件和
   把内容粘进去是等价的：握手过程中只传密钥材料，不传路径。
3. 文件读不到时，连接会带着真实原因失败
   （`cannot read privateKey file /home/me/.ssh/id_rsa: ENOENT ...`），而不是只丢一句
   "All configured authentication methods failed"。

也就是说两个都填也没有歧义：**内容优先，路径在你清掉内容之前只是一段死数据。**

### 该用哪一种

|  | 内容 | 路径 |
| --- | --- | --- |
| 存进书签的 | 整段私钥文本 | 一行路径 |
| 换台机器还能用 | 能，书签是自包含的 | 只有那台有该文件的机器能用 |
| 随数据同步走 | 会（书签和 Profile 都在同步范围内） | 只有路径会走 |
| 密钥轮换 | 改书签 | 换文件，书签不用动 |
| 私钥不离开 `~/.ssh` | 做不到，文本就在 electerm 数据里 | 可以 |
| 跨系统共享书签 | 可以 | 不行，路径是按平台写的 |

要"到处都能用"就用**内容**：新笔记本、同步过来的 Profile、分享出去的书签。这也是
electerm 一直以来的行为。

要让密钥文件本身是唯一真源，就用**路径**：需要每台机器各自解锁的口令密钥、经常轮换
的密钥，或者你不希望私钥被复制进 electerm 自己的数据里（`bookmarks`、`profiles`
两张表是落盘加密的，而且开了数据同步就会进你的同步仓库）。

两个字段都可以手填，所以不打开对话框、直接敲一个路径也可以。

### Profile

Profile 里有同样的字段，所以 Profile 一样可以只存路径。用该 Profile 认证的书签会取
Profile 里的值，这也是它的意义：一个 Profile 对应一个密钥文件，而不是每个书签一份。

### 路径相关的细节

- 开头的 `~` 会被展开，`~/.ssh/id_rsa` 可用。其余原样交给系统。相对路径是相对应用进程
  的工作目录解析的，这个目录你控制不了，请一律用绝对路径。
- 文件是在"跑会话的那台机器"上读的。桌面版就是你自己的机器；electerm-web 上是服务器
  的机器，也就是服务器那个文件系统里必须有这个文件。
- 读取发生在连接时，每个会话读一次。换掉文件下次连接即生效，不用重启。

### 证书

证书字段同样可以用路径（`~/.ssh/id_rsa-cert.pub`），规则一样：有证书内容时，
内容优先于 `certificatePath`。另见
[electerm SSH 证书认证指南](SSH-Certificate-Authentication-Guide-for-electerm)。

### 命令行

`-i, --private-key-path <path>` 一直就能用密钥文件开会话，行为不变。命令行没有证书
的对应参数。

### 相关链接

- 书签表单：**auth** 标签 → 私钥/证书区域
- Profile：**设置 → Profiles → ssh**
- 就地帮助：两个按钮旁边的 `?` 图标打开的正是本页
