# Orbit（星轨协作）官方 Agent 插件

一套开箱即用、免 npm 的跨桌面端官方插件，内置单文件零依赖 OAuth 2.1 连接器（`dist/orbit-mcp.mjs`）、全量 33 个研发协作工具 SOP、协作规范与高频斜杠指令。

> 本仓库由主仓库 [https://github.com/T-Chen-CN/orbit-collab](https://github.com/T-Chen-CN/orbit-collab) 在发版时自动构建同步（当前版本 `v1.5.6`）。

## 推荐接入方式：直接发一句话给你的 AI 助手（免敲终端）

无需自己记隐藏目录路径或手动 `git clone`，直接复制下面这句话发给 **Antigravity / Claude Code / Cursor / Gemini CLI / Codex** 等任意桌面端 AI 助手（把域名换成你公司的 Orbit 地址）：

```text
请帮我安装并接入 Orbit 官方插件（仓库：https://github.com/T-Chen-CN/orbit-plugins，服务器地址：https://你的Orbit域名）：
1. 按当前客户端与操作系统的插件规范，安装 https://github.com/T-Chen-CN/orbit-plugins（若已安装则拉取更新，不要手改全局配置文件）。
2. 插件加载后，调用 orbit_connect 连接到 https://你的Orbit域名，把返回的一次性 OAuth 2.1 授权链接直接发给我（不要用内置浏览器代开），由我自己在系统浏览器打开同意授权后再用 whoami 确认接入成功。
```

> 提示：部分客户端（如部分版本 Cursor）在**首次**绑定域名后若未自动刷新工具列表，手动刷新/重载一次 Orbit MCP 服务即可，之后每次启动都会自动加载完整权限工具。

## 图形一键安装（桌面端原生入口）

- **Claude Desktop**：前往 [Orbit Releases](https://github.com/T-Chen-CN/orbit-collab/releases) 下载 `orbit-desktop-v1.5.6.mcpb`，双击即可零配置安装（弹窗可直接填入 Orbit 地址）。
- **Cursor / VS Code**：在你的 Orbit 实例网页端「AI 插件与接入中心」直接点击「一键安装到 Cursor / VS Code」深链按钮。

<details>
<summary>开发者手动终端命令参考（可选）</summary>

### Claude Code
```bash
claude plugin marketplace add T-Chen-CN/orbit-plugins
claude plugin install orbit@orbit-plugins
```

### Gemini CLI
```bash
gemini extensions install https://github.com/T-Chen-CN/orbit-plugins
```

### Antigravity / Codex 手动克隆
```bash
# Antigravity
git clone https://github.com/T-Chen-CN/orbit-plugins.git ~/.gemini/config/plugins/orbit
# Codex
git clone https://github.com/T-Chen-CN/orbit-plugins.git ~/.codex/plugins/orbit
```

</details>

## 内置连接管理命令

- `orbit_connect`：绑定并登录新的 Orbit 实例
- `orbit_connection_status`：查看当前实例、登录状态与连通性
- `orbit_switch_server`：在多个公司/环境 Orbit 实例间切换
- `orbit_logout`：清除本地 `~/.orbit/config.json` 中的 OAuth 凭据
