---
title: "Windows 下代理报错（os error 10061）通用排查手册：以 Codex / AI 客户端为例"
description: "开了 TUN 代理，浏览器正常但 Codex、Claude Code、Git、npm 仍报 os error 10061？按应用私有配置、环境变量、系统代理、TUN 链路四层排查，附 PowerShell 命令与真实复盘"
date: 2026-12-08
tags: ["Windows", "代理", "故障排查", "PowerShell"]
categories: ["学习笔记"]
draft: false
---

> **适用场景**：Windows 下开启代理软件的 **TUN 模式**（如 Clash Verge / Mihomo、sing-box、v2rayN 等）后，浏览器访问外网正常，但 OpenAI Codex、Claude Code、Cursor、Git、Python / Node / Rust 等客户端或命令行工具频繁报连接失败或 `os error 10061`（目标计算机积极拒绝）。

## 0. 30 秒快速定位清单

如果你正在排障，可以直接按以下顺序核对，绝大多数 `10061` 都能在 2 分钟内定位：

1. **看环境变量**：检查用户级与系统级是否存在失效的 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`。
2. **看系统代理与 WinHTTP**：确认 Windows 系统代理已关闭，且 WinHTTP 未残留旧端口。
3. **看应用私有配置（最易遗漏）**：排查工具专属配置文件（如 `.codex\.env`、`.gitconfig`、`.npmrc`、`pip.ini`、项目 `.env` 或 IDE 代理设置）。
4. **做独立连通性测试**：用 `curl.exe` 验证底层 TUN 链路本身是否通畅。
5. **彻底重启进程**：修改配置后必须新开终端，并彻底结束目标程序及其后台子进程。

***

## 1. 典型故障现象

以一次真实排查为例：

- **运行环境**：Windows + Windows PowerShell 5.1 + Clash Verge（已开启 TUN 模式）
- **故障客户端**：Windows 版 OpenAI Codex 桌面端（MSIX 安装包 `OpenAI.Codex_*`，包含前端进程 `ChatGPT.exe` 与后端核心进程 `codex.exe`）
- **报错表现**：浏览器及其他软件网络访问正常；Codex 发送消息时持续提示 `Reconnecting... waiting for network`、`Connection failed: error sending request`，重试耗尽后报错：

```text
stream disconnected before completion: 由于目标计算机积极拒绝，无法连接。 (os error 10061)
```

***

## 2. 报错机理分析

### 2.1 `os error 10061` 意味着什么

`os error 10061` 对应 Windows Winsock 错误码 `WSAECONNREFUSED`。在 TCP 层，这代表客户端发出连接请求（`SYN`）后，目标主机明确返回了拒绝响应（`RST`）。

靠错误码即可迅速区分故障方向，避免在节点质量上浪费时间：

- **连接超时（`10060`）或中途重置（`10054`）**：通常发生在公网链路、代理节点异常或防火墙丢包。
- **积极拒绝（`10061`）**：几乎总是因为客户端正在连接**本机回环地址（`127.0.0.1` 或 `::1`）上一个当前无人监听的端口**。

`stream disconnected before completion` 则是上层客户端对流式响应中断的提示：连接在建立或读取完整流之前即失败。

### 2.2 为什么浏览器正常，只有开发工具 / AI 客户端报错

开启代理软件的 **TUN 模式**后，流量接管发生在操作系统的三层网络接口（虚拟网卡）。

- **浏览器**：在未开启系统代理时，直接向目标域名发起外网连接，数据包正常路由进 TUN 虚拟网卡，由代理内核转发。
- **开发工具 / AI 客户端**：底层网络库（如 Rust `reqwest`、Node `undici`、Python `httpx`/`requests`、Go `net/http`）通常会优先读取**应用私有配置**与**环境变量**。只要任意一处残留了旧代理端口（如 `http://127.0.0.1:7890` 或 `http://127.0.0.1:12450`），请求就会被显式发往本机回环接口（Loopback），**根本不会进入 TUN 网卡**，进而因端口无人监听直接触发 `10061`。

***

## 3. Windows 下代理配置的生效层级

客户端发起 HTTP / HTTPS / WebSocket 请求时，配置影响路径大致按以下优先级生效（**越靠上越容易覆盖底层网络行为**）：

| 层级 | 配置位置 | 典型作用范围 | 常见残留风险 |
| --- | --- | --- | --- |
| 1. 应用私有配置 | 如 `%USERPROFILE%\.codex\.env`、`config.toml`、`~/.gitconfig`、`~/.npmrc`、项目 `.env`、IDE 内置代理 | 仅对应应用及其子进程 | 切换代理工具后最易遗忘；**清空系统环境变量也无法清除该层配置** |
| 2. 进程环境变量 | `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`、`NO_PROXY`（用户级 / 系统级） | CLI 工具及 Rust / Node / Python / Go 等开发生态 | 修改后仅对**新启动进程**生效，已打开的窗口与后台常驻进程仍沿用旧值 |
| 3. 系统代理（WinINet / WinHTTP） | 注册表 `Internet Settings`（WinINet）；`netsh winhttp`（WinHTTP） | 浏览器、部分桌面软件及 Windows 系统服务 | 旧代理软件异常退出时可能残留 `ProxyEnable = 1` 或 WinHTTP 静态代理 |
| 4. 三层虚拟网卡（TUN） | Clash Verge / sing-box / v2rayN 的 TUN 模式 | 操作系统级出站流量 | 若第 1–3 层把流量指向了无效的 `127.0.0.1` 端口，请求不会到达此层 |
| 5. 本地 Hosts 映射 | `C:\Windows\System32\drivers\etc\hosts` | 系统级域名解析 | 若曾将目标域名指向 `127.0.0.1` 且本地反代服务已停，同样触发 `10061` |

***

## 4. 排查实战复盘（以 Codex 为例）

此类问题往往不是单点残留，建议通过**分层检查 + 独立连通性测试**形成完整证据链。

### 第一步：清理环境变量中的旧端口残留

检查环境变量时，首先发现此前代理留下的 `7890` 端口：

```text
HTTP_PROXY   = http://127.0.0.1:7890
HTTPS_PROXY  = http://127.0.0.1:7890
NO_PROXY     = localhost,127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,100.64.0.0/10,*.local
```

清空用户级与系统级环境变量、关闭系统代理并重启后，Codex 依旧报错。这说明**环境变量不是唯一来源**。

### 第二步：多维度联合诊断，锁定真正根因

在新开的 PowerShell 窗口中依次核对环境变量、系统代理、应用本地配置及底层链路，得到四项事实。

**① 环境变量已清空**：当前进程 `Env:` 中无 `proxy` 相关项。

**② Windows 系统代理未启用**：注册表 `ProxyEnable = 0`（`ProxyServer` 中留存的旧地址在 `ProxyEnable = 0` 时不生效）。

**③ 底层 TUN 链路正常**：用 `curl.exe` 直接请求 `https://api.openai.com/v1/models`，返回：

```text
remote_ip=198.18.0.107 http_code=401
```

- `http_code=401` 证明 DNS、TCP、TLS 握手与 HTTP 通信全部通畅（401 仅因未携带 API Key）。
- `198.18.0.107` 属于 Clash 默认的 Fake-IP 网段（`198.18.0.0/15`），直接证实流量已被 TUN 接管。

> 注：若代理采用的是 **Redir-Host 模式**或未启用 Fake-IP，`remote_ip` 会显示真实公网 IP，同样以 `http_code` 为准。

**④ 定位应用私有残留**：在 `%USERPROFILE%\.codex\.env` 中发现了此前使用 `sing-box` 时写入的静态代理：

```env
HTTP_PROXY=http://127.0.0.1:12450
HTTPS_PROXY=http://127.0.0.1:12450
NO_PROXY=localhost,127.0.0.1,::1
```

由于 `sing-box` 已停用，`12450` 端口无人监听，Codex 读取 `.env` 后向死端口发请求，直接触发 `os error 10061`。

### 第三步：移除私有配置并彻底重启进程

将 `%USERPROFILE%\.codex\.env` 备份重命名为 `.env.bak`，同时彻底结束前端 `ChatGPT` 与后端 `codex` 进程后重新启动，故障彻底恢复。

### 两个易混淆的附带核查项

- **自定义 Provider / Base URL**：例如 `%USERPROFILE%\.codex\config.toml` 中的 `[model_providers.custom]`（指向本地中转端口）。若未启用该 provider 不会影响默认连接；一旦切换且本地中转服务未启动，同样会报 `10061`。
- **`CheckNetIsolation LoopbackExempt`**：用于解除 Windows AppContainer（UWP / MSIX 应用）无法访问 `127.0.0.1` 的沙箱限制。**仅在显式使用本地端口代理转发 MSIX 应用时才需要配置**；纯 TUN 模式下流量不走本机回环端口，无需额外放行。

***

## 5. 排查与修复指令速查（Windows PowerShell 5.1）

### 5.1 检查与清理环境变量

查看当前终端生效的代理相关变量：

```powershell
Get-ChildItem Env: | Where-Object Name -match 'proxy|openai'
```

清除**用户级**与当前会话代理环境变量（普通权限即可执行）：

```powershell
foreach ($name in "HTTP_PROXY","HTTPS_PROXY","NO_PROXY","ALL_PROXY") {
    [Environment]::SetEnvironmentVariable($name, $null, "User")
    Remove-Item "Env:$name" -ErrorAction SilentlyContinue
}
```

若系统级也存在残留，请**以管理员身份运行 PowerShell** 执行：

```powershell
foreach ($name in "HTTP_PROXY","HTTPS_PROXY","NO_PROXY","ALL_PROXY") {
    [Environment]::SetEnvironmentVariable($name, $null, "Machine")
}
```

> 说明：Windows 环境变量不区分大小写，以上操作会同时清理小写形式（如 `http_proxy`）。修改后必须**新开终端**并**彻底重启目标程序**。

### 5.2 检查系统代理（WinINet 与 WinHTTP）及 Hosts

查看 WinINet 系统代理（注册表）：

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" | Select-Object ProxyEnable, ProxyServer, AutoConfigURL
```

- `ProxyEnable = 0`：未启用手动系统代理。
- `ProxyEnable = 1`：正在使用 `ProxyServer` 中的地址。

查看 WinHTTP 代理（若非"直接访问"，可用管理员权限执行 `netsh winhttp reset proxy` 重置）：

```powershell
netsh winhttp show proxy
```

查看 Hosts 有效映射（排除注释和空行）：

```powershell
Get-Content "$env:SystemRoot\System32\drivers\etc\hosts" | Where-Object { $_ -and $_ -notmatch '^\s*#' }
```

### 5.3 检查应用私有配置（以 Codex 为例）

只读查看 `.codex\.env` 和 `config.toml`（自动过滤密钥字段，防止误露敏感信息）：

```powershell
if (Test-Path "$env:USERPROFILE\.codex\.env") {
    Write-Host "--- .env ---"
    Get-Content "$env:USERPROFILE\.codex\.env" | Where-Object { $_ -match 'proxy|url|host|port' }
}
if (Test-Path "$env:USERPROFILE\.codex\config.toml") {
    Write-Host "--- config.toml ---"
    Get-Content "$env:USERPROFILE\.codex\config.toml" | Where-Object { $_ -notmatch 'key|token|secret' }
}
```

列出 `.codex` 目录中包含 `env` 的文件（`-Force` 显示隐藏文件）：

```powershell
Get-ChildItem "$env:USERPROFILE\.codex" -Force | Where-Object Name -match 'env'
```

将 `.env` 重命名为 `.env.bak` 备份（成功时无输出，重复执行会提示找不到文件）：

```powershell
Move-Item "$env:USERPROFILE\.codex\.env" "$env:USERPROFILE\.codex\.env.bak" -Force
```

> 若排查其他工具，可顺带检查：`git config --list --show-origin | Select-String proxy`、`npm config list`、以及项目根目录下的 `.env`。

### 5.4 检测本地端口监听与代理实际端口

测试指定本地端口是否有进程监听（以 `7897` 为例）：

```powershell
Test-NetConnection 127.0.0.1 -Port 7897
```

反查常见代理内核（Clash / Mihomo / sing-box / v2ray / xray）当前实际监听的端口：

```powershell
$proxyIds = (Get-Process | Where-Object Name -match 'clash|mihomo|sing-box|v2ray|xray').Id
Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue | Where-Object { $proxyIds -contains $_.OwningProcess } | Select-Object LocalAddress, LocalPort, OwningProcess
```

### 5.5 独立验证底层网络连通性

测试当前终端默认路由到目标 API 的连通性（以 OpenAI 为例）：

```powershell
curl.exe -sSI --max-time 8 -w "remote_ip=%{remote_ip} http_code=%{http_code}\n" -o NUL https://api.openai.com/v1/models
```

若上面报错 `10061`，可加上 `--noproxy "*"` 做对照测试：

```powershell
curl.exe --noproxy "*" -sSI --max-time 8 -w "remote_ip=%{remote_ip} http_code=%{http_code}\n" -o NUL https://api.openai.com/v1/models
```

- 必须使用 `curl.exe`，避免 PowerShell 5.1 将 `curl` 解析为内置别名 `Invoke-WebRequest`。
- 如果默认命令报错而 `--noproxy "*"` 返回 `http_code=401`，即可 **100% 实锤**是终端环境变量中的无效代理导致的。

### 5.6 彻底结束客户端及后台残留进程

以 Codex / ChatGPT 桌面端为例：

```powershell
Get-Process | Where-Object Name -match 'ChatGPT|codex' | Select-Object Name, Id
Get-Process | Where-Object Name -match 'ChatGPT|codex' | Stop-Process -Force
```

***

## 6. 后续使用与防复发建议

1. **TUN 模式与本地端口代理不要混配**：开启 TUN 模式时，保持 Windows「系统代理」关闭，同时清理环境变量与工具私有配置文件中的静态本地代理端口。
2. **更换代理软件后统一巡检三处**：在 Clash Verge、sing-box、v2rayN 等工具间切换时，依次核对系统环境变量、工具私有配置（如 `.codex\.env`、`.gitconfig`、`.npmrc`）以及 IDE 内置代理设置。
3. **显式配置本地代理时优先用 `127.0.0.1`**：如果确实需要手动指定端口代理，优先填写 `http://127.0.0.1:<端口>` 而不是 `http://localhost:<端口>`，避免部分客户端将 `localhost` 解析为 IPv6 `::1`，而代理仅监听 IPv4，引发同款 `os error 10061`。
