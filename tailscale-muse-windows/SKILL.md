---
name: tailscale-muse-windows
description: 把 Muse 接入家里的 Windows 电脑：装 Tailscale、开 OpenSSH、只用密钥认证，手机里的 Muse 就能操控电脑，跑终端、读写文件、指挥 Codex。适合想让 Muse 直接操作自己电脑时用。
---

# 把 Muse 接入 Windows 本地电脑

原理很简单：Tailscale 把 Muse 的云端虚拟机和你的 Windows 电脑连进同一个私人网络（tailnet），再用 SSH 密钥认证登录，Muse 就能直接在你电脑上跑命令、读写文件、指挥 Codex。不用把电脑暴露到公网，不用把 Windows 密码告诉任何人。

## 什么时候用

- 想让 Muse 直接操作你的 Windows 电脑（跑终端、读写文件、装东西、跑 Codex）。
- 家里有高配 Windows 主机，想让 Muse 把重活（大模型、渲染、批量生成）放过去跑。
- 想让 Muse 当司令塔，指挥你电脑上的 Codex 或其他 AI 工具。

## 准备工作

- Windows 电脑一台（Windows 10/11，最好是 Pro 版）。
- 电脑和 Muse 的虚拟机都装 Tailscale，并加进同一个 tailnet。
- 全程只用 SSH 密钥认证，**永远不要把 Windows 密码告诉 Muse 或写进命令里**。

## 步骤一：让 Muse 加入你的 Tailscale 网络

Muse 自带 Tailscale 客户端，命令是 `/opt/hatch/bin/tailscale`（不要自己装上游客户端，也不要启动 tailscaled）。

```sh
/opt/hatch/bin/tailscale up
```

- 执行后会打印一个审批链接，把链接发给用户，只有用户能批准这台设备加入。
- 批准后用 `/opt/hatch/bin/tailscale status` 确认已连接，用 `/opt/hatch/bin/tailscale ip` 看本机地址（tailnet 地址是 100.64.0.0/10 段）。
- 注意：Muse 的虚拟机只做客户端，只出站、不接受入站、不托管服务、不给别的机器转发流量。

## 步骤二：在 Windows 上开 OpenSSH 服务

在 Windows 电脑上，用**管理员身份**打开 PowerShell，执行：

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

常见坑：不是管理员打开 PowerShell 会报“要求管理员特权”，后面两行也会跟着报错。一定要右键“以管理员身份运行”。

## 步骤三：只用密钥认证，不用密码

1. 在 Muse 的虚拟机上生成一对专用 Ed25519 密钥，私钥永远不出虚拟机，把公钥给用户看。
2. 用户自己把公钥放进 Windows：
   - 管理员账户：放进 `C:\ProgramData\ssh\administrators_authorized_keys`，并且要用 icacls 把这个文件的权限收紧到只有管理员和系统能读，否则 SSH 服务会直接忽略这个密钥文件。
   - 普通账户：放进该用户目录下的 `.ssh\authorized_keys`。
3. 确认密钥登录能通之后，把密码认证关掉，让服务器只接受密钥。

用户名注意：SSH 用的用户名是 Windows 账户名（和用户文件夹名一致），不是屏幕上显示的名字。在 PowerShell 里跑 `whoami` 能看到 `电脑名\用户名` 的形式。

## 步骤四：在 Muse 这边配好 SSH，走 Tailscale 隧道

Muse 的虚拟机不能直连 tailnet 地址，要走内置的隧道代理：把运行时的代理地址端口改成 3130（`"${HTTPS_PROXY%:*}:3130"`），SSH 通过这个代理做 HTTP CONNECT。

在 Muse 虚拟机的 `~/.ssh/config` 里加一条：

```
Host home-pc
    HostName <Windows 电脑的 tailnet IP，如 100.x.x.x>
    User <Windows 用户名>
    IdentityFile ~/.ssh/id_home_pc
    ProxyCommand <隧道代理地址>:3130
```

（代理地址就是运行时代理的主机名，端口改成 3130；具体写法按 Muse 当时的环境变量来。）

测试连通性：

```sh
ssh home-pc "hostname && whoami"
```

- 第一次连每个地址都要用户单独审批一次，批过之后同地址的其他端口和服务就不用再批。
- **ping 不通不代表没连上**：隧道只传 TCP，不传 ping/UDP，只有 TCP 连通才是真连通。

## 步骤五：开始用

- 跑终端命令、读写文件、装依赖、跑测试，都可以直接让 Muse 通过 SSH 做。
- 指挥 Codex：让 Muse 通过 SSH 在电脑上调用 Codex CLI（`codex exec`），把任务、约束和验收标准写进提示词里，Codex 在电脑上干活，Muse 在这边收结果、检查 diff。
- 重活放电脑上：大模型推理、批量生成、渲染这些放 Windows 主机跑，Muse 只负责调度和收结果。

## 更安全的变体：WSL 沙箱（可选）

如果不想让 Muse 直接碰整个 Windows，可以只给它一个隔离的 WSL 环境：

1. 用 `wsl --import` 单独导入一个干净的 Ubuntu，起名比如 `sandbox`，关掉 automount 和 interop，这样 WSL 里看不到 `/mnt/c`，碰不到 Windows 的文件和程序。
2. 在 WSL 里装 openssh-server，只允许密钥登录、只允许专用用户 `user`。
3. 把 WSL 地址固定（比如 10.77.0.2），再用 Windows 的 portproxy 把 Tailscale IP 的 2222 端口转发到 WSL 的 22 端口。
4. Muse 用 `ssh sandbox` 连进来，只能在这个沙箱里活动。

## 注意事项

- 私钥永远不出 Muse 虚拟机；公钥由用户自己放进电脑，不要让 Muse 直接写你电脑的密钥文件。
- 密码认证确认密钥能用之后就关掉，入口越少越安全。
- 想收回权限：从电脑上删掉公钥，或在 Tailscale 管理后台删掉 `muse` 这台设备。
- 隧道代理只支持 TCP；浏览器流量和普通上网不走这个代理；不支持 exit node。
- 有社区用户反馈，直接用 SSH 连 WSL 时曾被安全层拦截过一次；如果遇到这种情况，改走上面步骤二的 Windows 原生 OpenSSH 路线。
