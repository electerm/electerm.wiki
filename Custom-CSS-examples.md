# Custom CSS examples

To hide local section in sftp panel:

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

To swap the local and remote sections in sftp panel:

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

----

# 自定义CSS样例

隐藏sftp面板的本地部分：

```css
/* 隐藏本地部分 */
.sftp-local-section {
  display: none !important;
}

/* 扩展远程部分到全宽 */
.sftp-remote-section {
  width: 100% !important;
  left: 0 !important;
}

/* 确保父容器调整 */
.sftp-wrap {
  display: block;
}
```

交换sftp面板的本地和远程部分：

```css
.term-sftp-box .sftp-wrap {
  display: flex !important;
  flex-direction: row;
}

.term-sftp-box .sftp-section {
  flex: 1;
  position: static;
}

.sftp-remote-section {
  order: 1 !important;
}

.sftp-local-section {
  order: 2;
}
```
