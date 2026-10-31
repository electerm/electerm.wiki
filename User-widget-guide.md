# User widget guide

[English](#english) | [中文](#中文)

---

## English

A **user widget** is an ordinary folder with a `package.json` that electerm loads from its data
directory. No rebuild, no app patch, no npm publish: drop the folder in, import it from
**Settings → Widgets**, and it shows up in the same list as the built-in widgets. Delete the folder
and it is gone.

This page is the reference. Working examples live in
**[electerm/electerm-widget-examples](https://github.com/electerm/electerm-widget-examples)**.

> **Availability**: user widgets shipped in electerm v5.6.10; importing a widget straight from a git
> repository needs **v5.8.0** or newer. Older builds can still import a folder you already have.

### 1. Two kinds of widget

| | Built-in widget | User widget |
| --- | --- | --- |
| Ships with | the app | you |
| Code lives in | `src/app/widgets/widget-<id>.js` | `<data dir>/widgets/<id>/` |
| Adding one needs | a rebuild and a release | a folder copy |
| Metadata source | the `widgetInfo` export | `package.json` |
| Can be deleted from the list | no | yes |

Both kinds share the same runtime: `widgetRun(config, ctx)` in the main process, the same panel, the
same instance log. A user widget is not a second-class thing — it just does not live inside the app
bundle.

The data directory is the one electerm already uses (`~/.config/electerm` on Linux,
`~/Library/Application Support/electerm` on macOS, `%APPDATA%/electerm` on Windows unless `DATA_PATH`
overrides it). Widgets sit in a `widgets/` subfolder.

### 2. Import, update, remove

The import button sits on its own row above the search box (the `?` icon next to it opens this page).
It takes either a **repository** or a **folder**.

#### From a repository

Paste what you would paste into a browser:

| You paste | What is installed |
| --- | --- |
| `owner/repo` | GitHub, default branch |
| `https://github.com/owner/repo` | the repository page |
| `https://github.com/owner/repo/tree/main/widgets/foo` | the folder `widgets/foo` of that ref |
| `owner/repo#dev` | another branch or tag |
| `owner/repo/sub/folder` | a folder path after the repository name |
| `https://atomgit.com/owner/repo` | AtomGit |

`owner/repo` without a host is GitHub. Other hosts have to be a full link — one of `github.com` and
`atomgit.com`, nothing else.

How the download works, because it explains the failure messages:

- **github.com** serves an anonymous source archive from `codeload`, so a widget is one request.
- **atomgit.com** has no anonymous archive endpoint, so its contents API is walked file by file, three
  at a time, with caps of **800 files / 32MB** and one retry on 429/5xx. A pasted link to a huge
  repository stops with a message instead of filling the temp folder.
- **The manifest picks the folder, not the name.** The repository is scanned at most three levels deep
  for a `package.json` with an `electerm` object; the shallowest match wins. A repository holding two
  widgets is refused, and the message lists both paths — paste the folder link instead.
- **It is still a copy.** Download to a temp folder, validate, copy into `<data dir>/widgets/<id>/`,
  delete the temp folder. The overwrite prompt is the same as for a folder, and confirming re-downloads,
  which is also how you pick up a newer version.

**There is no `npm install` anywhere in that flow.** A widget that needs a dependency must ship it in
`node_modules/` in the repository — that is why the example widgets commit theirs. A repository without
it installs fine and then fails at load with `Cannot find module '<name>'`.

#### From a folder

Pick any folder that contains a `package.json`; electerm copies the whole folder (including
`node_modules`) into `<data dir>/widgets/<id>/`.

Either way, copy and not link:

- editing your source folder afterwards does **not** change the installed widget — re-import and
  confirm the overwrite
- a `.git` directory is the only thing skipped during the copy
- the id is taken from `electerm.id`, or `package.json` `name`, or the folder name, then lowercased
  and stripped to `[a-z0-9-]`

**Validate before copying** — a folder that cannot load (missing entry, id/folder mismatch, broken
JSON) is rejected with a message instead of landing in the widgets directory as a permanent error.

**Remove** — hover a user widget in the list, click the ✕, confirm. Running instances of that widget
are stopped first, then the folder is deleted, including any state the widget wrote next to `main.js`.

### 3. Folder layout

```
<data dir>/widgets/passbolt-search/
  package.json      manifest: metadata + form definition (read, never executed)
  main.js           main-process entry: widgetInfo-ish exports + widgetRun
  node_modules/     optional, vendored dependencies (copied on import)
  ui/               optional, only for own-UI widgets
    index.html
    app.js
    style.css
  README.md         optional, for humans
```

`main` in `package.json` points at the entry (default `index.js`). Every path in the manifest is
resolved inside the widget folder; `../..` is rejected.

### 4. Manifest reference

```json
{
  "name": "rename-files",
  "version": "1.0.0",
  "main": "main.js",
  "electerm": {
    "id": "rename-files",
    "name": "File Renamer",
    "description": "Batch rename files in a folder. Nothing is touched until you confirm the preview.",
    "version": "1.0.0",
    "author": "",
    "homepage": "",
    "type": "frontend",
    "ui": "ui/index.html",
    "action": "run",
    "submitLabel": "Preview",
    "persist": true,
    "singleInstance": false,
    "configs": []
  }
}
```

| Key | Required | Meaning |
| --- | --- | --- |
| `main` | no | Main-process entry, default `index.js`. Must stay inside the folder |
| `electerm.id` | no | Widget id, **must equal the installed folder name**. `^[a-z0-9-]+$` |
| `electerm.name` | no | Title in the list (falls back to `displayName`, `name`, then the id) |
| `electerm.description` | no | Shown under the title in the panel |
| `electerm.version` | no | Shown next to the title; display only |
| `electerm.author` / `homepage` | no | Display only |
| `electerm.type` | no | `once`, `instance` or `frontend`. Defaults to `frontend` when `ui` is set, `instance` otherwise |
| `electerm.ui` | no | HTML entry for an own-UI widget, relative to the folder. Setting it turns the widget into `frontend` unless `type` says otherwise |
| `electerm.configs` | no | Form definition for config mode (see §5) |
| `electerm.action` | no | Export called on submit, default `run` |
| `electerm.submitLabel` | no | Submit button text, default the app's `Submit` |
| `electerm.persist` | no | Remember non-password values between visits |
| `electerm.singleInstance` | no | Refuse a second running instance of an `instance` widget |

Listing never executes widget code: metadata comes from `package.json` alone, so a broken widget is
shown with a warning instead of taking the list down.

### 5. Config mode — let electerm draw the form

The cheapest shape, and the one to reach for first. No HTML, no CSS, no bridge: the panel is
generated from `electerm.configs`, and submitting calls one function in the main process.

```js
// main.js
module.exports = {
  async run (config) {
    return {
      message: `Scanned ${config.folder}`,
      messageType: 'success',
      details: [
        { label: 'Folder', value: config.folder, copy: true }
      ],
      table: {
        columns: [{ key: 'name', title: 'Name' }, { key: 'size', title: 'Size' }],
        rows: [{ name: 'a.txt', size: '1 KB' }],
        rowButtons: [{ label: 'Details', action: 'details' }]
      }
    }
  },
  async details (row, config) {
    return { message: row.name, details: [{ label: 'Path', value: row.name }] }
  }
}
```

**Field types** — one object per row:

| `type` | Rendered as | Notes |
| --- | --- | --- |
| `string` | text input | default type when `type` is unknown or missing |
| `textarea` | multi-line input | |
| `number` | number input | |
| `boolean` | switch | |
| `password` | masked input | **never** written to local storage, even with `persist` |
| `file` | input + file picker | `filters: [{ name, extensions: [] }]` maps to the OS dialog filters |
| `directory` | input + folder picker | |
| `select` | dropdown | `choices: [{ label, value }]` or `["a", "b"]` |

Per-row keys: `name` (storage key and result field), `label`, `type`, `description`, `placeholder`,
`required`, `default`, plus `choices` / `filters`. Unknown keys are dropped — a manifest cannot smuggle
props into the antd controls.

**Result object** — whatever the action returns is drawn in the same panel:

| Key | Meaning |
| --- | --- |
| `message` | one line at the top; `messageType` is `info` (default), `success`, `warning` or `error` |
| `details` | `[{ label, value, copy, secret }]` — `secret` masks the value with an eye and a copy button |
| `table` | `{ columns: [{ key, title, copy, secret }], rows: [object], rowButtons }` |
| `buttons` | `[{ label, action, danger, primary }]` — replaces the current result |
| `openTab` | object passed to the host's tab opener; the tab is tagged `from: widget:<id>` |

Anything else (no recognised keys) is shown as formatted JSON, which is handy while developing.

**Actions and the result stack** — a button's `action` is the name of another export in `main.js`.
Row buttons are called as `action(row, formValues)` and their result is **pushed** onto a stack with a
back arrow; plain buttons and the submit are called as `action(formValues)` and **replace** the
current result. Only own exports of the widget module are callable.

**Persistence** — with `"persist": true`, non-password values are stored in the app's encrypted local
storage under `widget-config-<id>`. Only keys declared in `configs` are restored, so a field removed
in a later version cannot come back as a ghost value. Password fields are skipped on write.

### 6. Instance widgets — something to start and stop

An `instance` widget runs a long-lived thing (a server, a tunnel, a watcher). Same config mode, plus a
lifecycle:

```js
module.exports = {
  widgetRun (config, ctx) {
    let server
    return {
      instanceId: 'my-server-' + Date.now(),
      async start () {
        server = await listen(config.port)
        ctx.log('info', 'listening on ' + config.port)   // -> instance log
        return {
          serverInfo: { port: config.port, url: 'http://127.0.0.1:' + config.port },
          msg: 'Server started'
        }
      },
      async stop () {
        await server.close()
        ctx.log('info', 'stopped')
      }
    }
  }
}
```

- `start()` resolving `{ serverInfo, msg }` is what the panel shows; `serverInfo` also appears on the
  running-instance card
- `ctx.log(level, ...args)` writes to `<data dir>/widget_logs/<instanceId>.log`, readable in
  **Running instances** — the only way to see a widget's output, since main-process `console.log` goes
  to the app's stdout
- `ctx.event({ type, ok, msg, from })` records one connection/request served, marked ok or failed
- a rejected `start()` logs the error, stops the half-started instance and rethrows → shown as an error
- `singleInstance: true` refuses a second concurrent instance
- **auto-run** is a convention, not a host feature: declare a boolean config named `autoRun`, and
  the panel will re-start it after `start()` resolves and on every app launch

### 7. Own-UI widgets — ship your own page

When a form cannot express the UI (polling, a log pane, inline actions), point `electerm.ui` at an
HTML file. The page is served from `electerm-widget://<id>/<file>` in a sandboxed iframe:
**a different origin from the app**, so it cannot touch `window.store`, the DOM or the preload API.

```
ui/index.html   ->  electerm-widget://<id>/ui/index.html
```

Only the widget's own folder is served; paths are resolved inside it and symlink-free `..` traversal
is rejected. HTML responses get `/__bridge.js` injected at the top of `<head>`, so `window.electerm`
exists before any of your scripts run.

| API | Arguments | Returns |
| --- | --- | --- |
| `electerm.ready` | — | Promise, resolves with the init payload (`{ id, name, version, cssVars, colorScheme }`) |
| `electerm.id` | — | the widget id (the scheme host) |
| `electerm.call(name, ...args)` | export name + JSON args | whatever that export returns |
| `electerm.getConfig()` | — | this widget's stored config object (never the app config) |
| `electerm.updateConfig(patch)` | object | merged config |
| `electerm.openDialog(opts)` | same options as the app's file dialog | array of paths |
| `electerm.saveDialog(opts)` | | chosen path |
| `electerm.copy(text)` | | — |
| `electerm.openExternal(url)` | | — |
| `electerm.openTab(tab)` | a tab object like `{ type: 'ssh', host, port, username, password }` | — |
| `electerm.log(...args)` | | — writes to the app console with the widget id |

Everything is JSON-serialisable and request/response — there is no push channel, so a live view polls.
Passwords and other values you `updateConfig` land in the same encrypted store as config mode, scoped
to your widget; `getConfig` never returns the app's settings.

**Theme** — the host hands over CSS variables on `:root` at init, so the page can look native without
linking the app's stylesheet: `--main`, `--main-dark`, `--main-darker`, `--main-light`,
`--main-lighter`, `--text`, `--text-light`, `--text-dark`, `--text-disabled`, `--primary`,
`--primary-contrast`, `--info`, `--success`, `--error`, `--warn`, plus `color-scheme: light|dark`.

```js
const init = await window.electerm.ready
document.body.style.background = init.cssVars['--main'] || '#121214'
```

The frame is sandboxed with `allow-scripts allow-same-origin allow-forms allow-modals allow-popups`.
The panel header has a reload button — the editor's story is "reload and try again", there is no HMR.

### 8. Security model

Two different trust levels inside one widget:

- **The UI page is contained.** Its own origin, a sandboxed iframe, a fixed method list, and the host
  only answers messages whose `source` is that frame. It cannot read your bookmarks or settings.
- **`main.js` is not.** The main-process entry runs with full Node privileges, in the app's process:
  files, network, child processes, everything the app itself can do.

So **installing a widget is trusting its author** — the same deal as a VS Code extension or an npm
package. Install only widgets you wrote or read. A widget that can call `docker` can effectively be
root; a widget that can read files can read your private keys.

What the host does enforce:

- a user widget **cannot take over a built-in id** — the built-in wins and the ignored folder is
  flagged in the list with a warning
- a widget can `require` Node built-ins and its own `node_modules`; it cannot reach the app's internal
  modules (`../lib/...` resolves inside its own folder and fails)
- only functions the widget module itself exports are callable through the bridge
- `openTab` from a widget is tagged `from: widget:<id>`, and tabs carrying a `from` value are never
  written to connection history, so decrypted credentials stay out of synced data

### 9. Examples

Six working widgets, one repository each, every one importable by name — each has a bilingual README:

| Repository | Shape | What it shows |
| --- | --- | --- |
| [`electerm-widget-rename-files`](https://github.com/electerm/electerm-widget-rename-files) | config | a destructive action done safely: preview, then a row button applies it |
| [`electerm-widget-static-server`](https://github.com/electerm/electerm-widget-static-server) | instance | form + start/stop + `serverInfo` + access log |
| [`electerm-widget-ftp-server`](https://github.com/electerm/electerm-widget-ftp-server) | instance | the same contract with a vendored dependency |
| [`electerm-widget-tftp`](https://github.com/electerm/electerm-widget-tftp) | instance | a protocol server with no dependency at all: retransmission, a socket per transfer |
| [`electerm-widget-passbolt-search`](https://github.com/electerm/electerm-widget-passbolt-search) | config | a real OpenPGP + JWT client behind a five-field form |
| [`electerm-widget-docker-cockpit`](https://github.com/electerm/electerm-widget-docker-cockpit) | own UI | polling, a log pane, confirmations — what a form cannot express |

Paste any of them into **Import** (`electerm/electerm-widget-rename-files`), or clone the repository
and import the folder if you want to edit it. All six are indexed in
[electerm/electerm-widget-examples](https://github.com/electerm/electerm-widget-examples) — check that
page first, it is where a new widget appears.

Three of them carry dependencies and commit `node_modules/` for exactly the reason above, which is
why `electerm-widget-static-server` clones at ~4MB, `electerm-widget-ftp-server` at ~1MB and
`electerm-widget-passbolt-search` at ~16MB. `electerm-widget-tftp` is the other extreme — no
dependency at all, ~350KB — and the easiest of the six to read end to end, since there is no
`node_modules` in the way. `passbolt-search/TESTING.md` walks a real account through the whole flow,
`node scripts/passbolt-mock-and-run.js` proves the client logic offline, and `scripts/` can bring up
a throwaway Passbolt server in docker.

### 10. Ten-minute first widget

```sh
mkdir -p ~/widgets/hello && cd ~/widgets/hello
```

`package.json`:

```json
{
  "name": "hello",
  "version": "1.0.0",
  "main": "main.js",
  "electerm": {
    "id": "hello",
    "name": "Hello",
    "type": "frontend",
    "submitLabel": "Run",
    "configs": [
      { "name": "who", "label": "Who", "type": "string", "required": true, "default": "world" }
    ]
  }
}
```

`main.js`:

```js
module.exports = {
  async run ({ who }) {
    return {
      message: `Hello, ${who}!`,
      messageType: 'success',
      details: [{ label: 'Time', value: new Date().toISOString(), copy: true }]
    }
  }
}
```

Import the folder, click **Hello** in the list, type a name, press **Run**. The id must match the
installed folder name, so keep `electerm.id` and the folder name identical (`hello`).

### 11. Troubleshooting

| What you see | Cause |
| --- | --- |
| The folder is not in the list | no `package.json`, or the folder was not imported |
| Row with a warning icon, `does not match its folder name` | `electerm.id` differs from the folder it was copied into — rename the folder or fix the id |
| `widget entry not found` | `main` points at a file that is not there |
| `package.json is not valid JSON` | a trailing comma, or a comment |
| `not a folder` / `no widget package.json` | you picked a parent folder or a file |
| The id you wanted is missing, the built-in row has a warning | a user widget tried to reuse a built-in id; built-ins win |
| `Widget X does not export the function Y` | the button's `action` names a function `main.js` does not export |
| `Unknown widget host method` | the UI called a bridge method that does not exist |
| Own UI is blank | check the console: a thrown error in the first script, or a wrong `ui` path |
| Widget "runs" but nothing happens | `type: "frontend"` without `ui` is config mode — do not expect `widgetRun` to be called on open |
| `cannot import from gitee.com: only github.com and atomgit.com are supported` | only those two hosts are known; a mirror link is not one of them |
| `... holds 2 widgets (a, b/c); import the one you want by its folder` | the repository is a monorepo of widgets — paste the folder link |
| `... has more than 800 files` / `is larger than 32MB` | the AtomGit walk hit its budget: the link is a whole project, not a widget |
| `the host is rate limiting anonymous downloads` | AtomGit 429 — wait a minute and retry |
| `it does not look like an electerm widget` / `has no package.json` | the repository (or the folder you pointed at) holds no manifest |
| `Cannot find module 'express'` right after importing from a URL | that repository does not commit `node_modules`, and import never runs `npm install` |

### 12. Limits worth knowing

- **No app internals.** Widget code gets Node built-ins and its own `node_modules` only. The built-in
  MCP Server widget cannot be ported for exactly this reason: it `require`s `../mcp/server/mcp.js`,
  which from the data directory resolves to a path that does not exist.
- **Native modules are painful.** They can be vendored, but a prebuilt binary must match the Electron
  ABI, and it has to be re-vendored on every Electron bump. That is why the built-in SSH Server widget
  (`node-pty`) has no user-widget port.
- **No terminal automation API.** `openTab` opens a tab with a connection; there is no "type this into
  that terminal" call, and a local tab cannot be opened with a `cwd` or a command. Widgets that need it
  copy a command to the clipboard instead.
- **No push events.** The bridge is request/response; live views poll.
- **Copy on import.** There is no hot reload and no symlinked development mode: edit, re-import,
  overwrite.
- **Version coupling is on you.** A widget can assume whatever node/Electron version the app ships,
  but nothing else.
- **Dependencies ship inside the widget.** Import copies files and never installs anything, so a
  published widget carries its own `node_modules`. There is no lockfile resolution, no registry access,
  and no way to declare a dependency and have the host fetch it.

---

## 中文

**用户 widget** 就是一个带 `package.json` 的普通文件夹，electerm 从数据目录里加载它。不用重新编译、
不用改应用、不用发 npm：把文件夹丢进去，**设置 → Widgets** 里 Import，它就和内置 widget 出现在同一个
列表里；把文件夹删掉，它就没了。

这一页是接口参考。可运行的例子在
**[electerm/electerm-widget-examples](https://github.com/electerm/electerm-widget-examples)**。

> **可用版本**：用户 widget 从 electerm v5.6.10 起提供；直接从 git 仓库导入需要 **v5.8.0** 或更新
> 版本。更旧的版本仍然可以导入你本地已有的文件夹。

### 1. 两种 widget

| | 内置 widget | 用户 widget |
| --- | --- | --- |
| 谁提供 | 应用 | 你自己 |
| 代码在哪 | `src/app/widgets/widget-<id>.js` | `<data dir>/widgets/<id>/` |
| 加一个需要 | 重新编译 + 发版 | 复制一个文件夹 |
| 元数据来源 | `widgetInfo` 导出 | `package.json` |
| 能从列表里删除 | 不能 | 能 |

两者共用同一套运行时：主进程里的 `widgetRun(config, ctx)`、同一个面板、同一个实例日志。用户 widget
不是二等公民，它只是不住在应用包里。

数据目录就是 electerm 本来用的那个（Linux `~/.config/electerm`、macOS
`~/Library/Application Support/electerm`、Windows `%APPDATA%/electerm`，`DATA_PATH` 可覆盖）。
widget 放在里面的 `widgets/` 子目录。

### 2. 导入、更新、删除

导入按钮在搜索框上方那一行（旁边的 `?` 图标就是本页）。它可以接一个**仓库地址**，也可以接一个
**本地文件夹**。

#### 从仓库导入

粘你本来会粘进浏览器的那种地址：

| 粘贴 | 装的是什么 |
| --- | --- |
| `owner/repo` | GitHub，默认分支 |
| `https://github.com/owner/repo` | 仓库页面链接 |
| `https://github.com/owner/repo/tree/main/widgets/foo` | 该 ref 下的 `widgets/foo` 目录 |
| `owner/repo#dev` | 别的分支或标签 |
| `owner/repo/sub/folder` | 仓库名后面的目录路径 |
| `https://atomgit.com/owner/repo` | AtomGit |

不带域名的 `owner/repo` 一律当 GitHub。其它域名必须写完整链接，而且只有 `github.com` 和
`atomgit.com` 两个。

下载方式值得说清，因为报错都是从这儿来的：

- **github.com** 提供匿名源码包（`codeload`），所以一个 widget 就是一次请求
- **atomgit.com** 没有匿名源码包接口，只能走 contents API 逐个文件拿，一次 3 个，上限
  **800 个文件 / 32MB**，遇到 429/5xx 重试一次。粘了个大仓库进来会直接报错停下，不会把临时目录塞满
- **选哪个目录由清单决定，不由目录名决定。** 最多往下找三层，找带 `electerm` 字段的
  `package.json`，最浅的那个赢。一个仓库里有两个 widget 会被拒绝，报错里列出两个路径 —— 改成粘目录
  链接
- **仍然是复制。** 下载到临时目录 → 校验 → 复制到 `<data dir>/widgets/<id>/` → 删临时目录。覆盖确认
  和文件夹导入一样，确认就是重新下载一遍，这也是更新到新版本的方式

**这个流程里没有 `npm install`。** 需要依赖的 widget 必须把 `node_modules/` 提交进仓库 —— 示例
widget 就是这么做的。没提交的仓库能装上，但加载时会 `Cannot find module '<name>'`。

#### 从文件夹导入

选一个含 `package.json` 的文件夹；electerm 会把整个文件夹（含 `node_modules`）复制到
`<data dir>/widgets/<id>/`。

不管哪种来源，都是**复制**不是链接：

- 之后改源文件夹**不会**影响已安装的那份 —— 重新导入并确认覆盖
- 复制时唯一跳过的是 `.git` 目录
- id 取 `electerm.id`，没有就取 `package.json` 的 `name`，再没有就取文件夹名，然后转小写、清成
  `[a-z0-9-]`

**先校验再复制** —— 加载不了的文件夹（入口不存在、id 与目录名不一致、JSON 坏了）会直接报错，不会
落进 widgets 目录变成一个永久错误项。

**删除** —— 列表里 hover 用户 widget，点 ✕，确认。先停掉它的运行实例，再删文件夹，widget 写在
`main.js` 旁边的状态文件也一起删。

### 3. 目录结构

```
<data dir>/widgets/passbolt-search/
  package.json      清单：元数据 + 表单定义（只读，不执行）
  main.js           主进程入口：导出函数 + widgetRun
  node_modules/     可选，自带的依赖（导入时一起复制）
  ui/               可选，只有自带 UI 的 widget 需要
    index.html
    app.js
    style.css
  README.md         可选，给人看的
```

`package.json` 的 `main` 指向入口（默认 `index.js`）。清单里的所有路径都会被限制在 widget 文件夹
内部，`../..` 会被拒绝。

### 4. 清单字段

```json
{
  "name": "rename-files",
  "version": "1.0.0",
  "main": "main.js",
  "electerm": {
    "id": "rename-files",
    "name": "File Renamer",
    "description": "批量改名，确认预览之后才动手。",
    "version": "1.0.0",
    "type": "frontend",
    "ui": "ui/index.html",
    "action": "run",
    "submitLabel": "预览",
    "persist": true,
    "singleInstance": false,
    "configs": []
  }
}
```

| 字段 | 必填 | 含义 |
| --- | --- | --- |
| `main` | 否 | 主进程入口，默认 `index.js`，必须在文件夹内部 |
| `electerm.id` | 否 | widget id，**必须等于安装后的目录名**，`^[a-z0-9-]+$` |
| `electerm.name` | 否 | 列表里的标题（回退顺序 `displayName` → `name` → id） |
| `electerm.description` | 否 | 面板标题下面那行说明 |
| `electerm.version` | 否 | 标题旁边的版本号，仅显示 |
| `electerm.author` / `homepage` | 否 | 仅显示 |
| `electerm.type` | 否 | `once` / `instance` / `frontend`；有 `ui` 时默认 `frontend`，否则 `instance` |
| `electerm.ui` | 否 | 自带 UI 的 HTML 入口（相对路径）；设了它就变成 `frontend`，除非 `type` 另说 |
| `electerm.configs` | 否 | config 模式的表单定义（见 §5） |
| `electerm.action` | 否 | 提交时调用的导出名，默认 `run` |
| `electerm.submitLabel` | 否 | 提交按钮文字，默认应用的 `Submit` |
| `electerm.persist` | 否 | 记住非 password 字段的值 |
| `electerm.singleInstance` | 否 | `instance` 类型禁止起第二个实例 |

列清单**不会执行** widget 代码：元数据只来自 `package.json`，所以坏掉的 widget 会带着警告留在列表
里，而不是把整个列表弄挂。

### 5. config 模式 —— 让 electerm 画表单

最省事的一种，也是应该优先试的一种。没有 HTML、没有 CSS、没有 bridge：面板由
`electerm.configs` 生成，提交时调用主进程里的一个函数。

```js
// main.js
module.exports = {
  async run (config) {
    return {
      message: `已扫描 ${config.folder}`,
      messageType: 'success',
      details: [
        { label: '文件夹', value: config.folder, copy: true }
      ],
      table: {
        columns: [{ key: 'name', title: '名称' }, { key: 'size', title: '大小' }],
        rows: [{ name: 'a.txt', size: '1 KB' }],
        rowButtons: [{ label: '详情', action: 'details' }]
      }
    }
  },
  async details (row, config) {
    return { message: row.name, details: [{ label: '路径', value: row.name }] }
  }
}
```

**字段类型** —— 一个对象一行：

| `type` | 渲染成 | 说明 |
| --- | --- | --- |
| `string` | 文本框 | 缺失或不认识时默认这个 |
| `textarea` | 多行文本 | |
| `number` | 数字框 | |
| `boolean` | 开关 | |
| `password` | 密码框 | 即使 `persist` 也**永不**写本地存储 |
| `file` | 输入框 + 选文件 | `filters: [{ name, extensions: [] }]` 对应系统对话框过滤器 |
| `directory` | 输入框 + 选目录 | |
| `select` | 下拉 | `choices: [{ label, value }]` 或 `["a", "b"]` |

每行可用字段：`name`（存储键、结果字段）、`label`、`type`、`description`、`placeholder`、
`required`、`default`，以及 `choices` / `filters`。不认识的键会被丢掉 —— 清单不能往 antd 控件里塞
任意 props。

**返回对象** —— action 返回什么，面板就画什么：

| 字段 | 含义 |
| --- | --- |
| `message` | 顶部一行提示；`messageType` 为 `info`（默认）/ `success` / `warning` / `error` |
| `details` | `[{ label, value, copy, secret }]`，`secret` 会打码，带眼睛和复制按钮 |
| `table` | `{ columns: [{ key, title, copy, secret }], rows: [对象], rowButtons }` |
| `buttons` | `[{ label, action, danger, primary }]` —— 会**替换**当前结果 |
| `openTab` | 交给宿主开标签页；tab 会被标记 `from: widget:<id>` |

没有任何已知字段时，结果按 JSON 显示 —— 开发时很好用。

**按钮与结果栈** —— 按钮的 `action` 是 `main.js` 里另一个导出的函数名。行按钮按
`action(row, formValues)` 调用，结果**压栈**并带返回箭头；普通按钮和提交按 `action(formValues)`
调用，结果**替换**当前内容。只有 widget 模块自己的导出函数可以被调用。

**持久化** —— `"persist": true` 时，非 password 的值写进应用的加密本地存储，键为
`widget-config-<id>`。只会回填 `configs` 里声明过的键，所以后续版本删掉的字段不会以幽灵值回来。
password 字段在写入时被跳过。

### 6. instance 模式 —— 有开始和停止的东西

`instance` 跑一个长生命周期的东西（服务、隧道、监听器）。表单和 config 模式一样，多了生命周期：

```js
module.exports = {
  widgetRun (config, ctx) {
    let server
    return {
      instanceId: 'my-server-' + Date.now(),
      async start () {
        server = await listen(config.port)
        ctx.log('info', 'listening on ' + config.port)   // -> 实例日志
        return {
          serverInfo: { port: config.port, url: 'http://127.0.0.1:' + config.port },
          msg: '服务已启动'
        }
      },
      async stop () {
        await server.close()
        ctx.log('info', 'stopped')
      }
    }
  }
}
```

- `start()` 解析出 `{ serverInfo, msg }`，面板显示 `msg`，`serverInfo` 还会出现在运行实例卡片上
- `ctx.log(level, ...args)` 写 `<data dir>/widget_logs/<instanceId>.log`，在**运行实例**里可读 ——
  这是看 widget 输出的唯一方式，主进程 `console.log` 只进应用的 stdout
- `ctx.event({ type, ok, msg, from })` 记录一次被服务的连接/请求，标记成功或失败
- `start()` reject 时会记日志、停掉半启动的实例、再抛出去 → 面板显示错误
- `singleInstance: true` 禁止第二个并发实例
- **auto-run 是约定不是宿主特性**：声明一个名为 `autoRun` 的 boolean 配置，面板会在 `start()`
  解析后、以及每次应用启动时自动把它拉起来

### 7. 自带 UI —— 自己写页面

表单表达不了的时候（轮询、日志面板、行内动作），把 `electerm.ui` 指向一个 HTML 文件。页面从
`electerm-widget://<id>/<文件>` 加载，跑在 sandbox iframe 里：**和应用不同源**，碰不到
`window.store`、DOM 或 preload API。

```
ui/index.html   ->  electerm-widget://<id>/ui/index.html
```

只服务 widget 自己的文件夹；路径被限制在里面，`..` 越界会被拒。HTML 响应会在 `<head>` 顶部注入
`/__bridge.js`，所以 `window.electerm` 在你的任何脚本之前就存在了。

| API | 参数 | 返回 |
| --- | --- | --- |
| `electerm.ready` | — | Promise，解析出初始化数据 `{ id, name, version, cssVars, colorScheme }` |
| `electerm.id` | — | widget id（也就是 scheme 的 host） |
| `electerm.call(name, ...args)` | 导出名 + JSON 参数 | 该导出的返回值 |
| `electerm.getConfig()` | — | 这个 widget 自己的配置对象（永远不是应用配置） |
| `electerm.updateConfig(patch)` | 对象 | 合并后的配置 |
| `electerm.openDialog(opts)` | 与应用文件对话框同样的选项 | 路径数组 |
| `electerm.saveDialog(opts)` | 同上 | 选中的路径 |
| `electerm.copy(text)` | | — |
| `electerm.openExternal(url)` | | — |
| `electerm.openTab(tab)` | 类似 `{ type: 'ssh', host, port, username, password }` 的 tab 对象 | — |
| `electerm.log(...args)` | | — 带 widget id 打到应用控制台 |

全部是 JSON 可序列化的请求/响应，没有推送通道，所以实时视图要自己轮询。
`updateConfig` 写的密码等值会进与 config 模式同一份、按 widget 隔离的加密存储；`getConfig`
永远不会返回应用设置。

**主题** —— 宿主在初始化时把 CSS 变量挂到 `:root` 上，页面不用引应用的样式表也能长得像原生：
`--main`、`--main-dark`、`--main-darker`、`--main-light`、`--main-lighter`、`--text`、
`--text-light`、`--text-dark`、`--text-disabled`、`--primary`、`--primary-contrast`、`--info`、
`--success`、`--error`、`--warn`，外加 `color-scheme: light|dark`。

```js
const init = await window.electerm.ready
document.body.style.background = init.cssVars['--main'] || '#121214'
```

iframe 的 sandbox 是 `allow-scripts allow-same-origin allow-forms allow-modals allow-popups`。面板
标题栏有一个 reload 按钮 —— 开发循环就是「改、点 reload」，没有 HMR。

### 8. 安全模型

一个 widget 里有两个不同的信任级别：

- **UI 页面是被关住的。** 独立 origin、sandbox iframe、固定的方法列表，宿主只回应 `source` 等于
  那个 frame 的消息。它读不到你的书签和设置。
- **`main.js` 没有。** 主进程入口以完整 Node 权限跑在应用进程里：文件、网络、子进程，应用能做的
  它都能做。

所以：**装 widget = 信任它的作者** —— 和装 VS Code 扩展、装 npm 包是同一件事。只装你自己写的、
或者把 `main.js` 读完的。能调 `docker` 的 widget 基本等价于 root；能读文件的 widget 能读你的私钥。

宿主强制的东西：

- 用户 widget **不能顶掉内置 id** —— 内置胜出，被忽略的文件夹在列表里带警告
- widget 可以 `require` Node 内置模块和自己的 `node_modules`，但碰不到应用内部模块
  （`../lib/...` 会解析到它自己文件夹里然后失败）
- 通过 bridge 只能调用 widget 模块自己导出的函数
- widget 开的 `openTab` 带 `from: widget:<id>`，而带 `from` 的 tab 不写连接历史，解出来的凭据不会
  进同步数据

### 9. 例子

六个能真正用的 widget，一个仓库一个，都能直接按名字导入 —— 每个都有中英双语 README：

| 仓库 | 形态 | 说明了什么 |
| --- | --- | --- |
| [`electerm-widget-rename-files`](https://github.com/electerm/electerm-widget-rename-files) | config | 破坏性操作怎么做安全：先预览，行按钮才真改 |
| [`electerm-widget-static-server`](https://github.com/electerm/electerm-widget-static-server) | instance | 表单 + 启停 + `serverInfo` + 访问日志 |
| [`electerm-widget-ftp-server`](https://github.com/electerm/electerm-widget-ftp-server) | instance | 同一个契约，依赖 vendor 进来 |
| [`electerm-widget-tftp`](https://github.com/electerm/electerm-widget-tftp) | instance | 一个零依赖的协议服务端：超时重传，每次传输一个 socket |
| [`electerm-widget-passbolt-search`](https://github.com/electerm/electerm-widget-passbolt-search) | config | 完整的 OpenPGP + JWT 客户端藏在五个字段后面 |
| [`electerm-widget-docker-cockpit`](https://github.com/electerm/electerm-widget-docker-cockpit) | 自带 UI | 轮询、日志面板、确认框 —— 表单表达不了的部分 |

把 `electerm/electerm-widget-rename-files` 这样的名字粘进 **Import** 就行；想改代码就 clone 仓库再
导入文件夹。六个都索引在
[electerm/electerm-widget-examples](https://github.com/electerm/electerm-widget-examples)，新 widget
先出现在那里。

带依赖的那三个把 `node_modules/` 提交进仓库，原因就是上面那条，所以
`electerm-widget-static-server` clone 下来约 4MB、`electerm-widget-ftp-server` 约 1MB、
`electerm-widget-passbolt-search` 约 16MB。`electerm-widget-tftp` 是另一个极端 —— 一个依赖都没有，
约 350KB —— 也是六个里最容易从头读到尾的，路上没有 `node_modules` 挡着。
`passbolt-search/TESTING.md` 有真实账号的完整验证流程，
`node scripts/passbolt-mock-and-run.js` 可以离线证明客户端逻辑，`scripts/` 还能用 docker 起一台
一次性的 Passbolt 服务器。

### 10. 十分钟写出第一个 widget

```sh
mkdir -p ~/widgets/hello && cd ~/widgets/hello
```

`package.json`：

```json
{
  "name": "hello",
  "version": "1.0.0",
  "main": "main.js",
  "electerm": {
    "id": "hello",
    "name": "Hello",
    "type": "frontend",
    "submitLabel": "运行",
    "configs": [
      { "name": "who", "label": "谁", "type": "string", "required": true, "default": "world" }
    ]
  }
}
```

`main.js`：

```js
module.exports = {
  async run ({ who }) {
    return {
      message: `你好，${who}！`,
      messageType: 'success',
      details: [{ label: '时间', value: new Date().toISOString(), copy: true }]
    }
  }
}
```

导入这个文件夹，在列表里点 **Hello**，填个名字，点 **运行**。id 必须等于安装后的目录名，所以
`electerm.id` 和文件夹名要保持一致（都是 `hello`）。

### 11. 排错

| 看到的现象 | 原因 |
| --- | --- |
| 列表里没有这个文件夹 | 没有 `package.json`，或者根本没导入 |
| 带警告图标的行，`does not match its folder name` | `electerm.id` 和复制进去的目录名不一致 —— 改目录名或改 id |
| `widget entry not found` | `main` 指向的文件不存在 |
| `package.json is not valid JSON` | 多个逗号，或者写了注释 |
| `not a folder` / `no widget package.json` | 选的是上级目录或一个文件 |
| 想要的 id 不见了，内置那行带警告 | 用户 widget 想复用内置 id，内置胜出 |
| `Widget X does not export the function Y` | 按钮的 `action` 名字在 `main.js` 里没有对应导出 |
| `Unknown widget host method` | UI 调了不存在的 bridge 方法 |
| 自带 UI 一片空白 | 看控制台：第一个脚本抛错，或者 `ui` 路径写错 |
| 提示「跑起来了」但什么都没发生 | 没有 `ui` 的 `frontend` 就是 config 模式，别指望打开时调 `widgetRun` |
| `cannot import from gitee.com: only github.com and atomgit.com are supported` | 只认这两个域名，镜像链接不算 |
| `... holds 2 widgets (a, b/c); import the one you want by its folder` | 这个仓库是一个装多个 widget 的 monorepo —— 改成粘目录链接 |
| `... has more than 800 files` / `is larger than 32MB` | AtomGit 那条路径超预算了：链接指的是整个项目，不是一个 widget |
| `the host is rate limiting anonymous downloads` | AtomGit 429，等一分钟再试 |
| `it does not look like an electerm widget` / `has no package.json` | 这个仓库（或你指的那个目录）里没有清单 |
| 从 URL 导入后立刻 `Cannot find module 'express'` | 那个仓库没提交 `node_modules`，而导入过程永远不会跑 `npm install` |

### 12. 需要知道的限制

- **碰不到应用内部代码。** widget 只有 Node 内置模块和自己的 `node_modules`。内置的 MCP Server
  widget 正是因此搬不过来：它 `require('../mcp/server/mcp.js')`，从数据目录出发那个路径不存在。
- **原生模块很麻烦。** 可以 vendor，但预编译二进制必须匹配 Electron ABI，每次升 Electron 都要重来。
  内置 SSH Server widget（`node-pty`）没有用户版的理由就在这里。
- **没有终端自动化 API。** `openTab` 只是开一个连接标签；没有「往那个终端里打字」的调用，本地标签
  也没法带 `cwd` 或命令打开。需要这个的 widget 一般是把命令复制到剪贴板。
- **没有推送事件。** bridge 是请求/响应，实时视图要轮询。
- **导入即复制。** 没有热更新，也没有符号链接的开发模式：改完重新导入、确认覆盖。
- **版本耦合自负。** widget 可以假设应用自带的 node/Electron 版本，除此之外没有别的保证。
- **依赖要跟着 widget 走。** 导入只复制文件、从不安装任何东西，所以发布出去的 widget 自带
  `node_modules`。没有 lockfile 解析、没有 registry 访问，也没法声明一个依赖让宿主去装。
