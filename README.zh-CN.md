# PairWarp

[English](./README.md) | 简体中文

> **官网**：https://pairwarp.com · **网页控端**：https://pairwarp.com/viewer/ · **云端 Remote MCP**：`https://pairwarp.com/mcp` · **AI 接入指南**：[llms.txt](./llms.txt)

**让 AI 安全操作一台真实电脑（你全程实时可见、随时一键暂停或接管），或用 6 位一次性连接码在浏览器里秒级远程控制你的 Windows、macOS、Linux 电脑。**

---

## 60 秒快速上手

### 1. 给 AI 客户端接入（零本地脚本 · 零 API Key 复制）

把 `https://github.com/xuhu-jty/pairwarp` 或 `https://pairwarp.com` 发给任意支持 MCP 的 AI 客户端（Antigravity、Claude、Cursor、Windsurf、VS Code），或直接填入这 5 行配置：

```json
{
  "mcpServers": {
    "pairwarp": {
      "url": "https://pairwarp.com/mcp"
    }
  }
}
```

- **自动免密登录**：支持标准 **MCP OAuth 2.1 (PKCE)** 邮箱验证码登录；对不支持 OAuth 弹窗的客户端，自动返回一次性 `login_url` 链接，点击一次即完成绑定。
- **自动发现入口**：
  - `https://pairwarp.com/.well-known/mcp.json`
  - `https://pairwarp.com/.well-known/oauth-protected-resource`
  - `https://pairwarp.com/llms.txt`
- **人机协同闭环**：把乙方电脑上显示的 6 位连接码发给 AI → AI 调用 `remote_connect({ code })` 连上后，立刻回传免登录的 **`operator_url`**，甲方打开就能实时围观、随时接管，并可在「后台静默操作」与「前台可视化演示」间无缝切换。

### 2. 人类直接远程控屏（甲方浏览器零安装）

1. 在**乙方（被控电脑）**下载并运行 **PairWarp Host**。
2. 在**甲方（控制设备）**打开 **[https://pairwarp.com/viewer/](https://pairwarp.com/viewer/)**，输入 6 位一次性连接码。
3. 通过端到端加密 WebRTC 点对点直连操作（低延迟流畅画面 + 清晰文字渲染，云端不录制、不存储任何画面）。

---

## 下载被控端（乙方电脑）

| 平台 | 安装包 | 状态 | 下载 |
| --- | --- | --- | --- |
| **Windows (x64)** | `PairWarp-Host.exe`（纯单文件桌面端，双击即用，含托盘、实时控制横幅与 AI 执行引擎） | **已发布** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) · [国内加速下载](https://pairwarp.com/download/PairWarp-Host.exe) |
| **Windows (x64) 无头核心** | `pairwarp-core.exe`（约 0.8 MB 独立加密隧道与端口转发节点） | **已发布** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |
| **macOS (Apple Silicon / M 系列)** | `PairWarp-Host-macos-arm64.dmg`（同步提供 `.tar.gz`） | **已发布** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |
| **macOS (Intel)** | `PairWarp-Host-macos-x64.dmg`（同步提供 `.tar.gz`） | **已发布** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |
| **Linux (x64)** | `PairWarp-Host-linux-x64.tar.gz` 与 `pairwarp-core-linux-x64.tar.gz` | **已发布** | [GitHub Releases](https://github.com/xuhu-jty/pairwarp/releases/latest) |

每个正式版本都附带 `SHA256SUMS.txt`，下载后可校验文件完整性。

---

## 内置安全与主权保障

- **乙方实时控制横幅**：只要处于连接状态，乙方屏幕顶部常驻显示控制者身份与当前模式（后台静默 / 前台演示），并带一键 **暂停** 与 **断开** 按钮。
- **瞬时硬熔断快捷键**：乙方随时按下 **`Ctrl + Alt + Esc`**，立刻切断会话并吊销当前传输凭据。
- **仅人类可恢复**：一旦乙方本地点击暂停，任何远端 AI 或网页端都无法强行恢复控制。
- **隐私盾自动遮罩**：网银、支付、聊天、密码管理器与登录窗口在画面离开本机前自动打码，并同步拦截 AI 对敏感窗口的读写操作。
- **一次性配对码 + 显式授权信任设备**：默认每次连接使用一次性 6 位配对码；无人值守免码重连默认关闭，只有乙方在宿主端主动点击**「允许永久访问」**才会启用（双向加密鉴权，任意一方撤销信任立刻断连）。
- **云端零录屏 + 双方审计日志**：画面点对点直传不经云端落盘；甲方与乙方均保留连接与操作审计记录。

---

## AI 工具目录（15 个强 Schema 精简工具）

PairWarp 基于 Streamable HTTP MCP（`2025-06-18`）提供 15 个高信噪比工具，兼顾低 Token 消耗与复杂任务闭环能力：

| 工具 | 作用 |
| --- | --- |
| `remote_connect` | 使用 6 位配对码建立连接，返回 `session_id` 与免登录 `operator_url` |
| `remote_session` | 查询/管理/断开会话，或切换 `background`（后台静默）/ `present`（前台演示）模式 |
| `remote_handoff` | 交还控制权给人类（`pause`）或等待人类点击恢复（`wait_resume`） |
| `list_windows` | 列出当前可见窗口（敏感标题自动脱敏）与运行中的应用 |
| `desktop_snapshot` | 获取紧凑界面结构树（`interactive` / `skeleton` / `full` / `desktop` / `browser`），支持 `root_token` 下钻与 `since: "latest"` 增量变更 |
| `find_element` | 按 `role` / `text` / `query` 精准定位控件并直接返回 `element_token` |
| `desktop_act` | 执行单步界面操作（`click`、`type_text`、`hotkey`、`invoke_menu` 等），内置自动就绪等待与可选操作后差异返回 |
| `run_steps` | 一次往返执行多步桌面批处理，支持 `foreground_fallback` 与事件驱动界面变化等待 |
| `wait_ui` | 事件驱动等待界面变化并返回 `since` 差异（超时明确返回 `retryable: false`） |
| `launch_app` | 后台静默启动应用或打开网址（支持 `start_minimized: true`） |
| `clipboard` | 受安全策略保护的远端剪贴板读写 |
| `browser_prepare` | 准备或附着受管后台隔离浏览器会话 |
| `browser_batch` | 一次往返完成多步浏览器自动化（`navigate`、`wait_selector`、`click`、`fill`、`select`、`dialog`、`set_input_files`、`download`、`eval`、`extract`） |
| `run_script` | 一次往返运行沙盒 JavaScript 脚本，支持循环、分支并统一编排桌面与浏览器工具 |
| `skills` | 保存、列出、删除并确定性复放持久化自动化技能，无需重复调用视觉识别 |

---

## 插件与 Agent 技能

本仓库的 [`plugin/`](./plugin/) 目录已包含开箱即用的云端 MCP 插件清单与操作技能：
- [`plugin/mcp_config.json`](./plugin/mcp_config.json) — 云端 Remote MCP 接入配置（`https://pairwarp.com/mcp`）
- [`plugin/plugin.json`](./plugin/plugin.json) — 插件清单
- [`plugin/skills/linkdesk-remote/SKILL.md`](./plugin/skills/linkdesk-remote/SKILL.md) — 高效远程操控 AI 工作流技能
- [`plugin/agents/remote-operator.md`](./plugin/agents/remote-operator.md) — 上下文隔离的远程自动化子代理定义

---

## 支持与安全反馈

- **安全策略**：详见 [SECURITY.md](./SECURITY.md)
- **服务条款 / 隐私政策 / 退款政策**：https://pairwarp.com/terms · https://pairwarp.com/privacy · https://pairwarp.com/refund
- **联系我们**：support@pairwarp.com
