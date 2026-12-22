# Windows 版 Codex 桌面端无法加载账户信息：WebSocket 连接失败的排查与修复教程

## 一、问题背景

### 1.1 故障现象

在 Windows 系统中启动 OpenAI Codex 桌面端时，页面顶部出现橙色警告提示：

> 账户身份验证不可用。桌面端无法从本地 Codex 服务（app-server）获取可用的账户身份验证信息。发送消息和加载聊天会受到影响。

主要表现为：

1. Codex 桌面端无法正常加载账户信息。
2. 无法正常发送消息或加载聊天。
3. 点击重试无法解决问题。
4. 网页版 ChatGPT 可以正常登录和使用。
5. Codex 桌面端仍然显示账户身份验证异常。

### 1.2 实际运行环境

本次故障排查环境如下：

| 项目 | 环境信息 |
|---|---|
| 操作系统 | Windows |
| 客户端 | Codex Desktop |
| Codex CLI 版本 | 0.179.0 |
| 账户登录方式 | ChatGPT 账户登录 |
| 网页版 ChatGPT | 可以正常使用 |
| Windows 系统代理 | 已开启 |
| 系统代理地址 | 127.0.0.1:7890 |
| WinHTTP 代理 | 直接访问 |
| Codex 初始 WebSocket 状态 | 连接失败 |

说明：上述代理地址和端口是本案例的实际配置。其他用户应以自己的代理软件实际监听地址和端口为准。

---

## 二、故障原因分析

本次故障并非简单的 ChatGPT 账户登录失败，而是 Codex 桌面端的本地服务在获取账户认证信息时出现了通信异常。

通过逐步排查，发现了以下关键问题：

- 网页版 ChatGPT 可以正常登录，说明账户具备正常的网页登录能力。
- Codex CLI 可以读取现有 ChatGPT 登录状态。
- Codex 的 HTTP 网络连接正常。
- Codex 的 Responses WebSocket 连接失败。
- Windows 系统代理已经开启，但 Codex 没有正确使用系统代理。

因此，本次故障的关键在于：

**Codex 本地运行环境没有正确采用 Windows 系统代理，导致 HTTP 请求可以正常访问，但 WebSocket 长连接建立失败，进而影响桌面端账户信息加载。**

需要注意，这一结论是基于本次故障的诊断结果和最终修复效果得出的，并不意味着所有相同报错都由代理问题引起。

---

## 三、完整排查与修复流程

整个排查过程分为六个阶段：

1. 检查网页端账户状态；
2. 重启本地 app-server 服务；
3. 检查 Codex 登录状态及网络连接；
4. 检查 Windows 系统代理配置；
5. 启用 Codex 系统代理支持；
6. 重启客户端并验证 WebSocket 连接。

### 第一步：检查网页版账户状态

首先打开 ChatGPT 网页版：

https://chatgpt.com

使用与 Codex 桌面端相同的账户登录。

主要检查：

- 是否可以正常登录；
- 是否可以正常加载聊天；
- 是否能够正常查看账户信息；
- 是否能够正常使用账户订阅对应的功能。

本案例中，网页版 ChatGPT 完全正常，只有 Codex 桌面端出现账户信息加载失败的问题。

这说明应该优先排查 Codex 客户端及其本地通信环境，而不是直接修改账户或订阅设置。

### 第二步：检查并重启本地 app-server

Codex 桌面端使用本地 app-server 服务处理相关交互。

当本地服务异常时，可以先尝试重启对应进程。

#### 2.1 打开 PowerShell

按下：

`Win + R`

输入：

```powershell
powershell
```

按回车打开 PowerShell。

#### 2.2 查找 app-server 进程

执行：

```powershell
$servers = Get-CimInstance Win32_Process -Filter "Name='codex.exe'" |
Where-Object {
    $_.CommandLine -match '(?i)(?:^|\s)app-server(?:\s|$)'
}

$servers | Select-Object ProcessId, ParentProcessId, ExecutablePath, CommandLine
```

该命令用于查找 Codex 的 app-server 进程，并显示进程 ID、父进程 ID 和程序路径。

#### 2.3 结束 app-server 进程

确认已保存当前工作后，执行：

```powershell
if ($servers) {
    $servers | ForEach-Object {
        Stop-Process -Id $_.ProcessId -Force
    }

    Write-Host "app-server 已结束"
} else {
    Write-Host "未找到 app-server 进程"
}
```

结束后等待 Codex 自动重新启动相关服务。

**本案例排查结果：**

成功找到并结束 app-server，但顶部橙色提示仍然存在。

由此判断，单纯重启本地服务不足以解决问题，需要继续检查认证和网络通信。

注意：这一步是初步排查手段，不是本案例最终的修复方法。

### 第三步：检查 Codex 登录状态及网络诊断

这是本次故障定位中最重要的步骤之一。

#### 3.1 获取 Codex 程序路径

由于某些 Windows 桌面端安装方式下，Codex CLI 不一定直接配置在系统 PATH 中，可以通过正在运行的 app-server 进程获取其可执行文件路径。

执行：

```powershell
$servers = Get-CimInstance Win32_Process -Filter "Name='codex.exe'" |
Where-Object {
    $_.CommandLine -match '(?i)(?:^|\s)app-server(?:\s|$)'
}

$paths = @($servers | ForEach-Object {
    $_.ExecutablePath
} | Where-Object { $_ } | Sort-Object -Unique)

if ($paths.Count -ne 1) {
    Write-Host "未能唯一确定 Codex 程序路径，请检查进程信息"
} else {
    $codexExe = $paths[0]
    Write-Host "Codex 路径：$codexExe"
}
```

注意：如果无法找到 app-server，需要先正常启动 Codex 桌面端，再执行上述命令。

#### 3.2 检查 Codex 版本

执行：

```powershell
& $codexExe --version
```

本案例输出：

```text
codex-cli 0.179.0
```

#### 3.3 检查登录状态

执行：

```powershell
& $codexExe login status
```

本案例输出：

```text
Logged in using ChatGPT
```

这说明 Codex 本地已经存在 ChatGPT 登录状态。

因此，没有必要立即执行退出登录、删除认证文件或重新安装软件。

#### 3.4 检查网络连接

执行：

```powershell
& $codexExe doctor --network-only --summary --no-color
```

本案例初始输出：

```text
Codex Doctor v0.179.0

Notes
   ⚠ websocket    Responses WebSocket failed; HTTPS fallback may still work

Configuration
  ✓ config       loaded

Connectivity
  ✓ network      no proxy env vars
  ⚠ websocket    Responses WebSocket failed
  ✓ reachability active provider endpoints are reachable over HTTP
```

结果分析：

| 检查项目 | 状态 | 含义 |
|---|---|---|
| Configuration | 正常 | 配置文件可以读取 |
| network | 正常 | HTTP 网络访问正常 |
| websocket | 失败 | WebSocket 连接无法建立 |
| reachability | 正常 | 服务端 HTTP 接口可达 |

其中最值得关注的是：

```text
Responses WebSocket failed
```

这意味着虽然 HTTP 请求可以正常访问，但 Codex 使用的 WebSocket 通信链路存在问题。

这也是本次故障排查的重要突破口。

---

### 第四步：检查 Windows 系统代理配置

确定 WebSocket 连接异常后，需要进一步检查 Windows 系统代理。

#### 4.1 检查 Windows 用户代理

在 PowerShell 中执行：

```powershell
Write-Host "===== Windows系统代理 ====="

$proxy = Get-ItemProperty `
  "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings"

[PSCustomObject]@{
    ProxyEnable = $proxy.ProxyEnable
    ProxyServer = $proxy.ProxyServer
    AutoConfigEnabled = [bool]$proxy.AutoConfigURL
}
```

本案例输出：

```text
ProxyEnable ProxyServer    AutoConfigEnabled
----------- -----------    -----------------
          1 127.0.0.1:7890             False
```

结果说明：

- `ProxyEnable = 1`：Windows 用户系统代理已开启。
- `ProxyServer = 127.0.0.1:7890`：本地代理监听地址为 127.0.0.1，端口为 7890。
- `AutoConfigEnabled = False`：没有通过该项检测到 PAC 自动配置地址。

#### 4.2 检查 WinHTTP 代理

执行：

```powershell
netsh winhttp show proxy
```

本案例输出：

```text
当前的 WinHTTP 代理服务器设置:

    直接访问(没有代理服务器)。
```

这说明 WinHTTP 没有配置独立代理。

注意：WinHTTP 代理和 Windows 用户系统代理是不同的配置机制，WinHTTP 显示直接访问，不代表 Windows 用户代理没有开启。

#### 4.3 检查 Codex 代理环境变量

执行：

```powershell
Get-ChildItem Env:*proxy* -ErrorAction SilentlyContinue
```

本案例没有返回代理环境变量。

结合前面的网络诊断：

```text
network      no proxy env vars
```

可以确认 Codex 没有检测到 HTTP_PROXY、HTTPS_PROXY 等代理环境变量。

但这并不意味着系统代理没有开启。

本案例的关键在于：Windows 系统代理已经配置，而 Codex 尚未正确采用该系统代理。

---

### 第五步：启用 Codex 系统代理支持

这是本次故障的最终修复步骤。

Codex 提供了 `respect_system_proxy` 功能，用于让 Codex 原生运行环境采用系统代理。

#### 5.1 检查本地代理端口

在 PowerShell 中执行：

```powershell
Test-NetConnection 127.0.0.1 -Port 7890
```

重点查看：

```text
TcpTestSucceeded : True
```

如果返回 True，说明本地 7890 端口可以建立 TCP 连接。

如果返回 False，需要检查代理软件是否正在运行、监听地址是否正确，以及端口是否发生变化。

注意：TCP 测试成功仅代表本地代理端口可连接，并不代表外部 HTTPS 或 WebSocket 一定正常。

#### 5.2 备份 Codex 配置文件

Codex 用户配置通常位于：

```text
%USERPROFILE%\.codex\config.toml
```

执行：

```powershell
$config = Join-Path $env:USERPROFILE ".codex\config.toml"

if (Test-Path $config) {
    $backup = "$config.backup-$(Get-Date -Format yyyyMMdd-HHmmss)"
    Copy-Item $config $backup

    Write-Host "配置备份成功：$backup"
} else {
    Write-Host "当前不存在配置文件，将由 Codex 创建配置"
}
```

这样可以在修改配置之前保留原始文件。

#### 5.3 启用 respect_system_proxy

如果已经通过前面的步骤获取了 `$codexExe`，直接执行：

```powershell
& $codexExe features enable respect_system_proxy
```

该命令用于启用 Codex 的系统代理支持功能。

对应的配置项为：

```toml
[features]
respect_system_proxy = true
```

如果原有配置文件已经存在 `[features]` 区块，不要手动重复添加第二个同名区块。

建议优先使用 Codex 自身的功能管理命令，而不是直接覆盖整个配置文件。

#### 5.4 确认配置

可以检查配置文件：

```powershell
$config = Join-Path $env:USERPROFILE ".codex\config.toml"

Select-String -Path $config -Pattern "respect_system_proxy"
```

确认对应配置已经写入。

本案例启用该功能后，Codex 能够正确使用 Windows 系统代理。

---

### 第六步：完全重启 Codex 并验证修复效果

配置修改完成后，需要完全退出并重新启动 Codex。

建议按照以下顺序：

1. 保存当前工作。
2. 完全退出 Codex 桌面端。
3. 检查任务管理器，确认相关后台进程已经退出。
4. 重新启动 Codex 桌面端。
5. 检查顶部橙色账户身份验证提示是否消失。
6. 确认账户信息和聊天功能是否恢复。

随后重新执行网络诊断：

```powershell
& $codexExe doctor --network-only --summary --no-color
```

本案例最终输出：

```text
Codex Doctor v0.179.0

Configuration
  ✓ config       loaded

Connectivity
  ✓ network      no proxy env vars
  ✓ websocket    connected (HTTP 101 Switching Protocols) · 15s timeout
  ✓ reachability active provider endpoints are reachable over HTTP

─────────────────────────────────────────────────────────────
4 ok · 0 warn · 0 fail
```

修复前后对比：

| 检查项目 | 修复前 | 修复后 |
|---|---|---|
| Codex 登录状态 | 已登录 | 已登录 |
| 配置文件 | 正常 | 正常 |
| HTTP 网络连接 | 正常 | 正常 |
| WebSocket | 连接失败 | 连接成功 |
| 服务端可达性 | 正常 | 正常 |
| 诊断结果 | 存在警告 | 4 OK、0 WARN、0 FAIL |

其中：

```text
HTTP 101 Switching Protocols
```

表示 WebSocket 升级握手成功。

至此，Codex 桌面端账户信息加载失败的问题得到解决。

---

## 四、故障修复原理

本次问题可以通过以下通信链路理解：

### 4.1 修复前

```text
Windows系统
    |
    v
Windows用户系统代理
127.0.0.1:7890
    |
    v
Codex桌面端
    |
    v
本地app-server
    |
    +------ HTTP请求 ------> 正常
    |
    +------ WebSocket -----> 连接失败
                              |
                              v
                       账户信息获取异常
```

这里需要注意，图示是根据本次诊断结果整理的故障逻辑，并非对 Codex 内部全部网络实现的完整描述。

### 4.2 修复后

```text
Windows系统
    |
    v
Windows用户系统代理
127.0.0.1:7890
    |
    v
Codex桌面端
    |
    v
respect_system_proxy
    |
    v
本地app-server
    |
    v
系统代理通信链路
    |
    +------ HTTP请求 ------> 正常
    |
    +------ WebSocket -----> HTTP 101
                              |
                              v
                       账户信息正常加载
```

通过启用 `respect_system_proxy`，Codex 原生运行环境可以采用 Windows 系统代理，解决了本案例中的 WebSocket 通信问题。

---

## 五、常见问题及注意事项

### Q1：网页版 ChatGPT 可以正常使用，为什么 Codex 仍然无法登录？

网页版和 Codex 桌面端的运行环境及通信方式不同。

网页版可以正常使用，并不能保证 Codex 本地服务能够正确读取代理配置或建立 WebSocket 连接。

因此，需要单独检查 Codex 的网络诊断结果。

### Q2：显示 Logged in using ChatGPT，为什么仍然提示账户身份验证不可用？

`codex login status` 显示已登录，说明本地登录状态可以被 CLI 识别。

但这并不代表桌面端的 app-server 已经成功获取和使用全部账户信息。

需要结合 WebSocket、网络连接及桌面端实际状态综合判断。

### Q3：为什么 HTTP 正常，WebSocket 却失败？

HTTP 和 WebSocket 虽然都可以通过 HTTP(S) 基础设施进行通信，但 WebSocket 需要额外完成协议升级握手。

部分代理、网络转发规则或防火墙策略可能允许普通 HTTPS 请求，却无法正确处理 WebSocket 连接。

因此，HTTP 可达并不能证明 WebSocket 一定可用。

### Q4：为什么没有配置 HTTP_PROXY，仍然可以使用代理？

Windows 用户系统代理、WinHTTP 代理和进程环境变量属于不同的代理配置机制。

本案例中：

- Windows 用户系统代理已经开启；
- WinHTTP 没有单独配置代理；
- Codex 没有检测到代理环境变量。

启用 `respect_system_proxy` 后，Codex 才能正确采用 Windows 系统代理。

### Q5：必须删除 auth.json 或重新登录吗？

不需要。

本案例中：

```text
Logged in using ChatGPT
```

已经证明 Codex 可以读取本地登录状态。

最终修复也没有依赖删除认证文件或重新安装软件。

因此，不建议在没有明确证据时删除：

```text
%USERPROFILE%\.codex\
```

尤其不要随意删除其中的认证文件、项目配置和其他数据。

### Q6：其他代理端口可以使用吗？

可以，但需要使用代理软件当前实际监听的地址和端口。

例如：

```text
127.0.0.1:7890
```

只是本案例的配置。

如果其他用户使用不同端口，应根据自己的代理软件配置进行检查，不能直接照搬 7890。

---

## 六、总结

本次 Codex 桌面端无法加载账户信息的问题，经过逐步排查，最终定位到 Windows 系统代理与 Codex 原生运行环境之间的代理适配问题。

整个排查过程最重要的三个发现是：

1. 网页版 ChatGPT 正常、Codex CLI 显示已登录，说明不能简单将问题归结为账户登录失败。
2. HTTP 网络连接正常，但 Responses WebSocket 连接失败，是定位故障的关键线索。
3. Windows 系统代理已经开启，但 Codex 没有正确采用系统代理；启用 `respect_system_proxy` 后，WebSocket 成功建立，桌面端账户信息恢复正常。

**最终解决命令：**

```powershell
& $codexExe features enable respect_system_proxy
```

**最终验证命令：**

```powershell
& $codexExe doctor --network-only --summary --no-color
```

预期看到：

```text
✓ websocket connected (HTTP 101 Switching Protocols)
4 ok · 0 warn · 0 fail
```

本教程记录的是一次实际 Windows 环境中的故障定位与修复案例。不同操作系统、Codex 版本、代理软件和网络环境可能存在差异。如果上述方法无法解决问题，应结合完整诊断结果进一步分析，不建议直接删除账户认证文件或重装客户端。

---

## 七、参考资料

- OpenAI Codex 官方代码仓库：https://github.com/openai/codex
- OpenAI Codex 官方文档：https://developers.openai.com/codex/
- ChatGPT 官方网站：https://chatgpt.com

**关键词：** Codex Desktop、Windows、app-server、账户身份验证、WebSocket、HTTP 101、系统代理、respect_system_proxy、Codex Doctor
