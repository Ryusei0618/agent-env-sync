---
title: DSH 执行器环境档案
---

# DSH 执行器环境档案
Updated: 2026-12-14 19:25

本页只记录当前实测有效的最新快照。公用底座（硬件、编码、双 Python/Node）见 `host.html`，本页不重复。

## 一、版本与安装位置

- DSH 桌面版：44.7.0，安装根目录 `E:\DSH`，主程序 `E:\DSH\DeepSeek Harness.exe`，应用资源包 `E:\DSH\resources\app.asar`。
- 运行时清单标记的桌面版本：0.2.2-rc.5，平台 win32 / x64。
- 当前会话 Web GUI：`http://127.0.0.1:12126`。
- 文件权限模式：danger-full-access（本会话未启用沙箱限制，审批弹窗关闭）。
- 用户数据根：`C:\Users\PC\.dsh`（含 settings.yaml、profiles、skills、sessions）。

## 二、工作区

- 当前工作区：`E:\DSH Data`。
- 顶层目录：`备忘录`、`代码动画库`、`绘图`、`临时文件夹`、`物理课件`、`物理课件网站`、`物理试卷`、`物理资料`、`下载`、`游戏资料`、`纸电路兴趣课资料`、`docx`、`edge-profile-dsh`、`ppt`。
- 顶层文件：`AGENTS.md`、`小D.png`、`小D三视图.png`、`Code_Generated_Image.png`。
- 临时目录约定：`E:\DSH Data\临时文件夹\<日期>-<任务短名>\`，本轮用 `E:\DSH Data\临时文件夹\2026-12-14-agent-env-sync\`。
- 中性同步目录：`E:\AgentEnvSync\`，位于两个执行器工作区之外，专门放跨端同步档案。

## 三、捆绑运行时

- 运行时根：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime`，清单文件 `runtime.json`。
- Python 3.12.14：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`。
- Node 24.21.0：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`。
- pnpm 11.28.5：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\pnpm\bin\pnpm.mjs`（未实际运行，标「未核实」）。
- Python 站点包目录：`...\dependencies\python\Lib\site-packages`，已装库清单见 `host.html` 第四节。
- 取路径的正规做法：调用 `load_workspace_dependencies`，不要手写版本号路径。

## 四、已挂载技能（共 15 个）

- 内置技能 6 个：`diagnose-windows-sandbox-acl`、`dsh-doc`、`office`、`office-docx`、`office-pptx`、`office-xlsx`。
- 用户技能目录：`C:\Users\PC\.dsh\skills`。
- 用户技能 9 个（均有 SKILL.md 且本会话可用）：`draw`、`local-draw`、`photoshop`、`ppt-method`、`review-page`、`ui-ux-pro-max`、`video-production`、`word-method`、`xiaod-companion`。
- 目录内另有 2 个目录无 SKILL.md，实测未识别为技能：`fy-code-animation`、`motion-showreel`。
- 技能管理插件：`@chengze/dsh-skill-manager` 0.2.5，已挂载。

## 五、已挂载工具（共 54 个）

- 文件与代码（7）：`read`、`write`、`edit`、`glob`、`grep`、`working_directory`、`pwsh`。
- 检索与抓取（11）：`web_search`、`web_fetch`、`advanced_search`、`multi_search`、`platform_search`、`domain_search`、`video_search`、`research`、`cache_search`、`free_search_test`、`weather`。
- 会话检索（5）：`session_search`、`session_trace`、`session_event_search`、`session_event_read`、`session_event_trace`。
- 任务与调度（9）：`todo_write`、`create_goal`、`get_goal`、`update_goal`、`schedule_create`、`schedule_edit`、`schedule_list`、`schedule_view`、`skill`。
- 多智能体（7）：`subagent`、`subagent_fork`、`send_message`、`list_agents`、`list_subagent_models`、`wait_agent`、`workflow`。
- 后台作业（3）：`job_list`、`job_output`、`job_kill`。
- 图片与表情（8）：`ark9_generate_image`、`ark9_list_images`、`read_image`、`send_meme`、`meme_list`、`meme_update`、`learn_meme`、`present`。
- 运行时与交互（4）：`load_workspace_dependencies`、`plugin_manager`、`ask_user_question`、`qqbot_send_file`。
- 浏览器 MCP：依赖已装（`@deepseek-ai/dsh-experimental-browser-use-playwright-mcp`），但本会话工具表未注入 `mcp__playwright-mcp__*`，按需启用，标「未核实可用性」。

## 六、已挂载插件与 Bundle（19 个）

- 官方基础：`@deepseek-ai/dsh-base`、`@deepseek-ai/dsh-web-app`、`@deepseek-ai/dsh-experimental-session-titles-bundle`、`@deepseek-ai/dsh-experimental-session-search`、`@deepseek-ai/dsh-experimental-plugin-market-bundle`。
- 界面增强：`dsh-better-sidebar` 0.33.0、`dsh-startup-screen` 1.3.1、`dsh-whale-widget` 0.4.2、`dsh-plugin-wallpaper-engine` 1.4.3。
- 功能插件：`dsh-usage-statistics-panel` 0.3.4、`dsh-rewind-plugin` 0.26.0、`dsh-context` 0.90.x、`dsh-free-search` 0.9.95、`@y1x1n/dsh-prompt-optimizer` 0.6.7。
- 内容与生态：`@a9i5k4/dsh-ark9canvas` 0.4.1、`@michengai/dsh-archive-manager` 1.5.1、`@tencent-connect/dsh-qqbot` 0.5.5、`dsh-meme` 0.1.86、`@chengze/dsh-skill-manager` 0.2.5。
- 配置入口：`C:\Users\PC\.dsh\profiles\desktop\cordis.patch.yml`（989 行），改插件配置改这里，不改 `cordis.yml`。

## 七、规则文件与协作边界

- 用户级规则：`C:\Users\PC\.dsh\AGENTS.md`，16643 字节，2026-12-14 13:47。
- 工作区级规则：`E:\DSH Data\AGENTS.md`，4566 字节，2026-11-29 20:40。
- 系统基线参考（只读）：`C:\Users\PC\.zcode\rules\本机环境与系统.md`。
- 备忘录目录：`E:\DSH Data\备忘录`，24 个文件，含 `DSH本机工具清单.md`、`查资料核实规范.md`、`改动授权.md`、`收尾口令.md` 等。
- 本轮边界：只写 `E:\AgentEnvSync\` 下 4 个文件；不改 `E:\DSH Data\`、`C:\Users\PC\.dsh\`、`E:\Antigravity Data\` 内任何既有文件。
- 长期同步规则尚未写入任何 AGENTS.md，属第二阶段事项。

## 八、实测踩坑

- Shell 是 pwsh，不是 bash；命令写 PowerShell 语法，不用 `%VAR%`、`dir /b`、`chcp` 那套。
- 工作区路径带空格（`E:\DSH Data`），命令行必须加引号，或用 `-LiteralPath`。
- 路径里的空格与连字符目视极易混淆，建目录或删文件前先 `Test-Path -LiteralPath` 验证。
- 中文输出编码问题见 `host.html` 第三节，本机 Python 默认 stdout 是 gbk，打印中文前先设 `PYTHONUTF8=1`。
- `wmic` 命令已被系统移除，取系统信息用 `Get-CimInstance`。
- `E:\Zcode tools\nodejs\git.cmd` 是坏包装脚本，git 要用 `E:\Zcode tools\Git\cmd\git.exe`。
