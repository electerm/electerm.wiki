# Shift+Enter Sequence / Shift+Enter 发送序列

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

Open **Session toolbar → ⋮ → Shift+Enter** to choose what this key combination sends in a local, SSH, Telnet or serial terminal. The receiving program decides how to interpret those bytes.

| Choice | Bytes | Meaning |
| --- | --- | --- |
| LF | `0x0A` | Line feed. This is the initial default. |
| CR | `0x0D` | Carriage return |
| CRLF | `0x0D 0x0A` | Carriage return followed by line feed |

For Telnet and serial connections, also check the bookmark’s **TX line ending**. Its default **CR** setting passes the chosen sequence through. Setting TX to **LF** or **CRLF** converts outgoing line endings, including Shift+Enter. For example, Shift+Enter set to LF with TX set to CRLF sends `0x0D 0x0A` to the device.

Use **Settings → Terminal → Shift+Enter** to define a global sequence. It also accepts custom text and escapes such as `\n`, `\r` and `\t`. In the session menu, the **default** label identifies the global choice. A custom sequence appears as **default**. Select it or use the reset arrow to follow the global setting again.

---

## 中文

打开 **会话工具栏 → ⋮ → Shift+Enter**，即可选择在本地终端、SSH、Telnet 或串口会话中按下这个组合键时发送的内容。接收程序决定如何解释这些字节。

| 选项 | 字节 | 含义 |
| --- | --- | --- |
| LF | `0x0A` | 换行，初始默认值 |
| CR | `0x0D` | 回车 |
| CRLF | `0x0D 0x0A` | 先回车，再换行 |

使用 Telnet 或串口时，还要看书签中的 **TX line ending**（发送行尾）。它的默认值 **CR** 会原样发送所选序列。设为 **LF** 或 **CRLF** 时，发出的行尾会统一转换，Shift+Enter 也受影响。例如，Shift+Enter 选 LF、TX 选 CRLF，设备最终收到的是 `0x0D 0x0A`。

在 **设置 → 终端 → Shift+Enter** 中可以设置全局值，也可以输入自定义文本，支持 `\n`、`\r`、`\t` 等转义写法。会话菜单用 **默认** 标出当前全局选项。自定义序列会单独显示为 **默认**。选择该项或点击重置箭头，即可恢复跟随全局设置。
