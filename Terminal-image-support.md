# Terminal Image Support / 终端图像支持

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

## Overview

When **Support terminal image** is enabled for a bookmark, electerm renders pictures **inline in the terminal scrollback** — no SFTP download, no external viewer. It is powered by upstream `@xterm/addon-image` and speaks three protocols:

- **SIXEL** (`ESC P ... ESC \`) — the classic terminal bitmap protocol
- **iTerm inline images / IIP** (`OSC 1337`) — what `imgcat` emits
- **Kitty graphics / TGP** — partially supported (still WIP upstream)

Any program on the remote end that emits one of the three will have its output drawn as an image.

## How to enable

The option is **per bookmark** (image decoding costs memory, so only sessions that need it pay for it):

1. Edit the bookmark (bookmarks panel → right-click → edit, or create a new one).
2. **SSH** bookmarks: flip on **support terminal image** in the SSH settings section. **Local terminal** bookmarks: the same switch is in the **auth** tab.
3. Save and **reconnect**. The addon loads once at terminal creation (`src/client/components/terminal/mixins/term-init.js`):

```js
if (tab.enableTerminalImage) {
  const ImageAddon = await loadImageAddon()
  this.imageAddon = new ImageAddon({
    pixelLimit: 33554432
  })
  term.loadAddon(this.imageAddon)
}
```

`pixelLimit: 33554432` caps one image at ~32M pixels; everything else stays at addon defaults. When the toggle is off, the addon code is never even loaded.

## Try it

```bash
# SIXEL (needs chafa / lsix / ImageMagick / gnuplot with sixel term)
chafa -f sixel logo.png

# iTerm inline images (works over plain SSH, no server support needed)
imgcat ./screenshots/photo.png

# Kitty graphics
kitty +kitten icat photo.jpg
```

IIP supports PNG, JPEG, GIF and QOI (first frame only, no animation). If you see escape garbage (`^[[?1;2S`, `q#0;2;...`) instead of a picture, the toggle is off or the tab was not reconnected after flipping it.

## Notes & limits

- **Memory.** Decoding happens in JavaScript with full RGBA buffers; the 32M-pixel cap plus the addon's FIFO storage (evicted scrollback images become a placeholder pattern) keep one tab sane, but don't enable it on ten tabs of 4K screenshots. Leave it off where you don't need it.
- **Large outputs are safe.** The session server forwards chunks over 16 KB unbatched so multi-MB image sequences can't desync the parser or garble the following prompt.
- **Keyword highlighting** skips any write containing a DCS sequence (`ESC P`), so it never corrupts an in-flight SIXEL stream.
- **Cursor placement.** SIXEL (scrolling on, default) lands the cursor at the first column of the last image row (VT340 mode); IIP lands it at the next cell of the last image line.
- **Resize.** On-screen images reshape on font rescale to keep cell coverage; on terminal resize they may expand right if right-truncated, never downward if bottom-truncated.
- **Not the terminal background image.** The background setting paints a watermark behind text; this feature draws image output as terminal content (scrollback, cleared with the screen).
- **Security.** The addon enables `CSI 14/16/18 t` size reports so tools can size images to your window. Harmless on a normal dev box, but keep the toggle off if you render untrusted output.

---

## 中文

## 概述

给书签打开 **支援终端图像** 开关后，electerm 会把图片**内联渲染在终端滚动区**里——不用走 SFTP 下载，不用调外部看图软件。底层是上游 `@xterm/addon-image`，支持三种协议：

- **SIXEL**（`ESC P ... ESC \`）——经典终端位图协议
- **iTerm 内联图片 / IIP**（`OSC 1337`）——`imgcat` 输出的就是它
- **Kitty 图形 / TGP**——部分支持（上游仍在 WIP）

远端只要有程序输出其中任意一种，就会被画成图片。

## 如何开启

该选项是**按书签控制**的（图形解码消耗内存，只有需要的会话才承担）：

1. 编辑书签（书签面板 → 右键 → 编辑，或新建书签）。
2. **SSH** 书签：在 SSH 设置区打开 **支援终端图像**。**本地终端**书签：同一开关在 **auth** 选项卡。
3. 保存并**重连**。插件只在终端创建时加载一次（`src/client/components/terminal/mixins/term-init.js`），已打开的标签页必须重连：

```js
if (tab.enableTerminalImage) {
  const ImageAddon = await loadImageAddon()
  this.imageAddon = new ImageAddon({
    pixelLimit: 33554432
  })
  term.loadAddon(this.imageAddon)
}
```

`pixelLimit: 33554432` 把单张图片限制在约 3200 万像素，其余保持插件默认值。开关关闭时，插件代码连加载都不会加载。

## 试一试

```bash
# SIXEL（需要 chafa / lsix / ImageMagick / 支持 sixel 的 gnuplot）
chafa -f sixel logo.png

# iTerm 内联图片（纯 SSH 即可，服务端无需任何支持）
imgcat ./screenshots/photo.png

# Kitty 图形
kitty +kitten icat photo.jpg
```

IIP 支持 PNG、JPEG、GIF 和 QOI（只画第一帧，不支持动画）。如果看到的是转义乱码（`^[[?1;2S`、`q#0;2;...`）而不是图，说明开关没开，或开了之后标签页没有重连。

## 说明与限制

- **内存。** 解码在 JavaScript 中进行并持有完整 RGBA 缓冲；3200 万像素上限加上插件的 FIFO 存储（滚动区里被淘汰的图片显示为占位图案）能保证单个标签页安全，但别给十个看 4K 截图的标签页全打开。不需要的地方保持关闭。
- **大输出是安全的。** 会话服务对超过 16 KB 的数据块直接透传、不做合并，多 MB 的图片序列不会让解析器错位，也不会搞乱后面的提示符。
- **关键字高亮**遇到包含 DCS 序列（`ESC P`）的写入会直接跳过，永远不会污染正在传输的 SIXEL 流。
- **光标落点。** SIXEL（默认滚动开启）把光标放在图片最后一行的第一列（VT340 模式）；IIP 放在图片最后一行的下一个单元格。
- **缩放。** 屏幕上的图片在字号变化时会重塑以保持所占单元格；终端窗口缩放时，被右截断的可向右扩展，被底部截断的不会向下生长。
- **不是终端背景图。** 背景图设置是在文字后铺水印；本功能画的是终端内容输出（进滚动区、清屏会清掉）。
- **安全。** 插件默认启用 `CSI 14/16/18 t` 尺寸上报，以便工具按窗口大小出图。普通开发机上无害，但如果要渲染不可信输出，请保持关闭。
