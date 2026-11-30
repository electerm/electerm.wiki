# Disable Wrap / 禁用换行

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

Open **Session toolbar → ⋮ → Disable wrap** to change how this terminal displays long lines. The setting takes effect on the next characters printed.

With wrapping enabled, a character that would fall beyond the right edge starts a new screen row. With wrapping disabled, the cursor stays in the last column and further characters can overwrite that cell. A newline from the program still starts a new line.

This can make a wide table easier to scan when you care about the first few columns. Widen the terminal or turn wrapping back on and print the table again to see the remaining columns. Clear **Disable wrap** to restore wrapping for this session.

---

## 中文

打开 **会话工具栏 → ⋮ → 禁用换行**，即可改变当前终端显示长行的方式。设置对接下来输出的字符立即生效。

默认情况下，一行写满后，下一个字符会显示在下一行。勾选 **禁用换行** 后，光标会停在最右一列，后续字符可能覆盖这一格。程序主动输出换行符时，终端仍会换行。

例如，查看宽表格时，如果只关心前几列，可以暂时禁用换行，让每条记录占一行。要查看后面的列，可以拉宽窗口，或取消勾选后重新输出表格。
