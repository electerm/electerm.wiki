# Serial port control panel / 串口控制面板

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

A serial bookmark (the bookmark form with type `serial`) opens a tab with a sliders icon in the session toolbar. The icon opens the serial panel: the control lines of the port, the view of what the device sent, and a raw byte sender. On a phone the icon sits in the **…** menu and the panel opens as a dialog.

The panel is about the port itself, not about the terminal. Baud rate, data bits, parity, stop bits and flow control are bookmark settings; everything below belongs to the open tab and is not saved.

### Control lines

- **DTR** — an output line you control. Highlighted: asserted. Many boards (Arduino, ESP32, some development kits) reset or enter the bootloader when DTR changes, so expect the device to restart when you click it. Electerm asserts DTR and RTS when the port opens.
- **RTS** — the other output line. If the bookmark enables **RTS/CTS flow control**, the driver may own this line and ignore the button; the session keeps working.
- **Break** — a pulse, not a switch. The line is held low for about 250 ms and released, so it cannot be left on. Use it to interrupt a running device, drop into a router console, or wake a bootloader. No data is sent.
- **CTS / DSR / DCD** — inputs from the device, read-only. A green dot means asserted; hover it for the state in words. The port has no change event for these, so the panel polls them about every 300 ms while the tab is active.

All of these stay in the tab: a new session starts from the port defaults again.

### View of received data

- **ASCII / HEX / DEC / BIN** — ASCII shows the bytes as they arrive. HEX and DEC draw 16 bytes per line, BIN draws 8, and the whole buffer received so far is redrawn in the new format. The terminal scrollback is kept, so text you already read as ASCII stays reachable.
- **ASCII column** — adds the text of each byte to the right of the HEX / DEC / BIN numbers (dots for non printable bytes). Off in ASCII mode.
- **Frame start** — every occurrence of this byte begins a new line. **Frame stop** — the line ends right after it. Tick the box, type one byte (`10`, `0xFF`), press Enter. Both work in ASCII mode too, as plain line breaks. This is for protocols with a header or delimiter, such as 0x7E for HDLC-like framing or STX / ETX.
- **Byte cursor** — in HEX / DEC / BIN the arrow keys move a highlight over the received bytes instead of being sent to the device. The first key puts it on the newest byte, up and down keep the column and stay within the lines on screen. The last line of the panel prints the byte under the cursor as number, hex, decimal, binary and character.

The received bytes are kept in memory (the last ~256 KB), which is what makes a change of view need no reconnect.

### Send

Pick the format of the input, type the bytes, press Enter:

- **HEX**: `1B 41 0D`, `0x1B,0x41`, `1B410D`
- **DEC**: `27 65 13`
- **BIN**: `00011011 01000001`
- **ASCII**: text, with `\r`, `\n`, `\t`, `\\` and `\xHH`

Bytes go straight to the port, without the bookmark's **tx line ending**. That is what binary protocols need, and the reason **Send** does not behave like typing in the terminal.

---

## 中文

串口书签（书签表单中类型为 `serial`）打开的标签页，工具栏里有一个滑杆图标。点开它就是串口面板：端口控制线、接收数据的显示方式、以及原始字节发送。手机上这个图标在 **…** 菜单里，面板以对话框打开。

面板管的是端口本身，不是终端。波特率、数据位、校验、停止位、流控都在书签设置里；下面是当前标签页的状态，不会写回书签。

### 控制线

- **DTR** —— 由你控制的输出线，按钮高亮即为已置位（asserted）。很多板子（Arduino、ESP32、部分开发板）在 DTR 变化时会复位或进入 bootloader，点它设备可能重启。打开端口时 Electerm 会把 DTR 和 RTS 置位。
- **RTS** —— 另一条输出线。如果书签里开了 **RTS/CTS 流控**，这条线归驱动管，按钮可能不生效，但会话照常工作。
- **Break** —— 是脉冲不是开关：线路拉低约 250 ms 后自动释放，不会一直保持。用来打断正在运行的设备、进入路由器控制台、或唤醒 bootloader。不会发送任何数据。
- **CTS / DSR / DCD** —— 设备过来的输入线，只读。绿点表示已置位，鼠标悬停可看文字状态。这几条线没有变化事件，面板在标签页活跃时约每 300 ms 轮询一次。

以上状态只在当前标签页有效，重连后回到端口默认值。

### 接收数据的显示

- **ASCII / HEX / DEC / BIN** —— ASCII 按原样显示。HEX 和 DEC 每行 16 字节，BIN 每行 8 字节，切换后会把已经收到的数据整体重画。终端滚动历史保留，之前看过的 ASCII 文本仍可回看。
- **ASCII column** —— 在 HEX / DEC / BIN 右侧加一列每个字节对应的字符（不可打印的显示为点）。ASCII 模式下不可用。
- **Frame start** —— 每遇到这个字节就另起一行；**Frame stop** —— 遇到它该行立即结束。勾选后输入一个字节（`10`、`0xFF`），回车生效。ASCII 模式下同样有效，表现为换行。适合有帧头或分隔符的协议，例如 0x7E 之类的 HDLC 帧、STX / ETX。
- **字节光标** —— 在 HEX / DEC / BIN 下，方向键移动的是接收数据上的高亮，不会发送给设备。第一次按键落在最新字节上，上下键保持列位置，且只在屏幕内的行之间移动。面板最后一行显示光标处的字节：序号、十六进制、十进制、二进制和字符。

收到的字节会留在内存里（最近约 256 KB），所以切换显示方式不需要重连。

### 发送

选择输入格式，输入字节，回车：

- **HEX**：`1B 41 0D`、`0x1B,0x41`、`1B410D`
- **DEC**：`27 65 13`
- **BIN**：`00011011 01000001`
- **ASCII**：文本，支持 `\r`、`\n`、`\t`、`\\`、`\xHH`

字节直接写入端口，不经过书签里的 **tx line ending**。二进制协议需要这样，这也是 **Send** 和在终端里打字表现不同的原因。
