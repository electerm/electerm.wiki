# Custom CSS examples(自定义CSS样例)

## How to apply these(如何应用这些样式)

Paste the CSS into the [Custom CSS widget](https://github.com/electerm/electerm-widget-custom-css): **Settings → Widgets → Import**, then `electerm/electerm-widget-custom-css`. Its preset dropdown lists every example on this page, and the CSS box takes your own rules; with *Apply on launch* on, the stylesheet is re-applied at every start.

(把 CSS 贴进 [Custom CSS 插件](https://github.com/electerm/electerm-widget-custom-css)：**设置 → 插件 → 导入**，然后 `electerm/electerm-widget-custom-css`。它的预设下拉里已经有本页所有示例，CSS 输入框可以写自己的规则；打开 *Apply on launch* 后每次启动都会自动重新应用。)

Two things to know before you paste(贴之前要知道两点):

- The stylesheet applies to the whole window, so a rule that hides the widgets panel hides the button that would undo it. Recovery: quit electerm and delete `<data dir>/widgets/custom-css/`(样式作用于整个窗口，把插件面板藏起来的规则会连撤销它的按钮一起藏起来；恢复办法：退出 electerm，删掉 `<data dir>/widgets/custom-css/`)
- `@import` rules are stripped before the CSS is applied(应用前会剥掉 `@import`) — a stylesheet applied this way must not fetch anything.

To set terminal background image stretch to 100% instead of cover mode(将终端背景图片设置为拉伸至100%，而不是封面模式。)

```css
#container .session-batch-active .xterm-screen::before{background-size: 100% 100% !important;}
```

To hide local section in sftp panel(隐藏sftp面板的本地部分):

```css
/* Hide the local section */
.sftp-local-section {
  display: none !important;
}

/* Expand the remote section to full width */
.sftp-remote-section {
  width: 100% !important;
  left: 0 !important;
}

/* Ensure the parent container adjusts */
.sftp-wrap {
  display: block;
}
```

To swap the local and remote sections in sftp panel(交换sftp面板的本地和远程部分):

```css
.term-sftp-box .sftp-wrap {
  display: flex !important;
  flex-direction: row;
}

.term-sftp-box .sftp-section {
  flex: 1;
  position: static;
}

/* Optionally, if you want to adjust the inner layout */
.sftp-remote-section {
  order: 1 !important;
}

.sftp-local-section {
  order: 2;
}
```

To hide AI suggestion menu(隐藏AI建议菜单):

```css
.terminal-suggestions-sticky {
  display: none;
}
```

To always show terminal above sftp in split view, instead of only when the window is narrow(分屏时始终上下排列终端和sftp，而不是仅在窗口较窄时):

```css
/* 1. the splitter stacks instead of sitting side by side */
.term-sftp-box > .ant-splitter-horizontal {
  flex-direction: column !important;
}

/* 2. panels become full-width halves (their flex-basis is px, set by JS) */
.term-sftp-box > .ant-splitter-horizontal > .ant-splitter-panel {
  flex: 1 1 0 !important;
  width: 100% !important;
  max-width: 100% !important;
}

/* 3. the gutter becomes a 1px rule; dragging is meaningless once sizes are pinned */
.term-sftp-box > .ant-splitter-horizontal > .ant-splitter-bar {
  flex: none !important;
  width: 100% !important;
  height: 1px !important;
  background: var(--main-darker);
}
.term-sftp-box > .ant-splitter-horizontal > .ant-splitter-bar .ant-splitter-bar-dragger {
  display: none !important;
}

/* 4. terminal fills its pane instead of the px box JS computed for a side-by-side split */
.term-sftp-box > .ant-splitter-horizontal .terms-box,
.term-sftp-box > .ant-splitter-horizontal .term-wrap {
  width: 100% !important;
  height: 100% !important;
}

/* 5. same for the sftp pane - every wrapper in the chain must pass height down */
.term-sftp-box > .ant-splitter-horizontal .sftp-wrap,
.term-sftp-box > .ant-splitter-horizontal .sftp-section,
.term-sftp-box > .ant-splitter-horizontal .sftp-section > .ant-spin-nested-loading,
.term-sftp-box > .ant-splitter-horizontal .sftp-section > .ant-spin-nested-loading > .ant-spin-container {
  height: 100% !important;
}
.term-sftp-box > .ant-splitter-horizontal .sftp-panel {
  height: 100% !important;
  display: flex !important;
  flex-direction: column !important;
}
.term-sftp-box > .ant-splitter-horizontal .sftp-panel > *:not(.file-list) {
  flex: none !important;
}
.term-sftp-box > .ant-splitter-horizontal .file-list {
  flex: 1 1 auto !important;
  min-height: 0 !important;
}
.term-sftp-box > .ant-splitter-horizontal .sftp-table {
  height: 100% !important;
  display: flex !important;
  flex-direction: column !important;
}
.term-sftp-box > .ant-splitter-horizontal .sftp-table > *:not(.sftp-table-content) {
  flex: none !important;
}
.term-sftp-box > .ant-splitter-horizontal .sftp-table-content {
  flex: 1 1 auto !important;
  height: auto !important;
  min-height: 0 !important;
}
```

Notes:

- The two panes are always split 50/50 in this mode, and the divider is no longer draggable — the split direction is decided in JavaScript, so the drag handle is hidden rather than left broken.
- This only applies once split view is on. Toggle it with the split view icon in the session toolbar.
- If a session was already open when you saved this, resize the window (or toggle split view off and on) once so the terminal re-fits to its new size.
