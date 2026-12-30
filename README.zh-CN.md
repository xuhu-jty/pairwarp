# PairWarp

[English](README.md) · 简体中文

在手机或电脑上实时查看另一台电脑。你可以和 AI 一起操作，随时接手。机主始终可以暂停或结束控制。

[打开控制台](https://pairwarp.com/viewer/) · [下载桌面端](https://pairwarp.com/#download) · [查看套餐](https://pairwarp.com/#pricing)

## 第一次使用

**允许连接这台电脑**

在需要协助的电脑上打开 PairWarp。只把一次性连接码私下交给信任的人。双方核对屏幕上另行显示的编号，机主选择仅查看、允许本次控制或拒绝。

**控制其他电脑**

浏览器打开控制台。需要 AI 协作请先登录。从「我的设备」返回当前会话，或选择已授权的电脑。首次连接请填写对方电脑上的 6 位连接码，等待机主确认。访客会话无法中途加入 AI，需要先结束，再登录并重新连接。

**让 AI 帮我操作（本机免费直连 + 远程统一）**

- **控制本机（永久免费，不经云端、不扣额度）**：打开 PairWarp，点击首屏 **「本机 AI 直连（免费）」→「一键接入本机 AI」**，自动为已安装的 **8 大主流 AI 客户端**（Antigravity、Codex CLI、Claude Code、Claude Desktop、OpenCode、Cursor、Gemini CLI、Windsurf）写入 `PairWarp-Host --mcp` 配置与 Operator Skill，零手改文件、零额外 AI 收费；说“连接本机”即可离线直连。
- **跨设备远程**：把下面的官方链接发给 AI，再说明任务：

https://pairwarp.com/llms.txt

v3.3.1 核心能力：**免费版与 Pro 核心功能满血同权**（含 **4K 4:4:4 极清文字画质**、区域 TURN 穿透与全套 13 工具，本机 `--mcp` 永久免费不限量，云端仅按获批会话数与并发阶梯计费）、**屏幕可见区域透明穿透红框交接**（结构化 `remote_handoff`，遇登录/扫码/验证码直接在目标位置提示人工操作）、**人机同屏同时协作**（人工操作时 AI 自动让位），以及 **本地 OCR + 热态 QuickJS 脚本批处理**。本机与远程共用同一套 13 工具 MCP 协议与机主安全护栏。远程连接时请在控制台和 AI 应用登录同一个 PairWarp 账号。邮箱验证码只填在官方登录页，不能发给 AI。分享链接本身不会授权。

## 协作与安全

- 支持协作输入时，你可以边看边帮 AI 点击和输入。需要单独操作时暂停 AI，完成后恢复。机主日常移动鼠标不会中断 AI。
- 退出观看后 AI 可能继续。结束会话可以停止本次远程操作。若还要阻止免码重连，请机主另行撤销限时授权。授权过期后需要重新配对。
- 后台操作仅适用于支持的窗口。遇到隐私保护或应用不支持时，请先停止并询问机主。
- 没画面时检查机主确认、暂停状态、录屏权限和网络。等待超时后请用新码连接。

## 五平台支持范围

| 平台 | 支持角色、虚拟副屏与边界 | 获取方式 |
| --- | --- | --- |
| **Windows (x64)** | 完整桌面被控端与网页控制台；同一程序支持本机 AI 免费直连（`PairWarp-Host.exe --mcp`，不扣云端额度）与远程协作输入、机主可控 IDD 虚拟副屏（安装 IDD 驱动后绑定独立副屏）+ 零管理员隔离桌面后台浏览器、1/8/24 小时限时免码与 `Ctrl+Alt+Esc` 急停 | [Windows 3.3.1 x64 ZIP](https://github.com/xuhu-jty/pairwarp/releases/download/v3.3.1/PairWarp-Windows-x64.zip) |
| **macOS (Apple Silicon / Intel)** | 桌面被控端（需系统录屏与辅助功能权限）与网页控制台；支持机主可控原生 `CGVirtualDisplay` 虚拟副屏、机主确认、暂停与急停 | [macOS DMG / TAR.GZ](https://pairwarp.com/#download) |
| **Linux (x64)** | 桌面被控端（`.deb` / `.tar.gz`，支持 X11；Wayland 下明确提示限制）、机主可控无特权 `Xvfb` 隔离虚拟 X11 屏幕与无界面 `pairwarp-core` | [Linux x64 TAR.GZ / DEB](https://pairwarp.com/#download) |
| **Android (13+ / API 33+)** | 控端与免 ADB 机主授权被控合一（`android-host-v1`：MediaProjection 共享画面 + 可选机主开启的无障碍控制，锁屏/熄屏/撤销自动断开）+ Android 15 虚拟独立工作屏（`android-apps-v1`） | GitHub Releases (`PairWarp-Android.apk`) |
| **iOS (16+)** | 完整原生控制端（远程控制 Windows/macOS/Linux/Android）+ **严格仅观看** ReplayKit 屏幕共享（`ios-broadcast-v1`，系统录屏指示可见，遵循 iOS 沙盒规范不提供跨应用触摸注入） | App Store（上架筹备中） |

## 选择版本

[下载 Windows 3.3.1 x64 正式版 ZIP](https://github.com/xuhu-jty/pairwarp/releases/download/v3.3.1/PairWarp-Windows-x64.zip)。同一程序同时支持本机 AI 免费直连（0 额度消耗）与远程协作输入、在兼容应用中后台操作和限时授权。退出旧版，将 `PairWarp-Host.exe` 解压到新的可写文件夹直接双击运行（真单文件无需额外 DLL，使用 Windows 自带 Microsoft Edge WebView2 运行时）。单独的 Update.exe 仅供程序自动更新使用。

此版本使用离线 Ed25519 公钥签名校验发布清单与自动更新，暂未内置商业 Windows 发布者证书；首次运行若提示未知发布者，请点击「更多信息」→「仍要运行」。预览版继续使用独立更新通道。[Linux x64、macOS、Android 与 iOS 下载及状态](https://pairwarp.com/#download)见官网，各平台的功能和权限要求有差异。

<details><summary>高级设置</summary>

如不能自动配置，请在兼容的 AI 客户端添加远程 MCP 服务，选择 Streamable HTTP，填入 https://pairwarp.com/mcp?auth=oauth 并完成 OAuth 登录。详见 [AI 指引](llms.txt)和[插件说明](plugin/README.md)。不支持此协议的客户端可改用浏览器控制台手动操作。

</details>

## 帮助

[订单与客服](https://pairwarp.com/viewer/?support=1) · [安全](SECURITY.md) · [条款](https://pairwarp.com/terms) · [隐私](https://pairwarp.com/privacy) · [退款](https://pairwarp.com/refund)

本仓库提供公开说明和发布物。PairWarp 核心代码闭源。
