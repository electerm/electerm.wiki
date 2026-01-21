# Warning About SFTP Follow SSH Path Function

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

![Screen Shot 2024-08-09 at 16 55 34](https://github.com/user-attachments/assets/99ab80bb-7106-41f7-b59e-884a435ddb0b)

**sftp follow ssh path function is a experimental feature, which has some known issues, please turn it off when anything wrong happens**

When sftp follow ssh path enabled, would send hidden command in terminal `echo "=__+__$PWD"` after every enter key, to get current path, so would cause some problem, like input password or other situation not working right

## 中文

![Screen Shot 2024-08-09 at 16 55 34](https://github.com/user-attachments/assets/99ab80bb-7106-41f7-b59e-884a435ddb0b)

**SFTP跟随SSH路径是一个试验性质的功能，存在很多固有缺陷，如果使用中发现任何问题，切换为关闭状态即可**

当启用 SFTP 跟随 SSH 路径时，每次在终端按下回车键后会发送隐藏命令 `echo "=__+__$PWD"` 来获取当前路径，这可能会导致一些问题，例如输入密码或其他情况无法正常工作。