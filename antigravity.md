---
title: 反重力执行器档案
---

# 反重力执行器档案
Updated: 2026-12-15 15:35

本页只记录当前实测有效的最新快照。公用底座（硬件、编码、双 Python/Node）见 `host.html`，本页不重复。

## 一、版本与安装位置

- Antigravity 桌面客户端：`2.40.0`（`Antigravity.exe` FileVersion `2.40.0`，ProductVersion `2.40.0.0`），Electron 壳版本 `44.9.1`（`E:\Antigravity\Program\version`），`language_server.exe` `--override_ide_version` 为 `2.40.0`。
- 安装目录：`E:\Antigravity\Program\`（官方本体严禁修改）；外挂汉化 `E:\Antigravity\Antigravity-Hans\antigravity-hans-windows-amd64.exe` 经 CDP 注入，主进程启动带 `--remote-debugging-port=<随机>` 与 `--proxy-server=http://127.0.0.1:7890`。
- 用户数据根：`C:\Users\PC\.gemini\antigravity\`（含 `brain\`、`conversations\`、`builtin\`、`crashes\`）与 `C:\Users\PC\.gemini\config\`（含 `config.json`、`plugins\`、`mcp_config.json`）。
- 权限与沙箱策略（`C:\Users\PC\.gemini\config\config.json` `userSettings`）：`permissionPreset=AGENT_PERMISSION_PRESET_TURBO`、`autoExecutionPolicy=CASCADE_COMMANDS_AUTO_EXECUTION_EAGER`、`enableTerminalSandbox=False`、`nonWorkspaceFileAccessPolicy=AGENT_SETTING_POLICY_ALLOW`；无终端沙箱与跨目录弹窗拦截。

## 二、工作区与权限边界

- 活动工作区：`E:\Antigravity Data`，顶层目录 `备忘录`、`产物`、`临时文件`、`项目`，顶层文件 `AGENTS.md`、`待适配清单.md`。
- 产出与临时路径：正式交付落 `E:\Antigravity Data\产物\`；临时文件放 `E:\Antigravity Data\临时文件\<日期>-<任务短名>\`，任务结束清理；Artifact 暂存 `C:\Users\PC\.gemini\antigravity\brain\<conversation-id>\`。
- 跨目录协作边界：系统层可跨盘读写，规则约定对 `E:\DSH Data\` 与 `E:\物理教学\高中物理\` 默认只读引用；`E:\AgentEnvSync\` 已授权读写与 Git 推送（严禁改动 `dsh.md`）。

## 三、运行时与依赖复用

- `E:\Antigravity\Program\` 无内置用户 Python/Node；agent 进程级已注入 `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`（均为 `http://127.0.0.1:7890`）与 `NO_PROXY=localhost,127.0.0.1,::1`，`ELECTRON_RUN_AS_NODE` 为空。
- 常规脚本显式复用 DSH 捆绑 Python 3.12.14（`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`）与捆绑 Node 24.21.0（`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`），已装包见 `host.html`。
- 需 `pymupdf`（1.28.2）、`edge-tts`（7.4.2）、`matplotlib` 或 `pypdf` 时显式调用 `E:\Zcode Data\.venv\Scripts\python.exe`（3.12.13）；PPT/Word Node 依赖可指向 `E:\DSH Data\ppt\node_modules` 与 `E:\DSH Data\docx\node_modules`。

## 四、内置工具、子代理、MCP 与插件

- 内置工具（共 18 个）：文件读写 `read_file`、`write_file`、`edit_file`；终端与后台 `run_command`、`manage_task`；搜索 `search_web`；多代理与编排 `invoke_subagent`、`define_subagent`、`manage_subagents`、`send_message`、`run_workflow`、`swarm`；调度与交互 `schedule`、`ask_question`、`update_focus`、`update_steps`、`search_marketplace`、`list_plugin_accounts`。
- 缺失内置工具：无 `glob`、`grep`、`web_fetch`；文件检索与网页正文抓取经 `run_command`（pwsh / `curl.exe --ssl-no-revoke` / Python）或 `browser` 子代理替代。
- 内置子代理（4 个）：`self`、`research`（无网络只读沙箱）、`browser`（内置 webview 浏览器，建议配 `flash` 模型）、`image-generator`。
- MCP 状态：`C:\Users\PC\.gemini\config\mcp_config.json` 为 0 字节，当前未挂载任何 MCP Server。
- 插件与 Sidecar（`GetAllPlugins` 共 5 个）：用户插件 4 个在 `C:\Users\PC\.gemini\config\plugins\`（`local-env-adapt` 1.0.0、`workflow-rules` 1.0.0、`token-stats` 1.0.0、`media-studio` 1.0.0），加内置 `swarm`；`sidecars` 登记 `context-viewer/panel`、`swarm/swarm_board`、`token-stats/dashboard`；`list_plugin_accounts` 无已声明登录插件。
- Skills 现状：已通过用户插件 `media-studio` 迁入 `video-production`（`C:\Users\PC\.gemini\config\plugins\media-studio\skills\video-production\`，就地只读复用 `C:\Users\PC\.dsh\skills\fy-code-animation`、`C:\Users\PC\.dsh\skills\motion-showreel`、`E:\DSH Data\代码动画库` 与 `E:\DSH Data\备忘录\工具\render_gpu.mjs`）；独立自建 Skills 目录（`C:\Users\PC\.gemini\config\skills\`、`C:\Users\PC\.gemini\antigravity\skills\`、`E:\Antigravity Data\.agents\`）未建立；内置平台 Skills 位于 `C:\Users\PC\.gemini\antigravity\builtin\skills\`（18 个目录，本会话暴露 13 个按需技能），另有 `builtin\contrib\skills\document_deliverables`。

## 五、规则文件与限制

- 常驻规则（3 份）：`C:\Users\PC\.gemini\config\plugins\local-env-adapt\rules\AGENTS.md`（5636 字节）、`C:\Users\PC\.gemini\config\plugins\workflow-rules\rules\AGENTS.md`（5106 字节）、`E:\Antigravity Data\AGENTS.md`（2608 字节）；`C:\Users\PC\.gemini\GEMINI.md` 不存在。
- 按需详档与备忘：`C:\Users\PC\.gemini\config\plugins\workflow-rules\references\` 下 5 份规范（`查资料核实规范.md`、`改动授权.md`、`文档优化判据.md`、`收尾口令.md`、`安装依赖前先查本机.md`）；`E:\Antigravity Data\备忘录\` 下含 `反重力常读md清单.md`、`反重力维护自检清单.md`、`环境档案同步.md`。
- 加载限制：单条规则上限 `24 KB`（24,000 字节），全局与常驻规则共享 20,000 token 预算；规则修改仅对新会话生效。

## 六、浏览器与视觉审图边界

- 视觉审图：`read_file` 原生支持读取图片、PDF、音视频，可配合截图直接检查排版与文字重叠（依据：`反重力执行端环境与能力档案.md`）。
- 通道 1（内置 `browser` 子代理）：操作内置 webview 浏览器，不读取 `E:\DSH Data\edge-profile-dsh`，本地上传/参考文件需中转至 `<ArtifactDir>\browser_sandbox\`；对本地 `file` 协议限制、console 日志捕获粒度及 `3840x2160` 截图能力标「未核实」。
- 通道 2（本机 Edge 无头）：`msedge.exe --headless=new` 配合临时 CDP 与 Node 24 原生 `WebSocket` 已实测支持本地页面、JS 状态读取与 `1920x1080` 截图导出（依据：`反重力执行端环境与能力档案.md`）；`3840x2160` 与通用 console 捕获标「未核实」。

## 七、实测踩坑与限制

- `read_file` 单次上限 800 行或 46,080 bytes，大文件需配合 `StartLine`/`EndLine` 与 `ByteOffset` 分段读取；`edit_file` 要求 `Target` 与原文本（含空白）逐字精确匹配。
- 后台长期进程须设 `IsDaemon: true`，否则普通 `run_command` 退出或服务重启会回收子进程；`Antigravity.exe` 有主进程、渲染与 sidecar 同名多进程，终止服务须按端口查 PID。
- PATH 上 `rg` 缺失、`git` 默认命中坏包装脚本 `E:\Zcode tools\nodejs\git.cmd`，Git 操作须显式调用 `E:\Zcode tools\Git\cmd\git.exe` 并按需附带 `-c http.proxy=http://127.0.0.1:7890`。
- 磁盘 `.md` 禁止使用 `file` 协议链接，本地绝对路径统一写 `/盘符:/...`（空格转 `%20`）；`Start-Process -ArgumentList` 传含空格路径易被拆断，优先用 `&` 加双引号。
