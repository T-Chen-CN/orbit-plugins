# Orbit（星轨协作）官方 Agent 插件

一套开箱即用、免 npm 的跨桌面端官方插件，内置单文件零依赖 OAuth 2.1 连接器（`dist/orbit-mcp.mjs`）、全量 33 个研发协作工具 SOP、协作规范与高频斜杠指令。

> 本仓库由主仓库 [https://github.com/T-Chen-CN/orbit-collab](https://github.com/T-Chen-CN/orbit-collab) 在发版时自动构建同步（当前版本 `v1.5.0`）。

## 3 秒接入方式

1. 按下方对应桌面端完成官方插件安装；
2. 打开对话直接说一句：**「连接我们的 Orbit：`https://你的Orbit域名`」**；
3. 自动拉起浏览器完成 OAuth 2.1 授权（点击一次「同意授权并连接」），即可永久使用并自动无感续期。

> 部分客户端（如旧版 Cursor）在**首次**绑定域名后若未自动刷新工具列表，手动刷新/重载一次 Orbit MCP 服务即可，之后每次启动都会自动加载最新权限工具。

## 各主流桌面端安装命令

### Claude Code
```bash
claude plugin marketplace add T-Chen-CN/orbit-plugins
claude plugin install orbit@orbit-plugins
```

### Gemini CLI
```bash
gemini extensions install https://github.com/T-Chen-CN/orbit-plugins
```

### Antigravity
```bash
git clone https://github.com/T-Chen-CN/orbit-plugins.git ~/.gemini/config/plugins/orbit
```
安装后可在 Antigravity 的 Customizations 页面直接开关管理，或从官方 Marketplace 一键安装。

### Cursor
- 从 Cursor Plugins 安装 `https://github.com/T-Chen-CN/orbit-plugins`，或在你的 Orbit 实例网页端「AI 插件与接入中心」点击「一键安装到 Cursor」。

### Claude Desktop
- 前往 [Orbit Releases](https://github.com/T-Chen-CN/orbit-collab/releases) 下载 `orbit-desktop-v1.5.0.mcpb`，双击即可零配置安装（支持安装弹窗直接填写你的 Orbit 地址）。

### VS Code / GitHub Copilot
- 在你的 Orbit 实例网页端「AI 插件与接入中心」点击「一键安装到 VS Code」深链，或复制项目级 `.vscode/mcp.json` 与团队共享。

### Codex / Windsurf / Trae / Zed
- 克隆本仓库作为插件目录，或直接在 MCP 配置中运行 `node <插件目录>/dist/orbit-mcp.mjs`。

## 内置连接管理命令

- `orbit_connect`：绑定并登录新的 Orbit 实例
- `orbit_connection_status`：查看当前实例、登录状态与连通性
- `orbit_switch_server`：在多个公司/环境 Orbit 实例间切换
- `orbit_logout`：清除本地 `~/.orbit/config.json` 中的 OAuth 凭据
