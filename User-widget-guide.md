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

> **Availability.** User widgets shipped in electerm v5.6.10; importing straight from a git repository
> needs **v5.8.0**; the widget api described here — `require('@electerm/widget-api')`, the require
> guard and `electerm.styles` — needs **v5.12.0** or newer.
>
> **Not backward compatible.** The old contract is gone: a widget may no longer `require('electron')`,
> and there is no compatibility shim. A widget written against `webContents.insertCSS`,
> `webContents.executeJavaScript`, `safeStorage`, `shell` or `session` has to be ported — the mapping
> is in §13. Every widget in the examples repository and in
> [widgets.electerm.org](https://widgets.electerm.org) already is.

### 1. Two kinds of widget

| | Built-in widget | User widget |
| --- | --- | --- |
| Ships with | the app | you |
| Code lives in | `src/app/widgets/widget-<id>.js` | `<data dir>/widgets/<id>/` |
| Adding one needs | a rebuild and a release | a folder copy |
| Metadata source | the `widgetInfo` export | `package.json` |
| Can be deleted from the list | no | yes |

Both kinds share the same runtime: the same panel, the same instance log, the same `Run` / `Stop`
list. A user widget is not a second-class thing — it just does not live inside the app bundle, and it
is held to a narrower api (§8).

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
`node_modules/` in the repository — that is why some of the example widgets commit theirs. A repository
without it installs fine and then fails at load with `Cannot find module '<name>'`.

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
JSON, a style file that is not there) is rejected with a message instead of landing in the widgets
directory as a permanent error.

**Remove** — hover a user widget in the list, click the ✕, confirm. Running instances of that widget
are stopped first, its stylesheet goes with them, then the folder is deleted, including any state the
widget wrote next to its entry.

### 3. Three shapes, one folder layout

| Shape | Needs | Best for |
| --- | --- | --- |
| **style** | `electerm.styles` only | restyling the app — no JavaScript at all |
| **script** | an entry file with `run` / `widgetRun` | config form, servers, watchers |
| **own UI** | `electerm.ui` (+ optional script) | polling, log panes, inline actions |

```
<data dir>/widgets/passbolt-search/
  package.json      manifest: metadata + form + styles (read, never executed)
  main.js           optional: the server script (any file `main` names)
  style.css         optional: a stylesheet the manifest declares
  node_modules/     optional, vendored dependencies (copied on import)
                    electerm also writes @electerm/widget-api in here, see §8
  ui/               optional, only for own-UI widgets
    index.html
    app.js
    style.css
  README.md         optional, for humans
```

`main` in `package.json` points at the entry (default `index.js`). Every path in the manifest is
resolved inside the widget folder; `../..` is rejected. A widget that declares `styles` and no `main`
is complete without any script.

### 4. Manifest reference

```json
{
  "name": "hide-sftp-local",
  "version": "1.1.0",
  "electerm": {
    "id": "hide-sftp-local",
    "name": "Hide SFTP Local Pane",
    "description": "Hide the local half of the SFTP panel.",
    "version": "1.1.0",
    "type": "instance",
    "singleInstance": true,
    "styles": ["style.css"],
    "autoRun": true,
    "configs": []
  }
}
```

| Key | Required | Meaning |
| --- | --- | --- |
| `main` | no | Server-script entry, default `index.js`. Must stay inside the folder. Omit it when the widget has `styles` or `ui` |
| `electerm.id` | no | Widget id, **must equal the installed folder name**. `^[a-z0-9-]+$` |
| `electerm.name` | no | Title in the list (falls back to `displayName`, `name`, then the id) |
| `electerm.description` | no | Shown under the title in the panel |
| `electerm.version` | no | Shown next to the title; display only |
| `electerm.author` / `homepage` | no | Display only; fall back to the same fields in `package.json` |
| `electerm.type` | no | `once`, `instance` or `frontend`. Defaults to `frontend` when `ui` is set, `instance` otherwise |
| `electerm.ui` | no | HTML entry for an own-UI widget, relative to the folder. Setting it turns the widget into `frontend` unless `type` says otherwise |
| `electerm.styles` | no | Stylesheet files the host applies for as long as an instance runs (§5) |
| `electerm.configs` | no | Form definition for config mode (§6) |
| `electerm.action` | no | Export called on submit, default `run` |
| `electerm.submitLabel` | no | Submit button text, default the app's `Submit` |
| `electerm.persist` | no | Remember non-password values between visits. **On by default**; `false` opts out |
| `electerm.singleInstance` | no | Refuse a second running instance of an `instance` widget |
| `electerm.autoRun` | no | Start the instance on launch without asking — for own-UI widgets, which have no generated form to put the `autoRun` switch in |
| `electerm.credentialProvider` | no | `{ get, save }`: name two exports of the entry that serve passwords to bookmark forms (§9) |

Listing never executes widget code: metadata comes from `package.json` alone, so a broken widget is
shown with a warning instead of taking the list down.

### 5. Style widgets — a stylesheet and nothing else

The cheapest shape, and now the recommended one for "make electerm look different". Declare the files,
ship no script:

```json
{
  "name": "hide-sftp-local",
  "electerm": {
    "id": "hide-sftp-local",
    "name": "Hide SFTP Local Pane",
    "type": "instance",
    "singleInstance": true,
    "styles": ["style.css"],
    "configs": [
      { "name": "autoRun", "label": "Apply on launch", "type": "boolean", "default": true }
    ]
  }
}
```

What the host does:

- every file in `styles` is read from the widget folder at `start()`, in order, each one tagged with
  a `/* file */` comment, and concatenated
- the result is applied in the app's own document as **one** `<style data-electerm-widget="<id>">`
  tag, appended to `<head>` so it wins over the app's rules; a widget that changes its css rewrites
  that tag instead of stacking new ones
- `@import` is neutralised — a widget stylesheet must not fetch over the network from inside the app
  document, the same rule the app's custom-css field has
- `stop()` removes the tag; restarting re-reads the files; a window that loads while the instance runs
  gets the same css again, derived from the running instance
- a file listed but missing, or a path that leaves the folder, makes the widget a broken row with a
  message — you find out at import, not by staring at an unstyled app
- `styles` only does anything on an `instance` widget: a `frontend` or `once` widget never starts, so
  its stylesheet is never applied

Declarative widgets are ordinary `instance` widgets otherwise: they have a running instance, a
`Run` / `Stop` switch, an instance log line with the byte count, and they are covered by auto-run.
The `autoRun` **config** named in `configs` above is the switch that puts them in the auto-run list;
`electerm.autoRun: true` in the manifest does the same for widgets that have no form.

Two hooks make pure css enough for things that used to need a script:

- **`styles` is the running instance's css.** No `<style>` survives a stopped widget or an app that was
  closed and reopened with the widget not running, so a stale theme cannot outlive the thing that
  created it.
- **`<html>` carries `data-terminal-background="default|custom"`.** `default` means nobody set a
  terminal background, so electerm is painting its own `electerm` watermark; `custom` means the user
  picked an image, text, a tab index or nothing. A widget that replaces or decorates the built-in
  watermark can gate on it — `:root[data-terminal-background="default"] …` — and never fights a user
  setting.

A style widget that needs to change its css at runtime (a form field for opacity, say) keeps a script
and calls `api.css.apply()`; see §8. Its own call then wins over the manifest's `styles`.

### 6. Config mode — let electerm draw the form

No HTML, no CSS, no bridge: the panel is generated from `electerm.configs`, and submitting calls one
function in the server script.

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
| `aiConfig` | an **offer**: electerm lists it with a "use these settings" button (§7) |
| `bookmarks` / `bookmarkGroups` | an **offer** of electerm's own import shape, listed with a count and imported only on a click |
| `openTab` | object passed to the host's tab opener; the tab is tagged `from: widget:<id>` |

Anything else (no recognised keys) is shown as formatted JSON, which is handy while developing.

**Actions and the result stack** — a button's `action` is the name of another export in the server
script. Row buttons are called as `action(row, formValues)` and their result is **pushed** onto a stack
with a back arrow; plain buttons and the submit are called as `action(formValues)` and **replace** the
current result. Only own exports of the widget module are callable.

**Persistence** — non-password values are remembered in the app's encrypted local storage under
`widget-config-<id>`; `"persist": false` turns that off. Only keys declared in `configs` are restored,
so a field removed in a later version cannot come back as a ghost value.

### 7. Instance widgets — something to start and stop

An `instance` widget runs a long-lived thing (a server, a tunnel, a watcher). Same config mode, plus a
lifecycle:

```js
const api = require('@electerm/widget-api')

module.exports = {
  widgetRun (config, ctx) {
    let server
    return {
      instanceId: 'my-server-' + Date.now(),
      async start () {
        server = await listen(config.port)
        api.log('info', 'listening on ' + config.port)   // -> instance log
        return {
          serverInfo: { port: config.port, url: 'http://127.0.0.1:' + config.port },
          msg: 'Server started'
        }
      },
      async stop () {
        await server.close()
        api.log('info', 'stopped')
      }
    }
  }
}
```

- `instanceId` is required and must be unique per run
- `start()` resolving `{ serverInfo, msg }` is what the panel shows; `serverInfo` also appears on the
  running-instance card, and survives a window reload
- a result may also carry `aiConfig` (an offer, see below) — the renderer only ever sees the
  whitelisted fields
- a rejected `start()` logs the error, stops the half-started instance and rethrows → shown as an error
- `singleInstance: true` refuses a second concurrent instance
- **auto-run**: declare a boolean config named `autoRun`, or `electerm.autoRun: true` in the manifest;
  the instance is started after `start()` resolves and on every app launch

**`ctx` versus `api`** — both reach the same two streams, `ctx` only inside `widgetRun`, `api` anywhere
in the module:

| | `ctx` (argument of `widgetRun`) | `api` (`@electerm/widget-api`) |
| --- | --- | --- |
| `log(level, ...args)` | yes | yes |
| `event({ type, ok, msg, from })` | yes | yes |
| `createProxyAgent(proxyUrl)` | yes | no |
| everything else (`css`, `secret`, `net`, …) | no | yes |

`ctx.createProxyAgent('http://127.0.0.1:7890')` returns an `http.Agent` (or a socks agent) for proxies
passed as `http(s)://` or `socks…://`, and `undefined` otherwise — for a widget that forwards AI traffic
and has to honour the same proxy the app would.

**The log** is `<data dir>/widget_logs/<instanceId>.log`, shown in **Running instances** — the only way
to see a widget's output, since main-process `console.log` goes to the app's stdout. Two streams:
`log` (lifecycle plus what the widget reports, levels `debug`/`log`/`info`/`warn`/`error`) and `conn`
(one line per connection or request, marked ok or failed, via `event`). A widget that ignores both
still runs, it just logs less.

### 8. The widget api

`require('@electerm/widget-api')` is the only door between a widget's server script and the host. It is
the same object on the desktop app and in the web app, so a widget is written once.

```js
const api = require('@electerm/widget-api')
```

The host writes this module into the widget's own `node_modules` before it loads the entry, so a
top-level `require` resolves with nothing to install; a published copy is overwritten on every load.
Alongside it goes an `index.d.ts`, so an editor completes the api while the code that runs stays the
host's own. There is no npm package to fall out of sync with the app.

| Member | What it does |
| --- | --- |
| `api.id` | the widget id (also the `electerm-widget://` host) |
| `api.isWebApp` | `false` in the desktop app, `true` when the server is the web app |
| `api.platform` | `process.platform`: `darwin`, `win32`, `linux` |
| `api.capabilities` | `{ css, notify, openExternal, clipboard, dialog, secret, net }` — what **this** host can do |
| `api.log(level, ...args)` | instance log |
| `api.event({ type, ok, msg, from })` | one `conn` line |
| `api.css.apply(css)` | restyle the app; returns the sanitised css |
| `api.css.applyFile(rel)` | same, reading a file from the widget folder, e.g. `'style.css'` |
| `api.css.remove()` | drop this widget's css |
| `api.css.get()` | the css the host currently applies for this widget (`''` when none) |
| `api.notify({ title, message })` | OS notification; a bare string is the message |
| `api.openExternal(url)` | the system browser |
| `api.clipboard.read()` / `.write(text)` | the clipboard |
| `api.dialog.open(opts)` / `.save(opts)` | the native file dialogs, same options as Electron's |
| `api.secret.available()` / `.encrypt(text)` / `.decrypt(data)` | the OS keychain, base64 in and out |
| `api.net.resolveProxy(url)` | what the OS would use for that url, e.g. `"PROXY 127.0.0.1:10808; DIRECT"` |

**Check `capabilities` before calling.** A capability the host does not have throws a readable error
instead of failing somewhere deep inside a missing module:

```
widget api dialog.open is not available in the web app; use a widget UI with window.electerm.openDialog
widget api net.resolveProxy is not available on this host; …
```

**`api.css` needs a running instance.** The css belongs to the instance, so `apply` throws
`widget <id> is not running, so it has no stylesheet to change` when there is none — a `frontend`
(config-mode) action cannot restyle electerm, and a stop clears what the widget applied. That is on
purpose: nothing about a widget's css can outlive the widget. For a style that should always be on,
declare it in `styles` (§5) and let the instance own it.

**What a widget may `require`.** Node built-ins (`fs`, `path`, `http`, `node:crypto`, …), files inside
its own folder, and the dependencies it shipped in its own `node_modules`. Everything else is refused at
require time, with a message that names the widget and the replacement:

```
widget hide-ai-suggestions may not require 'electron': use require('@electerm/widget-api') instead:
it is backed by electron in the desktop app and by the server in the web app
widget my-widget may not require '../lib/db': it resolves outside the widget folder (/…/app/lib/db.js)
```

This is a **platform boundary, not a sandbox**: it stops the desktop-only surface from being reachable
by accident and makes the failure read as a fact about the widget, not a missing module. It does not
try to contain hostile code — §10.

### 9. Own-UI widgets — ship your own page

When a form cannot express the UI (polling, a log pane, inline actions), point `electerm.ui` at an HTML
file. The page is served from `electerm-widget://<id>/<file>` in a sandboxed iframe: **a different
origin from the app**, so it cannot touch `window.store`, the DOM or the preload API.

```
ui/index.html   ->  electerm-widget://<id>/ui/index.html
```

Only the widget's own folder is served; paths are resolved inside it and symlink-free `..` traversal is
rejected. HTML responses get `/__bridge.js` injected at the top of `<head>`, so `window.electerm` exists
before any of your scripts run.

| API | Arguments | Returns |
| --- | --- | --- |
| `electerm.ready` | — | Promise, resolves with the init payload (`{ id, name, version, cssVars, colorScheme }`) |
| `electerm.id` | — | the widget id (the scheme host) |
| `electerm.call(name, ...args)` | export name + JSON args | whatever that export returns |
| `electerm.getConfig()` | — | this widget's stored config object (never the app config) |
| `electerm.updateConfig(patch)` | object | merged config |
| `electerm.css.apply(css)` / `.remove()` / `.get()` | | the css applied in this window |
| `electerm.openDialog(opts)` | same options as the app's file dialog | array of paths |
| `electerm.saveDialog(opts)` | | chosen path |
| `electerm.copy(text)` | | — |
| `electerm.openExternal(url)` | | — |
| `electerm.openTab(tab)` | a tab object like `{ type: 'ssh', host, port, username, password }` | — |
| `electerm.log(...args)` | | — writes to the app console with the widget id |

Everything is JSON-serialisable and request/response — there is no push channel, so a live view polls.
Passwords and other values you `updateConfig` land in the same encrypted store as config mode, scoped to
your widget; `getConfig` never returns the app's settings. `electerm.call` reaches only the widgets'
own exports, and for a running instance it reaches the module that instance was created from, so state
shared with `widgetRun` is the state you get.

**`electerm.css` is the client-side way to restyle.** It needs no server script, no manifest and no
round trip to the node side: the change lands in the document the user is looking at (limit 512KB,
`@import` neutralised). It lasts as long as that window does — a widget that wants its style on every
launch declares `styles` in the manifest instead, and a running instance's `api.css` survives reloads.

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

**`electerm.credentialProvider`** — a widget that manages passwords can serve the bookmark forms. Name
two exports of the entry; `get` is required, `save` optional:

```json
{ "electerm": { "credentialProvider": { "get": "getCredentials", "save": "saveCredentials" } } }
```

Only bookmarks that opt in (`usePasswordManager`, and only while they have no password of their own) are
ever passed on. `get({ type, host, port, username, title })` answers one of

- `{ pick: { login, password } }` — use this one
- `{ pick: 'choose', url, entries, alternatives }` — let the user choose; entries are
  `[{ uuid, name, login, password? }]`, and a widget may leave `password` out and answer again for
  `{ ...target, uuid }`
- `{ pick: null }` — nothing, ask as usual

`save({ target, login, password, uuid })` stores a login that worked, or updates the entry `uuid` when
the provider served it. A `get` that throws (locked vault, widget not running) is reported once and the
session goes on with the normal prompt.

### 10. Security model

Two different levels of trust inside one widget:

- **The UI page is contained.** Its own origin, a sandboxed iframe, a fixed method list, and the host
  only answers messages whose `source` is that frame. It cannot read your bookmarks or settings.
- **The server script is not contained.** It runs in the app's own node process — files, network, child
  processes, everything the app itself can do. The require guard narrows *which modules it can load*,
  not what it can do with `fs` or `net`.

So **installing a widget is trusting its author** — the same deal as a VS Code extension or an npm
package. Install only widgets you wrote or read. A widget that can call `docker` can effectively be
root; a widget that can read files can read your private keys.

What the host does enforce:

- a user widget **cannot take over a built-in id** — the built-in wins and the ignored folder is flagged
  in the list with a warning
- a widget can `require` node built-ins, its own files and its own `node_modules`; `electron` and
  anything outside its folder are refused at require time
- `@electerm/widget-api` is the only way to the host: the handle is frozen, per widget, and
  capability-gated
- only functions the widget module itself exports are callable through the bridge
- a widget's css is applied as a `<style>` tag keyed by id and removed when the instance stops
- `openTab` from a widget is tagged `from: widget:<id>`, and tabs carrying a `from` value are never
  written to connection history, so decrypted credentials stay out of synced data
- offers (`aiConfig`, `bookmarks`) are listed in the host panel and applied only on a click; the system
  prompt is not among the `aiConfig` fields a widget can propose

### 11. Examples

One repository each, every one importable by name — each has a bilingual README:

| Repository | Shape | What it shows |
| --- | --- | --- |
| [`electerm-widget-hide-sftp-local`](https://github.com/electerm/electerm-widget-hide-sftp-local) | style | the whole widget is one stylesheet |
| [`electerm-widget-terminal-bg-stretch`](https://github.com/electerm/electerm-widget-terminal-bg-stretch) | style | same, with a css patch that only makes sense on a stock theme |
| [`electerm-widget-fatfish-watermark`](https://github.com/electerm/electerm-widget-fatfish-watermark) | instance + `api.css` | a stylesheet built at start, gated on `data-terminal-background` |
| [`electerm-widget-rename-files`](https://github.com/electerm/electerm-widget-rename-files) | config | a destructive action done safely: preview, then a row button applies it |
| [`electerm-widget-static-server`](https://github.com/electerm/electerm-widget-static-server) | instance | form + start/stop + `serverInfo` + access log |
| [`electerm-widget-ftp-server`](https://github.com/electerm/electerm-widget-ftp-server) | instance | the same contract with a vendored dependency |
| [`electerm-widget-tftp`](https://github.com/electerm/electerm-widget-tftp) | instance | a protocol server with no dependency at all: retransmission, a socket per transfer |
| [`electerm-widget-passbolt-search`](https://github.com/electerm/electerm-widget-passbolt-search) | config | a real OpenPGP + JWT client behind a five-field form |
| [`electerm-widget-docker-cockpit`](https://github.com/electerm/electerm-widget-docker-cockpit) | own UI | polling, a log pane, confirmations — what a form cannot express |

Paste any of them into **Import** (`electerm/electerm-widget-hide-sftp-local`), or clone the repository
and import the folder if you want to edit it. All of them are indexed in
[electerm/electerm-widget-examples](https://github.com/electerm/electerm-widget-examples) — check that
page first, it is where a new widget appears — and the installable ones are listed at
[widgets.electerm.org](https://widgets.electerm.org).

Three of them carry dependencies and commit `node_modules/` for exactly the reason above, which is why
`electerm-widget-static-server` clones at ~4MB, `electerm-widget-ftp-server` at ~1MB and
`electerm-widget-passbolt-search` at ~16MB. `electerm-widget-tftp` is the other extreme — no dependency
at all, ~350KB — and the easiest of them to read end to end, since there is no `node_modules` in the
way. `passbolt-search/TESTING.md` walks a real account through the whole flow, `node
scripts/passbolt-mock-and-run.js` proves the client logic offline, and `scripts/` can bring up a
throwaway Passbolt server in docker.

### 12. Ten-minute first widget

The smallest real widget is a stylesheet. `mkdir -p ~/widgets/hide-cursor && cd ~/widgets/hide-cursor`,
then `package.json`:

```json
{
  "name": "hide-cursor",
  "version": "1.0.0",
  "electerm": {
    "id": "hide-cursor",
    "name": "Hide Terminal Cursor",
    "type": "instance",
    "singleInstance": true,
    "styles": ["style.css"],
    "configs": [
      { "name": "autoRun", "label": "Apply on launch", "type": "boolean", "default": true }
    ]
  }
}
```

and `style.css`:

```css
.xterm .xterm-cursor {
  display: none !important;
}
```

Import the folder, click **Hide Terminal Cursor**, press **Start**. No `main.js`, no api call, one
`<style>` tag in the app document; **Stop** takes it off again.

Now the same folder plus a script, for a form: add `"main": "main.js"` and a `configs` entry

```json
{ "configs": [
  { "name": "who", "label": "Who", "type": "string", "required": true, "default": "world" }
] }
```

then `main.js`:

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

Re-import (confirm the overwrite), open the widget, type a name, press **Run**. The id must match the
installed folder name, so keep `electerm.id` and the folder name identical.

### 13. Migrating a widget written against the old contract

| Old | Now |
| --- | --- |
| `require('electron').webContents.insertCSS(css)` | `api.css.apply(css)`, or `electerm.styles` |
| `webContents.executeJavaScript` to toggle a style | the plain-CSS hook `:root[data-terminal-background="default"]` |
| `new Notification(...).show()` | `api.notify({ title, message })` |
| `safeStorage.isEncryptionAvailable/encryptString/decryptString` | `api.secret.available/encrypt/decrypt` (base64 strings) |
| `shell.openExternal(url)` | `api.openExternal(url)` |
| `session.defaultSession.resolveProxy(url)` | `api.net.resolveProxy(url)` |
| `clipboard.readText/writeText` | `api.clipboard.read/write` |
| `dialog.showOpenDialog/showSaveDialog` | `api.dialog.open/save` |
| `did-finish-load` re-insertion loops | none: the renderer rebuilds the tag from the running instance |
| `window.electerm` in a widget UI | unchanged |

Add `api.isWebApp` or `api.capabilities` checks only where a capability really is optional; a widget
that needs a native feature should check and say so, not fail with a stack trace.

### 14. Troubleshooting

| What you see | Cause |
| --- | --- |
| The folder is not in the list | no `package.json`, or the folder was not imported |
| Row with a warning icon, `does not match its folder name` | `electerm.id` differs from the folder it was copied into — rename the folder or fix the id |
| `widget entry not found` | `main` points at a file that is not there |
| `style file must stay inside the widget folder` / `cannot read style.css` | `electerm.styles` names a path outside the folder or a file that is missing |
| `package.json is not valid JSON` | a trailing comma, or a comment |
| `not a folder` / `no widget package.json` | you picked a parent folder or a file |
| `widget <id> may not require 'electron'` | the widget predates this api — port it (§13) |
| `widget <id> may not require '../lib/x': it resolves outside the widget folder` | the widget reached for app internals; it must use `@electerm/widget-api` |
| `widget api dialog.open is not available in the web app; …` | the host cannot do it — check `api.capabilities` and use the UI-side call |
| `widget <id> is not running, so it has no stylesheet to change` | `api.css.apply` from a config-mode action or after stop; make it an `instance` widget, or declare `styles` |
| `css.apply got 600000 chars, the limit is 524288` | `window.electerm.css.apply` from a UI: build the css smaller |
| `Widget X does not export the function Y` | the button's `action` names a function the script does not export |
| `Widget X has no server script to call` | `electerm.call` from a UI of a widget that has no entry |
| `unknown widget host method` | the UI called a bridge method that does not exist |
| Own UI is blank | check the console: a thrown error in the first script, or a wrong `ui` path |
| Widget "runs" but nothing happens | `type: "frontend"` without `ui` is config mode — do not expect `widgetRun` to be called on open |
| `cannot import from gitee.com: only github.com and atomgit.com are supported` | only those two hosts are known; a mirror link is not one of them |
| `... holds 2 widgets (a, b/c); import the one you want by its folder` | the repository is a monorepo of widgets — paste the folder link |
| `... has more than 800 files` / `is larger than 32MB` | the AtomGit walk hit its budget: the link is a whole project, not a widget |
| `the host is rate limiting anonymous downloads` | AtomGit 429 — wait a minute and retry |
| `Cannot find module 'express'` right after importing from a URL | that repository does not commit `node_modules`, and import never runs `npm install` |

### 15. Limits worth knowing

- **No app internals, and no free `require`.** Node built-ins and the widget's own files (including its
  own `node_modules`) only; `electron` and every path outside the folder are refused. The built-in MCP
  Server widget cannot be ported for exactly this reason: it `require`s `../mcp/server/mcp.js`, which
  from the data directory resolves to a path that does not exist.
- **The guard is a boundary, not a sandbox.** It keeps widgets portable between the desktop and web
  builds. It does not defend the machine against a widget you chose to install.
- **Native modules are painful.** They can be vendored, but a prebuilt binary must match the Electron
  ABI, and it has to be re-vendored on every Electron bump. That is why the built-in SSH Server widget
  (`node-pty`) has no user-widget port.
- **No terminal automation API.** `openTab` opens a tab with a connection; there is no "type this into
  that terminal" call, and a local tab cannot be opened with a `cwd` or a command. Widgets that need it
  copy a command to the clipboard instead.
- **No push events to a widget UI.** The bridge is request/response; live views poll. A server script
  has its instance log, not a channel to the page.
- **Css belongs to the instance.** A style widget's css is gone when the instance stops, and the app
  quitting with the widget not running means nothing is applied. That is the intended behaviour, not a
  cache problem to work around.
- **Copy on import.** There is no hot reload and no symlinked development mode: edit, re-import,
  overwrite.
- **Version coupling is on you.** A widget can assume whatever node/Electron version the app ships, but
  nothing else. Check `api.capabilities`, not a version string.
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

> **可用版本**：用户 widget 从 electerm v5.6.10 起提供；直接从 git 仓库导入需要 **v5.8.0**；
> 这一页描述的接口 —— `require('@electerm/widget-api')`、require 白名单、`electerm.styles` ——
> 需要 **v5.12.0** 或更新版本。
>
> **不向后兼容。** 旧的那套契约已经删掉了：widget 不能再 `require('electron')`，也没有兼容层。
> 用 `webContents.insertCSS`、`webContents.executeJavaScript`、`safeStorage`、`shell`、`session` 写的
> widget 必须移植，对照表在 §13。examples 仓库和
> [widgets.electerm.org](https://widgets.electerm.org) 上的 widget 都已经改完。

### 1. 两种 widget

| | 内置 widget | 用户 widget |
| --- | --- | --- |
| 谁提供 | 应用 | 你自己 |
| 代码在哪 | `src/app/widgets/widget-<id>.js` | `<data dir>/widgets/<id>/` |
| 加一个需要 | 重新编译 + 发版 | 复制一个文件夹 |
| 元数据来源 | `widgetInfo` 导出 | `package.json` |
| 能从列表里删除 | 不能 | 能 |

两者共用同一套运行时：同一个面板、同一个实例日志、同一份 Run / Stop 列表。用户 widget 不是二等
公民，它只是不住在应用包里，而且只能用更窄的那套接口（§8）。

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

**先校验再复制** —— 加载不了的文件夹（入口不存在、id 与目录名不一致、JSON 坏了、声明的样式文件不存在）
会直接报错，不会落进 widgets 目录变成一个永久错误项。

**删除** —— 列表里 hover 用户 widget，点 ✕，确认。先停掉它的运行实例，它应用的样式跟着一起消失，
再删文件夹，widget 写在入口旁边的状态文件也一起删。

### 3. 三种形态，一套目录结构

| 形态 | 需要 | 适合 |
| --- | --- | --- |
| **style** | 只有 `electerm.styles` | 改外观 —— 一行 JavaScript 都不用写 |
| **script** | 带 `run` / `widgetRun` 的入口文件 | 表单、服务、监听器 |
| **自带 UI** | `electerm.ui`（可选脚本） | 轮询、日志面板、行内动作 |

```
<data dir>/widgets/passbolt-search/
  package.json      清单：元数据 + 表单 + 样式（只读，不执行）
  main.js           可选：服务端脚本（`main` 指向哪个文件都行）
  style.css         可选：清单声明的样式表
  node_modules/     可选，自带的依赖（导入时一起复制）
                    electerm 也会往这里写 @electerm/widget-api，见 §8
  ui/               可选，只有自带 UI 的 widget 需要
    index.html
    app.js
    style.css
  README.md         可选，给人看的
```

`package.json` 的 `main` 指向入口（默认 `index.js`）。清单里的所有路径都被限制在 widget 文件夹内部，
`../..` 会被拒绝。只声明 `styles`、没有 `main` 的 widget 也是完整的。

### 4. 清单字段

```json
{
  "name": "hide-sftp-local",
  "version": "1.1.0",
  "electerm": {
    "id": "hide-sftp-local",
    "name": "Hide SFTP Local Pane",
    "description": "隐藏 sftp 面板的本地部分。",
    "version": "1.1.0",
    "type": "instance",
    "singleInstance": true,
    "styles": ["style.css"],
    "autoRun": true,
    "configs": []
  }
}
```

| 字段 | 必填 | 含义 |
| --- | --- | --- |
| `main` | 否 | 服务端脚本入口，默认 `index.js`，必须在文件夹内部。有 `styles` 或 `ui` 时可以不写 |
| `electerm.id` | 否 | widget id，**必须等于安装后的目录名**，`^[a-z0-9-]+$` |
| `electerm.name` | 否 | 列表里的标题（回退顺序 `displayName` → `name` → id） |
| `electerm.description` | 否 | 面板标题下面那行说明 |
| `electerm.version` | 否 | 标题旁边的版本号，仅显示 |
| `electerm.author` / `homepage` | 否 | 仅显示；缺省时取 `package.json` 的同名字段 |
| `electerm.type` | 否 | `once` / `instance` / `frontend`；有 `ui` 时默认 `frontend`，否则 `instance` |
| `electerm.ui` | 否 | 自带 UI 的 HTML 入口（相对路径）；设了它就变成 `frontend`，除非 `type` 另说 |
| `electerm.styles` | 否 | 由宿主应用的样式表文件，实例运行期间一直有效（§5） |
| `electerm.configs` | 否 | config 模式的表单定义（§6） |
| `electerm.action` | 否 | 提交时调用的导出名，默认 `run` |
| `electerm.submitLabel` | 否 | 提交按钮文字，默认应用的 `Submit` |
| `electerm.persist` | 否 | 记住非 password 字段的值，**默认开**，写 `false` 关闭 |
| `electerm.singleInstance` | 否 | `instance` 类型禁止起第二个实例 |
| `electerm.autoRun` | 否 | 启动时直接拉起实例 —— 给自带 UI 的 widget 用，它们没有生成的表单可以放 `autoRun` 开关 |
| `electerm.credentialProvider` | 否 | `{ get, save }`：把入口里的两个导出声明成书签表单的密码来源（§9） |

列清单**不会执行** widget 代码：元数据只来自 `package.json`，所以坏掉的 widget 会带着警告留在列表里，
而不是把整个列表弄挂。

### 5. 样式 widget —— 只有一个样式表

最省事的一种，也是「让 electerm 换个样子」现在推荐的写法：声明文件，不写脚本。

```json
{
  "name": "hide-sftp-local",
  "electerm": {
    "id": "hide-sftp-local",
    "name": "Hide SFTP Local Pane",
    "type": "instance",
    "singleInstance": true,
    "styles": ["style.css"],
    "configs": [
      { "name": "autoRun", "label": "启动时应用", "type": "boolean", "default": true }
    ]
  }
}
```

宿主做的事：

- `start()` 时按顺序读 `styles` 里的每个文件，每个前面加一行 `/* 文件名 */` 注释，再拼起来
- 结果在应用自己的文档里变成**一个** `<style data-electerm-widget="<id>">` 标签，追加到 `<head>`
  末尾，所以能盖过应用自己的规则；widget 改样式时重写这个标签，不会越堆越多
- `@import` 会被中掉 —— widget 的样式表不能在应用文档里发网络请求，和应用自定义 CSS 字段同一条规矩
- `stop()` 删掉标签；重新启动会重新读文件；实例运行时新加载的窗口，也会拿到同一份 CSS（由运行中的
  实例推导出来）
- 声明了但文件不存在、或者路径跑到文件夹外 —— 这个 widget 直接是一个带报错的坏行，导入时就知道，
  不用对着没生效的界面猜
- `styles` 只对 `instance` 类型有用：`frontend` / `once` 类型的 widget 从来不会启动，它的样式表也就
  永远不会被应用

除此之外它就是普通的 `instance` widget：有运行实例、有 Run / Stop、实例日志里有一行字节数，也支持
auto-run。上面 `configs` 里那个叫 `autoRun` 的开关就是把它放进自动运行列表的开关；
`electerm.autoRun: true` 对没有表单的 widget 起同样作用。

两个钩子让「纯 CSS」也能干以前必须写脚本的事：

- **`styles` 是运行实例的属性。** widget 停了、或者应用退出时它没在运行，就不会有 `<style>` 留下，
  过期的主题不可能比创建它的东西活得久
- **`<html>` 上有 `data-terminal-background="default|custom"`。** `default` 表示没人设过终端背景，
  也就是应用在画自带的 `electerm` 字标；`custom` 表示用户选了图片、文字、标签序号或者干脆不要。
  要替换或装饰自带字标的 widget 可以挂在这个属性上 —— `:root[data-terminal-background="default"] …`
  —— 永远不会和用户设置打架

需要在运行时改自己的 CSS（比如表单里调透明度）的样式 widget，保留脚本并调用 `api.css.apply()`，
见 §8；它自己 apply 的内容优先于清单里的 `styles`。

### 6. config 模式 —— 让 electerm 画表单

没有 HTML、没有 CSS、没有 bridge：面板由 `electerm.configs` 生成，提交时调用服务端脚本里的一个函数。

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

每行可用字段：`name`（存储键、结果字段）、`label`、`type`、`description`、`placeholder`、`required`、
`default`，以及 `choices` / `filters`。不认识的键会被丢掉 —— 清单不能往 antd 控件里塞任意 props。

**返回对象** —— action 返回什么，面板就画什么：

| 字段 | 含义 |
| --- | --- |
| `message` | 顶部一行提示；`messageType` 为 `info`（默认）/ `success` / `warning` / `error` |
| `details` | `[{ label, value, copy, secret }]`，`secret` 会打码，带眼睛和复制按钮 |
| `table` | `{ columns: [{ key, title, copy, secret }], rows: [对象], rowButtons }` |
| `buttons` | `[{ label, action, danger, primary }]` —— 会**替换**当前结果 |
| `aiConfig` | 一个**提议**：面板列出来，用户点一下才写进设置（§7） |
| `bookmarks` / `bookmarkGroups` | 一个**提议**，形状和 electerm 自己的书签导出一样，带数量列出，点了才导入 |
| `openTab` | 交给宿主开标签页；tab 会被标记 `from: widget:<id>` |

没有任何已知字段时，结果按 JSON 显示 —— 开发时很好用。

**按钮与结果栈** —— 按钮的 `action` 是服务端脚本里另一个导出的函数名。行按钮按
`action(row, formValues)` 调用，结果**压栈**并带返回箭头；普通按钮和提交按 `action(formValues)` 调用，
结果**替换**当前内容。只有 widget 模块自己的导出函数可以被调用。

**持久化** —— 非 password 的值记在应用的加密本地存储里，键为 `widget-config-<id>`；`"persist": false`
关闭这个行为。只会回填 `configs` 里声明过的键，所以后续版本删掉的字段不会以幽灵值回来。

### 7. instance 模式 —— 有开始和停止的东西

`instance` 跑一个长生命周期的东西（服务、隧道、监听器）。表单和 config 模式一样，多了生命周期：

```js
const api = require('@electerm/widget-api')

module.exports = {
  widgetRun (config, ctx) {
    let server
    return {
      instanceId: 'my-server-' + Date.now(),
      async start () {
        server = await listen(config.port)
        api.log('info', 'listening on ' + config.port)   // -> 实例日志
        return {
          serverInfo: { port: config.port, url: 'http://127.0.0.1:' + config.port },
          msg: '服务已启动'
        }
      },
      async stop () {
        await server.close()
        api.log('info', 'stopped')
      }
    }
  }
}
```

- `instanceId` 必须有，每次运行唯一
- `start()` 解析出 `{ serverInfo, msg }`：面板显示 `msg`，`serverInfo` 出现在运行实例卡片上，刷新窗口
  也不会丢
- 结果里还可以带 `aiConfig`（一个提议，见下）—— 渲染层只会看到白名单里的字段
- `start()` reject 时会记日志、停掉半启动的实例、再抛出去 → 面板显示错误
- `singleInstance: true` 禁止第二个并发实例
- **auto-run**：声明一个名为 `autoRun` 的 boolean 配置，或者清单里写 `electerm.autoRun: true`；
  实例会在 `start()` 解析后、以及每次应用启动时被拉起来

**`ctx` 和 `api` 的分工** —— 两者写的是同一份日志，`ctx` 只在 `widgetRun` 里，`api` 在模块任何地方：

| | `ctx`（`widgetRun` 的参数） | `api`（`@electerm/widget-api`） |
| --- | --- | --- |
| `log(level, ...args)` | 有 | 有 |
| `event({ type, ok, msg, from })` | 有 | 有 |
| `createProxyAgent(proxyUrl)` | 有 | 没有 |
| 其它（`css`、`secret`、`net` …） | 没有 | 有 |

`ctx.createProxyAgent('http://127.0.0.1:7890')` 对 `http(s)://` 或 `socks…://` 开头的代理返回一个
`http.Agent`（或 socks agent），其它情况返回 `undefined` —— 给需要转发 AI 流量、又得和应用走同一个
代理的 widget 用。

**日志**在 `<data dir>/widget_logs/<instanceId>.log`，在**运行实例**里可读 —— 这是看 widget 输出的
唯一方式，主进程 `console.log` 只进应用的 stdout。两个流：`log`（生命周期 + widget 自己报的，
级别 `debug`/`log`/`info`/`warn`/`error`）和 `conn`（每次连接/请求一行，用 `event` 标成功或失败）。
两个都不用的 widget 照样能跑，只是日志少。

### 8. widget 接口

`require('@electerm/widget-api')` 是 widget 服务端脚本和宿主之间唯一的门。桌面应用和 web 应用里是
同一个对象，所以 widget 只写一份。

```js
const api = require('@electerm/widget-api')
```

宿主在加载入口之前把这个模块写进 widget 自己的 `node_modules`，所以模块顶层直接 `require` 就能解析，
不需要安装任何东西；widget 仓库里自带的同名副本每次加载都会被覆盖。旁边还会写一个 `index.d.ts`，
编辑器里有补全，而真正运行的仍然是宿主自己那份实现 —— 没有一个会和实际应用版本脱节的 npm 包。

| 成员 | 作用 |
| --- | --- |
| `api.id` | widget id（也是 `electerm-widget://` 的 host） |
| `api.isWebApp` | 桌面应用里是 `false`，服务器是 web 应用时是 `true` |
| `api.platform` | `process.platform`：`darwin`、`win32`、`linux` |
| `api.capabilities` | `{ css, notify, openExternal, clipboard, dialog, secret, net }` —— **这个**宿主能做什么 |
| `api.log(level, ...args)` | 实例日志 |
| `api.event({ type, ok, msg, from })` | 一行 `conn` 记录 |
| `api.css.apply(css)` | 改应用外观；返回清洗后的 css |
| `api.css.applyFile(rel)` | 同上，但读 widget 文件夹里的文件，比如 `'style.css'` |
| `api.css.remove()` | 去掉这个 widget 的样式 |
| `api.css.get()` | 宿主当前为它应用的 css（没有就是 `''`） |
| `api.notify({ title, message })` | 系统通知；直接传字符串就是正文 |
| `api.openExternal(url)` | 系统浏览器 |
| `api.clipboard.read()` / `.write(text)` | 剪贴板 |
| `api.dialog.open(opts)` / `.save(opts)` | 原生文件对话框，选项和 Electron 的一致 |
| `api.secret.available()` / `.encrypt(text)` / `.decrypt(data)` | 系统钥匙串，进出都是 base64 字符串 |
| `api.net.resolveProxy(url)` | 系统对这个地址会用的代理，比如 `"PROXY 127.0.0.1:10808; DIRECT"` |

**调用之前先看 `capabilities`。** 宿主没有的能力会抛一条能读的错，而不是在某个不存在的模块深处炸掉：

```
widget api dialog.open is not available in the web app; use a widget UI with window.electerm.openDialog
widget api net.resolveProxy is not available on this host; …
```

**`api.css` 需要运行中的实例。** 样式属于实例，没有实例时 `apply` 会抛
`widget <id> is not running, so it has no stylesheet to change` —— config 模式的 action 改不了外观，
stop 也会清掉 widget 应用的样式。这是故意的：widget 的 css 不能比 widget 活得久。要一直生效的样式，
写进 `styles`（§5），让实例持有它。

**widget 能 `require` 什么。** Node 内置模块（`fs`、`path`、`http`、`node:crypto` …）、自己文件夹里的
文件、以及自己 `node_modules` 里带的依赖。其它一切在 require 时就被拒绝，报错里带 widget 名字和替代
方案：

```
widget hide-ai-suggestions may not require 'electron': use require('@electerm/widget-api') instead:
it is backed by electron in the desktop app and by the server in the web app
widget my-widget may not require '../lib/db': it resolves outside the widget folder (/…/app/lib/db.js)
```

这是一条**平台边界，不是沙箱**：它让桌面专属的那一面不再被顺手用到，也让失败读起来像「这个 widget
的事实」而不是「少了个模块」。它不试图关住恶意代码 —— 见 §10。

### 9. 自带 UI —— 自己写页面

表单表达不了的时候（轮询、日志面板、行内动作），把 `electerm.ui` 指向一个 HTML 文件。页面从
`electerm-widget://<id>/<文件>` 加载，跑在 sandbox iframe 里：**和应用不同源**，碰不到 `window.store`、
DOM 或 preload API。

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
| `electerm.css.apply(css)` / `.remove()` / `.get()` | | 在这个窗口里应用的样式 |
| `electerm.openDialog(opts)` | 与应用文件对话框同样的选项 | 路径数组 |
| `electerm.saveDialog(opts)` | 同上 | 选中的路径 |
| `electerm.copy(text)` | | — |
| `electerm.openExternal(url)` | | — |
| `electerm.openTab(tab)` | 类似 `{ type: 'ssh', host, port, username, password }` 的 tab 对象 | — |
| `electerm.log(...args)` | | — 带 widget id 打到应用控制台 |

全部是 JSON 可序列化的请求/响应，没有推送通道，所以实时视图要自己轮询。`updateConfig` 写的密码等值
会进与 config 模式同一份、按 widget 隔离的加密存储；`getConfig` 永远不会返回应用设置。`electerm.call`
只能调 widget 自己的导出，而且实例在跑时调的是那个实例的模块，所以和 `widgetRun` 共享的状态就是
你看到的状态。

**`electerm.css` 是客户端改外观的方式。** 不需要服务端脚本、不需要清单、也不用回 node 一侧：
改动落在用户正在看的那个文档里（上限 512KB，`@import` 被中掉）。它只在这个窗口的生命周期里有效 ——
想每次启动都生效的 widget，在清单里声明 `styles`；运行中实例的 `api.css` 则能活过刷新。

**主题** —— 宿主在初始化时把 CSS 变量挂到 `:root` 上，页面不用引应用的样式表也能长得像原生：
`--main`、`--main-dark`、`--main-darker`、`--main-light`、`--main-lighter`、`--text`、`--text-light`、
`--text-dark`、`--text-disabled`、`--primary`、`--primary-contrast`、`--info`、`--success`、`--error`、
`--warn`，外加 `color-scheme: light|dark`。

```js
const init = await window.electerm.ready
document.body.style.background = init.cssVars['--main'] || '#121214'
```

iframe 的 sandbox 是 `allow-scripts allow-same-origin allow-forms allow-modals allow-popups`。面板标题栏
有一个 reload 按钮 —— 开发循环就是「改、点 reload」，没有 HMR。

**`electerm.credentialProvider`** —— 管理密码的 widget 可以给书签表单供密码。把入口里的两个导出声明
出来，`get` 必须有，`save` 可选：

```json
{ "electerm": { "credentialProvider": { "get": "getCredentials", "save": "saveCredentials" } } }
```

只有主动开启（`usePasswordManager`，且自己还没填密码）的书签会被交出去。
`get({ type, host, port, username, title })` 返回三种之一：

- `{ pick: { login, password } }` —— 就用这个
- `{ pick: 'choose', url, entries, alternatives }` —— 让用户选；entries 是
  `[{ uuid, name, login, password? }]`，widget 可以不返回 `password`，等用户选了再用
  `{ ...target, uuid }` 问一次
- `{ pick: null }` —— 没有，按老样子提示

`save({ target, login, password, uuid })` 存一个刚验证成功的登录，或者在密码来源就是这个条目时更新它。
`get` 抛错（保险库锁着、widget 没在跑）只提示一次，然后按没有密码来源继续，不会把连接卡住。

### 10. 安全模型

一个 widget 里有两个不同的信任级别：

- **UI 页面是被关住的。** 独立 origin、sandbox iframe、固定的方法列表，宿主只回应 `source` 等于那个
  frame 的消息。它读不到你的书签和设置。
- **服务端脚本没有被关住。** 它跑在应用自己的 node 进程里：文件、网络、子进程，应用能做的它都能做。
  require 白名单限制的是**它能加载哪些模块**，不是它用 `fs`、`net` 能做什么。

所以：**装 widget = 信任它的作者** —— 和装 VS Code 扩展、装 npm 包是同一件事。只装你自己写的、或者
把入口读完的。能调 `docker` 的 widget 基本等价于 root；能读文件的 widget 能读你的私钥。

宿主强制的东西：

- 用户 widget **不能顶掉内置 id** —— 内置胜出，被忽略的文件夹在列表里带警告
- widget 可以 `require` Node 内置模块、自己的文件、自己的 `node_modules`；`electron` 和文件夹之外的
  一切在 require 时就被拒
- `@electerm/widget-api` 是通往宿主的唯一途径：句柄是冻结的、按 widget 隔离、按能力开关
- 通过 bridge 只能调用 widget 模块自己导出的函数
- widget 的样式是一个按 id 复用的 `<style>` 标签，实例停掉就删
- widget 开的 `openTab` 带 `from: widget:<id>`，而带 `from` 的 tab 不写连接历史，解出来的凭据不会进
  同步数据
- 提议（`aiConfig`、`bookmarks`）只列在宿主面板里，用户点了才生效；`aiConfig` 里没有系统提示词这一项

### 11. 例子

一个仓库一个 widget，都能直接按名字导入 —— 每个都有中英双语 README：

| 仓库 | 形态 | 说明了什么 |
| --- | --- | --- |
| [`electerm-widget-hide-sftp-local`](https://github.com/electerm/electerm-widget-hide-sftp-local) | style | 整个 widget 就是一个样式表 |
| [`electerm-widget-terminal-bg-stretch`](https://github.com/electerm/electerm-widget-terminal-bg-stretch) | style | 同上，一行只在默认主题下成立的 CSS 补丁 |
| [`electerm-widget-fatfish-watermark`](https://github.com/electerm/electerm-widget-fatfish-watermark) | instance + `api.css` | 启动时拼出来的样式表，挂在 `data-terminal-background` 上 |
| [`electerm-widget-rename-files`](https://github.com/electerm/electerm-widget-rename-files) | config | 破坏性操作怎么做安全：先预览，行按钮才真改 |
| [`electerm-widget-static-server`](https://github.com/electerm/electerm-widget-static-server) | instance | 表单 + 启停 + `serverInfo` + 访问日志 |
| [`electerm-widget-ftp-server`](https://github.com/electerm/electerm-widget-ftp-server) | instance | 同一个契约，依赖 vendor 进来 |
| [`electerm-widget-tftp`](https://github.com/electerm/electerm-widget-tftp) | instance | 一个零依赖的协议服务端：超时重传，每次传输一个 socket |
| [`electerm-widget-passbolt-search`](https://github.com/electerm/electerm-widget-passbolt-search) | config | 完整的 OpenPGP + JWT 客户端藏在五个字段后面 |
| [`electerm-widget-docker-cockpit`](https://github.com/electerm/electerm-widget-docker-cockpit) | 自带 UI | 轮询、日志面板、确认框 —— 表单表达不了的部分 |

把 `electerm/electerm-widget-hide-sftp-local` 这样的名字粘进 **Import** 就行；想改代码就 clone 仓库再
导入文件夹。它们都索引在
[electerm/electerm-widget-examples](https://github.com/electerm/electerm-widget-examples)，新 widget
先出现在那里；能直接装的在 [widgets.electerm.org](https://widgets.electerm.org)。

带依赖的那三个把 `node_modules/` 提交进仓库，原因就是上面那条，所以
`electerm-widget-static-server` clone 下来约 4MB、`electerm-widget-ftp-server` 约 1MB、
`electerm-widget-passbolt-search` 约 16MB。`electerm-widget-tftp` 是另一个极端 —— 一个依赖都没有，
约 350KB —— 也是几个里最容易从头读到尾的，路上没有 `node_modules` 挡着。
`passbolt-search/TESTING.md` 有真实账号的完整验证流程，
`node scripts/passbolt-mock-and-run.js` 可以离线证明客户端逻辑，`scripts/` 还能用 docker 起一台
一次性的 Passbolt 服务器。

### 12. 十分钟写出第一个 widget

最小的真 widget 就是一个样式表。`mkdir -p ~/widgets/hide-cursor && cd ~/widgets/hide-cursor`，
然后 `package.json`：

```json
{
  "name": "hide-cursor",
  "version": "1.0.0",
  "electerm": {
    "id": "hide-cursor",
    "name": "Hide Terminal Cursor",
    "type": "instance",
    "singleInstance": true,
    "styles": ["style.css"],
    "configs": [
      { "name": "autoRun", "label": "启动时应用", "type": "boolean", "default": true }
    ]
  }
}
```

`style.css`：

```css
.xterm .xterm-cursor {
  display: none !important;
}
```

导入这个文件夹，点 **Hide Terminal Cursor**，按 **Start**。没有 `main.js`，没有 api 调用，应用文档里
多一个 `<style>` 标签；**Stop** 就撤掉。

再给同一个文件夹加脚本和表单：加上 `"main": "main.js"`，`configs` 换成

```json
{ "configs": [
  { "name": "who", "label": "谁", "type": "string", "required": true, "default": "world" }
] }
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

重新导入（确认覆盖），打开 widget，填个名字，点 **Run**。id 必须等于安装后的目录名，所以
`electerm.id` 和文件夹名要保持一致。

### 13. 从旧契约迁移

| 以前 | 现在 |
| --- | --- |
| `require('electron').webContents.insertCSS(css)` | `api.css.apply(css)`，或者清单里的 `electerm.styles` |
| `webContents.executeJavaScript` 去开关样式 | 纯 CSS 钩子 `:root[data-terminal-background="default"]` |
| `new Notification(...).show()` | `api.notify({ title, message })` |
| `safeStorage.isEncryptionAvailable/encryptString/decryptString` | `api.secret.available/encrypt/decrypt`（base64 字符串） |
| `shell.openExternal(url)` | `api.openExternal(url)` |
| `session.defaultSession.resolveProxy(url)` | `api.net.resolveProxy(url)` |
| `clipboard.readText/writeText` | `api.clipboard.read/write` |
| `dialog.showOpenDialog/showSaveDialog` | `api.dialog.open/save` |
| `did-finish-load` 重新插入循环 | 不需要：渲染层按运行实例重建标签 |
| widget UI 里的 `window.electerm` | 没变 |

只在某个能力真的可选时才加 `api.isWebApp` / `api.capabilities` 判断；需要原生能力的 widget 应该先判断
再说清楚，而不是抛一串堆栈。

### 14. 排错

| 看到的现象 | 原因 |
| --- | --- |
| 列表里没有这个文件夹 | 没有 `package.json`，或者根本没导入 |
| 带警告图标的行，`does not match its folder name` | `electerm.id` 和复制进去的目录名不一致 —— 改目录名或改 id |
| `widget entry not found` | `main` 指向的文件不存在 |
| `style file must stay inside the widget folder` / `cannot read style.css` | `electerm.styles` 里的路径跑到文件夹外，或文件不存在 |
| `package.json is not valid JSON` | 多个逗号，或者写了注释 |
| `not a folder` / `no widget package.json` | 选的是上级目录或一个文件 |
| `widget <id> may not require 'electron'` | 这个 widget 早于这套接口 —— 移植它（§13） |
| `widget <id> may not require '../lib/x': it resolves outside the widget folder` | widget 伸手去拿应用内部模块了，必须用 `@electerm/widget-api` |
| `widget api dialog.open is not available in the web app; …` | 宿主做不到 —— 判断 `api.capabilities`，改用 UI 一侧的调用 |
| `widget <id> is not running, so it has no stylesheet to change` | 在 config 模式的 action 里或 stop 之后调了 `api.css.apply`；改成 `instance` widget，或者声明 `styles` |
| `css.apply got 600000 chars, the limit is 524288` | UI 里 `window.electerm.css.apply` 太大，把 css 拆小 |
| `Widget X does not export the function Y` | 按钮的 `action` 名字在脚本里没有对应导出 |
| `Widget X has no server script to call` | 在没有入口的 widget 的 UI 里调了 `electerm.call` |
| `unknown widget host method` | UI 调了不存在的 bridge 方法 |
| 自带 UI 一片空白 | 看控制台：第一个脚本抛错，或者 `ui` 路径写错 |
| 提示「跑起来了」但什么都没发生 | 没有 `ui` 的 `frontend` 就是 config 模式，别指望打开时调 `widgetRun` |
| `cannot import from gitee.com: only github.com and atomgit.com are supported` | 只认这两个域名，镜像链接不算 |
| `... holds 2 widgets (a, b/c); import the one you want by its folder` | 这个仓库是一个装多个 widget 的 monorepo —— 改成粘目录链接 |
| `... has more than 800 files` / `is larger than 32MB` | AtomGit 那条路径超预算了：链接指的是整个项目，不是一个 widget |
| `the host is rate limiting anonymous downloads` | AtomGit 429，等一分钟再试 |
| 从 URL 导入后立刻 `Cannot find module 'express'` | 那个仓库没提交 `node_modules`，而导入过程永远不会跑 `npm install` |

### 15. 需要知道的限制

- **碰不到应用内部代码，也没有自由 `require`。** 只有 Node 内置模块和 widget 自己的文件（含自己的
  `node_modules`）；`electron` 和文件夹之外的一切都被拒。内置的 MCP Server widget 正是因此搬不过来：
  它 `require('../mcp/server/mcp.js')`，从数据目录出发那个路径不存在。
- **白名单是边界，不是沙箱。** 它让 widget 在桌面和 web 两种构建里都能用；它不负责在一个你主动装进来
  的 widget 面前保护这台机器。
- **原生模块很麻烦。** 可以 vendor，但预编译二进制必须匹配 Electron ABI，每次升 Electron 都要重来。
  内置 SSH Server widget（`node-pty`）没有用户版的理由就在这里。
- **没有终端自动化 API。** `openTab` 只是开一个连接标签；没有「往那个终端里打字」的调用，本地标签也
  没法带 `cwd` 或命令打开。需要这个的 widget 一般是把命令复制到剪贴板。
- **没有推送给 widget UI 的事件。** bridge 是请求/响应，实时视图要轮询；服务端脚本有的是实例日志，
  没有通往页面的通道。
- **样式属于实例。** 实例一停，样式 widget 的 css 就没了；应用退出时它没在运行，就什么都没应用。
  这是设计行为，不是要绕过去的缓存问题。
- **导入即复制。** 没有热更新，也没有符号链接的开发模式：改完重新导入、确认覆盖。
- **版本耦合自负。** widget 可以假设应用自带的 node/Electron 版本，除此之外没有别的保证。要判断能力
  就看 `api.capabilities`，别看版本号。
- **依赖要跟着 widget 走。** 导入只复制文件、从不安装任何东西，所以发布出去的 widget 自带
  `node_modules`。没有 lockfile 解析、没有 registry 访问，也没法声明一个依赖让宿主去装。
