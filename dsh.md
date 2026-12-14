---
title: DSH 执行器环境档案
---

# DSH 执行器环境档案
Updated: 2026-12-15 03:22

本页只记录当前实测有效的最新快照。公用底座（硬件、编码、双 Python/Node）见 `host.html`，本页不重复。

## 一、版本与安装位置

- DSH 桌面版：0.3.0-rc.2（Electron 壳 44.7.0），安装根目录 `E:\DSH`，主程序 `E:\DSH\DeepSeek Harness.exe`，应用资源包 `E:\DSH\resources\app.asar`。
- 运行时清单标记的桌面版本：0.3.0-rc.2，平台 win32 / x64。
- 当前会话 Web GUI：`http://127.0.0.1:2615`（端口随重启变，以运行时上下文为准）。
- 文件权限模式：danger-full-access（本会话未启用沙箱限制，审批弹窗关闭）。
- 用户数据根：`C:\Users\PC\.dsh`（含 settings.yaml、profiles、skills、sessions）。

## 二、工作区

- 当前工作区：`E:\DSH Data`。
- 顶层目录：`备忘录`、`代码动画库`、`绘图`、`临时文件夹`、`物理课件`、`物理课件网站`、`物理试卷`、`物理资料`、`下载`、`游戏资料`、`纸电路兴趣课资料`、`docx`、`edge-profile-dsh`、`ppt`。
- 顶层文件：`AGENTS.md`。
- 临时目录约定：`E:\DSH Data\临时文件夹\<日期>-<任务短名>\`，只放临时与中间产物，不放最终交付物。
- 中性同步目录：`E:\AgentEnvSync\`，位于两个执行器工作区之外，专门放跨端同步档案。

## 三、捆绑运行时

- 运行时根：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime`，清单文件 `runtime.json`。
- Python 3.12.14：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`。
- Node 24.22.3：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`。
- pnpm 11.28.5：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\pnpm\bin\pnpm.mjs`（未实际运行，标「未核实」）。
- Python 站点包目录：`...\dependencies\python\Lib\site-packages`，已装库清单见 `host.html` 第四节。
- 取路径的正规做法：调用 `load_workspace_dependencies`，不要手写版本号路径。

## 四、已挂载技能（共 19 个）

- 内置技能 9 个：`diagnose-windows-sandbox-acl`、`dsh-doc`、`dsh-upgrade-plugin`、`office`、`office-docx`、`office-pptx`、`office-xlsx`、`official-plugins`、`personalized-pages`。
- 用户技能目录：`C:\Users\PC\.dsh\skills`。
- 用户技能 10 个（均有 SKILL.md 且本会话可用）：`cutout`、`draw`、`local-draw`、`photoshop`、`ppt-method`、`review-page`、`ui-ux-pro-max`、`video-production`、`word-method`、`xiaod-companion`。
- 目录内另有 2 个目录无 SKILL.md，实测未识别为技能：`fy-code-animation`、`motion-showreel`。
- 技能管理插件：`@chengze/dsh-skill-manager` 0.2.5，已挂载。

## 五、已挂载工具（共 86 个）

- 2026-12-14 `cordis_inspect` Tool.listTools 实测 86 个：一般工具 57 + `timeline_*` 5 + playwright MCP 24。
- 文件与代码（7）：`read`、`write`、`edit`、`glob`、`grep`、`pwsh`、`apply_patch`。
- 检索与抓取（11）：`web_search`、`web_fetch`、`advanced_search`、`multi_search`、`platform_search`、`domain_search`、`video_search`、`research`、`cache_search`、`free_search_test`、`weather`。
- 会话检索（5）：`session_search`、`session_trace`、`session_event_search`、`session_event_read`、`session_event_trace`。
- 任务与调度（13）：`create_goal`、`get_goal`、`update_goal`、`schedule_create`、`schedule_edit`、`schedule_list`、`schedule_view`、`skill`、`timeline_tree`、`timeline_tasks`、`timeline_pull`、`timeline_read`、`timeline_reply`。
- 多智能体（7）：`subagent`、`subagent_fork`、`send_message`、`list_agents`、`list_subagent_models`、`wait_agent`、`workflow`。
- 后台作业（3）：`job_list`、`job_output`、`job_kill`。
- 图片与表情（8）：`ark9_generate_image`、`ark9_list_images`、`read_image`、`send_meme`、`meme_list`、`meme_update`、`learn_meme`、`present`。
- 运行时与交互（5）：`load_workspace_dependencies`、`plugin_manager`、`ask_user_question`、`cordis_inspect`、`cua_run_code`。
- MCP 资源（3）：`list_mcp_resources`、`list_mcp_resource_templates`、`read_mcp_resource`。
- 浏览器 MCP：24 个 `mcp__playwright-mcp__browser_*` 工具（本会话已注入，可用）。

## 六、已挂载插件与 Bundle（22 个）

- 官方基础：`@deepseek-ai/dsh-base`、`@deepseek-ai/dsh-web-app`、`@deepseek-ai/dsh-desktop-host`、`@deepseek-ai/dsh-experimental-session-titles-bundle`、`@deepseek-ai/dsh-experimental-session-search`、`@deepseek-ai/dsh-experimental-plugin-market-bundle`、`@deepseek-ai/dsh-timeline`、`@deepseek-ai/dsh-session-auto-resume`（Host 重启后恢复被中断的会话：正常结束的会话直接恢复，异常退出先询问；参数 `policy`/`unsettledPolicy`/`settleMs`/`concurrency`/`selectionLimit` 用默认）。
- 界面增强：`dsh-better-sidebar` 0.35.1、`dsh-startup-screen` 1.3.1、`dsh-whale-widget` 0.4.2、`dsh-plugin-wallpaper-engine` 1.5.4。
- 功能插件：`dsh-usage-statistics-panel` 0.3.4、`dsh-rewind-plugin` 0.28.0、`dsh-context` 0.95.0、`dsh-free-search` 1.1.2、`@y1x1n/dsh-prompt-optimizer` 0.7.0。
- 内容与生态：`@a9i5k4/dsh-ark9canvas` 0.4.1、`@michengai/dsh-archive-manager` 1.8.2、`@tencent-connect/dsh-qqbot` 0.5.6、`dsh-meme` 0.2.0、`@chengze/dsh-skill-manager` 0.2.5。
- 配置入口：`C:\Users\PC\.dsh\profiles\desktop\cordis.patch.yml`（998 行），改插件配置改这里，不改 `cordis.yml`。
- 用户关闭未计入：`dsh-skin-market` 0.1.87、`dsh-pet` 0.4.14（installed 但 enabled=false）。

## 七、规则文件与协作边界

- 用户级规则：`C:\Users\PC\.dsh\AGENTS.md`，17205 字节，2026-12-14 21:28。
- 工作区级规则：`E:\DSH Data\AGENTS.md`，4566 字节，2026-11-29 20:40。
- 系统基线参考（只读）：`C:\Users\PC\.zcode\rules\本机环境与系统.md`。
- 备忘录目录：`E:\DSH Data\备忘录`，25 个文件，含 `DSH本机工具清单.md`、`查资料核实规范.md`、`改动授权.md`、`收尾口令.md`、`环境档案同步.md` 等。
- 长期同步规则：正文在 `E:\DSH Data\备忘录\环境档案同步.md`，用户级 `C:\Users\PC\.dsh\AGENTS.md` 只留一行触发指针。

## 八、实测踩坑

- Shell 是 pwsh，不是 bash；命令写 PowerShell 语法，不用 `%VAR%`、`dir /b`、`chcp` 那套。
- 工作区路径带空格（`E:\DSH Data`），命令行必须加引号，或用 `-LiteralPath`。
- 路径里的空格与连字符目视极易混淆，建目录或删文件前先 `Test-Path -LiteralPath` 验证。
- 中文输出编码问题见 `host.html` 第三节，本机 Python 默认 stdout 是 gbk，打印中文前先设 `PYTHONUTF8=1`。
- `wmic` 命令已被系统移除，取系统信息用 `Get-CimInstance`。
- `E:\Zcode tools\nodejs\git.cmd` 是坏包装脚本，git 要用 `E:\Zcode tools\Git\cmd\git.exe`。
- 0.3.0 起插件有 `engines.dsh` 版本闸门：不兼容的插件会在 `dsh plugin list` 报 warning 并被 profile startup deny（enabled=false）；升到兼容版才能解，`dsh plugin allow-version` 只是风险豁免。升级还会把被拒的已启用第三方从 `dsh.profile.bundles` 里摘掉，升好插件后要 `plugin_manager set_bundle enabled=true` 重新启用。
- 0.3.0 后未带凭据的宿主路由普遍返 401（原 200/400 的期望值不成立）；404 才是未注册。qqbot 0.5.6 的绑定路由改为 `POST /api/dsh-qqbot/bind`。
