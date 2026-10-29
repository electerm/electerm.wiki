# How to Use SSH Tunnel

**Language / 语言:** [English](#english) | [中文](#中文)

---

## English

electerm supports all four SSH tunnel modes OpenSSH offers. Add them per bookmark: bookmark editor → **SSH tunnel** tab → pick a type → fill in the host/port for the side that listens → name it → add. The tunnels come up with the session and go away with it.

| Mode in electerm | ssh equivalent | Listens on | Final connection is made from |
|---|---|---|---|
| **L→R** `forwardLocalToRemote` | `ssh -L 5000:remoteHost:6000` | your machine | the server |
| **R→L** `forwardRemoteToLocal` | `ssh -R 6000:localHost:5000` | the server | your machine |
| **-D socks** `dynamicForward` | `ssh -D 1080` | your machine | the server |
| **-R socks** `remoteDynamicForward` | `ssh -R 1080` | the server | your machine |

The last column is the part people mix up. Every mode rides the same SSH connection; what changes is which end opens the final TCP connection to the destination.

### L→R: forward a local port to the remote side (`ssh -L`)

Set local port 5000 and remote port 6000, pick **L→R**, then visiting `http://127.0.0.1:5000` returns the content of `remote-server:6000`. The remote host is resolved **by the server**, so `127.0.0.1` means the server itself, and private addresses only the server can reach work here too.

### R→L: forward a remote port to your machine (`ssh -R`)

Set remote port 6000 and local port 5000, pick **R→L**, then anything connecting to `remote-server:6000` reaches `http://127.0.0.1:5000` on your machine. Good for showing a local dev server to someone who can reach the server, or receiving a webhook.

By default the remote socket is bound to the server's loopback only. To let *other* machines reach it, set the remote host to `0.0.0.0` **and** enable `GatewayPorts yes` in the server's `sshd_config`.

### -D socks: a SOCKS5 proxy on your machine (`ssh -D`)

Pick **-D socks**, set local port 1080. Point any SOCKS5-aware app at `socks5://127.0.0.1:1080`; every connection it makes is forwarded through the SSH connection and dialled by the server, so your traffic appears to come from the server's network. Use it when the destinations are many or unknown — one proxy instead of one tunnel per port.

### -R socks: a SOCKS5 proxy on the server (`ssh -R 1080`)

Pick **-R socks**, set the remote port (and optionally the bind address, default `127.0.0.1`). The **server** listens on that port and speaks SOCKS5, but each requested destination is dialled by **your** machine, so the traffic leaves through your network.

That is the mirror image of `-D`, and it is the mode for the "only my machine has the VPN" case: the server's users point their apps at `socks5://127.0.0.1:1080` on the server, and reach whatever you can reach, without a tunnel per port.

Same binding rules as R→L: loopback on the server unless the bind address is `0.0.0.0` and `GatewayPorts yes` is set.

### Notes that apply to every mode

- The server must allow forwarding — `AllowTcpForwarding no` (or `DisableForwarding`) blocks all four modes.
- Tunnels are tied to the SSH session: close the connection and the listeners are gone. Nothing is left running in the background.
- One bookmark can hold many tunnels; a failing connection through one tunnel never takes the others down.
- electerm's socks modes speak SOCKS5. OpenSSH also answers SOCKS4 on `-D`/`-R`; if an old client only does SOCKS4, use `ssh` itself.

![Screen Shot 2023-08-03 at 11 37 32](https://github.com/electerm/electerm/assets/1641949/ae71563c-9a21-474f-841a-5831f7ecee84)
![Screen Shot 2023-08-03 at 11 37 48](https://github.com/electerm/electerm/assets/1641949/f97cc237-5076-4230-a029-3548948f916d)

*Screenshots from an older version — the type row now also lists the two socks modes.*

## 中文

electerm 支持 OpenSSH 的全部四种 SSH 隧道模式。在书签编辑器的 **SSH 隧道** 页添加：选择类型，填写监听那一侧的地址和端口，起个名字，添加即可。隧道随会话建立，也随会话关闭。

| electerm 中的类型 | 对应 ssh 参数 | 监听在 | 最终连接由谁发起 |
|---|---|---|---|
| **L→R** `forwardLocalToRemote` | `ssh -L 5000:remoteHost:6000` | 本机 | 服务器 |
| **R→L** `forwardRemoteToLocal` | `ssh -R 6000:localHost:5000` | 服务器 | 本机 |
| **-D socks** `dynamicForward` | `ssh -D 1080` | 本机 | 服务器 |
| **-R socks** `remoteDynamicForward` | `ssh -R 1080` | 服务器 | 本机 |

最后一列是最容易搞混的地方。四种模式都跑在同一条 SSH 连接上，区别只在于：最终那条 TCP 连接是从哪一端发起的。

### L→R：把本地端口转发到远端（`ssh -L`）

设置本地端口 5000、远程端口 6000，选择 **L→R**，之后访问 `http://127.0.0.1:5000` 就会得到 `remote-server:6000` 的内容。远程主机名是**由服务器解析**的，所以 `127.0.0.1` 指的是服务器自己，只有服务器能访问的内网地址也能这样用。

### R→L：把远端端口转发回本地（`ssh -R`）

设置远程端口 6000、本地端口 5000，选择 **R→L**，之后连接 `remote-server:6000` 的请求会被转到你本机的 `http://127.0.0.1:5000`。适合把本地开发服务器演示给能访问服务器的人，或接收第三方回调。

默认情况下远端只监听服务器的回环地址。想让**其他机器**也能访问，需要把远程主机填成 `0.0.0.0`，并在服务器的 `sshd_config` 中开启 `GatewayPorts yes`。

### -D socks：在本机开一个 SOCKS5 代理（`ssh -D`）

选择 **-D socks**，设置本地端口 1080。把支持 SOCKS5 的程序指向 `socks5://127.0.0.1:1080`，它的每个连接都会经 SSH 连接转发、由服务器发起，所以在对方看来流量来自服务器的网络。目标很多或事先不确定时用它，一个代理顶一堆端口转发。

### -R socks：在服务器上开一个 SOCKS5 代理（`ssh -R 1080`）

选择 **-R socks**，设置远程端口（可选绑定地址，默认 `127.0.0.1`）。**服务器**在该端口上监听并说 SOCKS5，但每个请求的目标都由**你本机**发起连接，流量从你的网络出去。

它和 `-D` 正好相反，专治"只有我这台机器有 VPN"：服务器上的程序把代理指向 `socks5://127.0.0.1:1080`，就能访问你这边能访问的一切，不用一个端口配一条隧道。

绑定规则和 R→L 一样：默认只有服务器回环可访问，要让别的机器用，绑定地址填 `0.0.0.0` 并开启 `GatewayPorts yes`。

### 所有模式通用的注意事项

- 服务器必须允许转发：`AllowTcpForwarding no`（或 `DisableForwarding`）会让四种模式全部失效。
- 隧道绑定在 SSH 会话上：连接断开，监听随之消失，不会在后台留下任何进程。
- 一个书签可以放多条隧道；其中一条连接出错只影响那一条，不会影响其他隧道。
- electerm 的 socks 模式只支持 SOCKS5。OpenSSH 在 `-D`/`-R` 上还支持 SOCKS4，如果老客户端只会 SOCKS4，请直接用 `ssh`。

![Screen Shot 2023-08-03 at 11 37 32](https://github.com/electerm/electerm/assets/1641949/ae71563c-9a21-474f-841a-5831f7ecee84)
![Screen Shot 2023-08-03 at 11 37 48](https://github.com/electerm/electerm/assets/1641949/f97cc237-5076-4230-a029-3548948f916d)

*截图为旧版本，类型一行现在还会显示两种 socks 模式。*
