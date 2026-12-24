# FTP passive mode (PASV and EPSV) / FTP 被动模式（PASV 和 EPSV）

**Language / 语言** [English](#english) | [中文](#中文)

---

## English

If you can log in to an FTP server but opening a folder or transferring a file fails, check the two passive mode switches in your **FTP bookmark**. Both are **off by default**. Leave them off if everything works.

### Which switches should I turn on?

| What you see | Ignore PASV IP | Skip EPSV (IPv4) |
|---|---|---|
| Folders open and files transfer normally | Off | Off |
| The error says `PASV returned another host`, often with `127.0.0.1` | On | Off |
| EPSV connections time out or get refused, but PASV works | Off | On |
| EPSV is unreliable and PASV returns the wrong IP | On | On |

### How to apply and check the settings

1. Edit the **FTP** bookmark for the affected server. Find **Ignore PASV IP** and **Skip EPSV (IPv4)** below **Secure**.
2. Set the switches using the table above and click **Save and connect**.
3. Open a remote folder and download a small file. **Test connection** checks login only, so it can succeed even when the file list fails to load.

The switches apply to direct IPv4 connections over FTP and FTPS. IPv6 uses EPSV. A bookmark or global proxy disables both switches. SFTP uses a different protocol.

### What do PASV and EPSV do?

FTP uses one connection for login and commands. To list a folder, upload or download a file, electerm opens a separate data connection. In passive mode, the server tells electerm where to connect.

- **EPSV** (extended passive mode) returns only a port. Electerm uses the IP of the server you logged in to. Electerm normally tries EPSV first. **Skip EPSV (IPv4)** goes straight to PASV.
- **PASV** (passive mode) returns an IPv4 address and a port. Electerm normally checks that the address matches the server you logged in to. **Ignore PASV IP** keeps the port and uses the login server’s IP, even if the reply gives a different address.

For example, a server behind a router might reply with `127.0.0.1:40007`. On your computer, `127.0.0.1` means your own machine. **Ignore PASV IP** sends the data connection to port `40007` on the FTP server instead. Keep the bookmark’s login port unchanged.

If transfers still fail, ask the server administrator to check the advertised address and whether the full passive port range is reachable through the firewall or router.

---

## 中文

如果能登录 FTP 服务器，但打不开远程目录，或上传、下载文件失败，可以检查 **FTP 书签**里的两个被动模式开关。两个开关**默认关闭**。如果使用正常，保持默认设置即可。

### 应该打开哪个开关？

| 遇到的情况 | 忽视 PASV IP | 跳过 EPSV (IPv4) |
|---|---|---|
| 浏览目录和传输文件都正常 | 关 | 关 |
| 报错包含 `PASV returned another host`，常见地址为 `127.0.0.1` | 开 | 关 |
| EPSV 连接超时或被拒绝，但 PASV 正常 | 关 | 开 |
| EPSV 时好时坏，PASV 返回的 IP 也不正确 | 开 | 开 |

### 如何设置和验证

1. 编辑对应服务器的 **FTP** 书签，在 **Secure** 下方找到 **忽视 PASV IP** 和 **跳过 EPSV (IPv4)**。
2. 按上表设置开关，点击 **保存并连接**。
3. 打开一个远程目录，再下载一个小文件。**测试连接**只验证登录，即使测试成功，也可能无法加载文件列表。

这两个开关适用于通过 IPv4 直连的 FTP 和 FTPS。IPv6 使用 EPSV。使用书签代理或全局代理时，两个开关都会变灰。SFTP 使用另一种协议，不受影响。

### PASV 和 EPSV 有什么区别？

FTP 使用一条连接登录和发送命令。列出目录、上传或下载文件时，electerm 会另外建立数据连接。在被动模式下，服务器会告诉 electerm 应该连接到哪里。

- **EPSV**（扩展被动模式）只返回端口，electerm 沿用登录时连接的服务器 IP。默认优先尝试 EPSV。打开 **跳过 EPSV (IPv4)** 后，electerm 会直接使用 PASV。
- **PASV**（被动模式）返回 IPv4 地址和端口。默认情况下，electerm 会检查该地址是否与登录时连接的服务器 IP 一致。打开 **忽视 PASV IP** 后，electerm 只取返回的端口，始终沿用登录时连接的服务器 IP。

例如，路由器后面的服务器可能返回 `127.0.0.1:40007`。在你的电脑上，`127.0.0.1` 指向本机。打开 **忽视 PASV IP** 后，electerm 会连接到 FTP 服务器的 `40007` 端口。书签里的登录端口保持不变。

如果仍然无法传输文件，请联系服务器管理员，检查服务器返回的 IP 是否正确，并确认防火墙或路由器允许访问整个被动模式端口范围。
