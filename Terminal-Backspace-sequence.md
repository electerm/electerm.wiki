# Terminal Backspace Sequence / 终端退格键序列

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

If Backspace fails to erase a character, open **Session toolbar → ⋮ → Terminal backspace sequence**. Choose the byte that the remote shell or device expects. **Shift+Backspace** lets you try the other byte before changing the setting.

| Choice | Byte sent | Example |
| --- | --- | --- |
| DEL (`^?`) | `0x7F` | electerm’s initial default |
| BS (`^H`) | `0x08` | Try this if **Ctrl+H** erases correctly, as on H3C Comware V5. |

The **default** label marks the byte currently selected in **Settings → Terminal → Terminal backspace sequence**. Choosing that row, or clicking the reset arrow, makes this tab follow future global changes. The touch shortcut bar’s **Bksp** button uses the same session setting.

---

## 中文

如果按退格键无法删除光标前的字符，请打开 **会话工具栏 → ⋮ → 终端 Backspace 序列**，选择远端 shell 或设备识别的字节。也可以先按 **Shift+Backspace**，试一下另一个字节是否有效。

| 选项 | 发送的字节 | 适用情况 |
| --- | --- | --- |
| DEL（`^?`） | `0x7F` | electerm 的初始默认值 |
| BS（`^H`） | `0x08` | 如果 **Ctrl+H** 能正常退格，可以选这一项。H3C Comware V5 就是一个例子。 |

标有 **默认** 的选项对应 **设置 → 终端 → 终端 Backspace 序列** 的当前值。选中它或点击重置箭头后，这个标签页会继续跟随全局设置的变化。触屏快捷栏上的 **Bksp** 键也使用当前会话的设置。
