---
title: 本机公用底座
---

# 本机公用底座
Updated: 2026-12-14 21:24

本页只记录当前实测有效的最新快照，不记历史变更。未实测项一律标注「未核实」。

## 一、硬件概要

- CPU：AMD Ryzen 7 9700X，8 物理核 / 16 逻辑核，标称 3800 MHz。
- 内存：物理 31.2 GB 可用，两条 16 GB DDR5-4800 双通道。
- 独立显卡：NVIDIA GeForce RTX 4080 SUPER，显存 16376 MiB，驱动 621.47（`nvidia-smi` 实测）。
- 集成显卡：AMD Radeon Graphics，另有一个虚拟显示适配器（模拟器附带）。
- 显示器：主屏 3440×1440；第二屏已连接，分辨率未核实。
- 主板：ASUS DIY 主板，型号字段为通用值，具体型号未核实。
- 磁盘：`C:` 199 GB（余 54 GB）、`D:` 754 GB（余 398 GB）、`E:` 1863 GB（余 496 GB）。

## 二、操作系统与终端

- 系统：Windows 11 专业工作站版，版本 10.0.26300，64 位，安装于 2026-10-16。
- 终端：pwsh 7.4.19（`C:\Program Files\PowerShell\7\pwsh.exe`），非 Windows PowerShell 5.1。
- 控制台代码页：ACP 936、OEMCP 936，`chcp` 报 936（GBK 简体中文）。
- pwsh 的 `[Console]::OutputEncoding`：utf-8 / 65001。
- 上述两项不一致是本机最主要的终端坑来源，详见下一节。

## 三、终端编码坑（实测）

- 现象一：外部程序的中文输出变乱码。实测 `ipconfig` 首行输出为 `Unknown adapter` 加乱码字符，而非「Windows IP 配置」。
- 现象二：Python 打印中文变乱码。捆绑 Python 3.12.14 的 `sys.stdout.encoding` 实测为 `gbk`（受控制台 CP936 影响），`print('中文')` 输出为乱码。
- 解法一（Python 输出）：设 `$env:PYTHONUTF8='1'` 或 `$env:PYTHONIOENCODING='utf-8'`，实测 `stdout` 变为 utf-8、中文正常。
- 解法二（外部程序输出）：临时设 `[Console]::OutputEncoding = [System.Text.Encoding]::GetEncoding(936)`，实测 `ipconfig` 中文恢复正常；用完记得还原。
- 无效做法：只改 `chcp 65001` 不能修复外部程序乱码（实测 `ipconfig` 仍乱码）；把管道结果 `Out-File` 落盘再读也无效，因为乱码发生在管道解码阶段。
- 写文件：`Set-Content -Encoding utf8NoBOM` 实测首 3 字节非 `EF BB BF`，确为无 BOM；pwsh 7 的 `Out-File` 默认即无 BOM。
- Python 侧写文件：`open(..., encoding='utf-8', newline='\n')` 实测无 BOM，跨平台安全。

## 四、两套 Python

- DSH 捆绑 Python：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`，版本 3.12.14，默认解释器。
- 捆绑环境已装：numpy 2.3.5、pandas 3.0.1、python-docx 1.2.0、python-pptx 1.0.2、openpyxl 3.1.5、Pillow 12.3.0、lxml 6.1.3、XlsxWriter 3.2.9、pypdf 6.21.4。
- 捆绑环境未装：matplotlib、requests、beautifulsoup4（`import` 均报 ModuleNotFoundError，实测）；pypdf 6.21.4 已随 0.3.0-rc.2 捆绑环境自带。
- PATH 上的 Python：`E:\Zcode Data\.venv\Scripts\python.exe`，版本 3.12.13，属另一执行器环境，仅在需要其独有包时按全路径调用。
- 该环境已装：numpy 2.5.2、pandas 3.0.5、python-docx 1.2.0、python-pptx 1.0.2、openpyxl 3.1.5、Pillow 12.3.0、lxml 6.1.2、matplotlib 3.11.1、pypdf 6.16.2、pymupdf 1.28.2、edge-tts 7.4.2。
- 不可用解释器：`python3` 指向 `C:\Users\PC\AppData\Local\Microsoft\WindowsApps\python3.exe`，是应用商店占位程序，不可当解释器用。
- 选型结论：常规办公文档与数据处理走捆绑 Python；需要 matplotlib、pypdf、pymupdf 或 edge-tts 时改调 ZCode venv 全路径，不往捆绑环境装包。

## 五、两套 Node

- DSH 捆绑 Node：`C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\node\bin\node.exe`，版本 24.22.3；同目录无 npm 可执行文件（实测缺失）。
- 捆绑 pnpm：版本 11.28.5（运行时清单记载），入口 `C:\Users\PC\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\pnpm\bin\pnpm.mjs`，未实际运行，标「未核实」。
- PATH 上的 Node：`E:\Zcode tools\nodejs\node.exe`，版本 24.19.0；npm 12.0.2 可用。
- PATH 上的 pnpm：`E:\Zcode tools\nodejs\pnpm.ps1` 存在但执行报错，内部指向的 `node_modules\pnpm\pnpm` 不存在，实测不可用。
- 选型结论：跑 npm 脚本走 PATH 上的 Node；捆绑 Node 只用于 DSH 自身运行时，不依赖其 npm。

## 六、共用 node_modules 与公用库

- 捆绑 `...\dependencies\node\node_modules` 实测只有一个 `README.txt`，无任何第三方包，不能当公用库用。
- 现成可复用的两套项目级依赖：`E:\DSH Data\ppt\node_modules`（20 个包，核心 pptxgenjs、jszip、image-size），`E:\DSH Data\docx\node_modules`（23 个包，核心 docx 9.7.1、jszip 3.10.2、xml-js 1.0.1、nanoid、sax）。
- 插件依赖在 `C:\Users\PC\.dsh\profiles\desktop\node_modules`，pnpm 结构，供 DSH 插件使用。
- 结论：新任务需要 node 包时在项目目录内单独安装，不指望全局或捆绑目录；做 pptx 与 docx 时优先复用上面两套现成依赖。

## 七、WPS 与 Edge

- WPS Office：12.1.0.29670，主程序 `E:\WPS\WPS Office\12.1.0.29670\office6\wps.exe`。
- WPS 未加入 PATH，`wps`、`et`、`wpp` 三个命令实测均不可用，调用必须写完整路径。
- Edge：159.0.4402.55，`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`。

## 八、字体

- 字体注册表共 174 条。
- 中文正体可用：Microsoft YaHei（含 UI、Light、Bold 变体）、SimSun（含 NSimSun、ExtB、ExtG）、SimHei、KaiTi、FangSong、DengXian、Microsoft JhengHei。
- 等宽可用：Consolas（含粗体、斜体变体）。
- 实测缺失：Cascadia Mono、Cascadia Code、JetBrains Mono、Source Han Sans、Noto Sans CJK SC。
- 排版结论：中文正文用 Microsoft YaHei 或 DengXian，等宽代码用 Consolas；不要写 Cascadia 或 JetBrains Mono，本机没有。

## 九、缺失与半可用工具

- 实测缺失：7z、code（VS Code CLI）、magick（ImageMagick）、rg（ripgrep）、tesseract、rclone、wmic（系统已移除该命令）。
- 实测可用：git 2.55.0.windows.4（`E:\Zcode tools\Git\cmd\git.exe`）、gh（`E:\Zcode tools\bin\gh.exe`）、curl（系统自带）、ffmpeg 与 ffprobe（`E:\Zcode tools\ffmpeg\bin`）、adb（`E:\Zcode tools\platform-tools`）、scrcpy、yt-dlp（`E:\Zcode Data\.venv\Scripts`）、pwsh。
- 坑：`E:\Zcode tools\nodejs\git.cmd` 这个包装脚本指向已不存在的 `E:\DSH\Git\cmd\git.exe`，直接调用报「系统找不到指定的路径」；必须用 `E:\Zcode tools\Git\cmd\git.exe` 全路径。

## 十、网络与代理

- 代理监听地址：`127.0.0.1:7890`，实测处于监听状态。
- 系统 WinINET 代理已启用，指向 `127.0.0.1:7890`。
- 环境变量 `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY` 实测均未设置。
- git 全局 `http.proxy`、`https.proxy` 实测均未配置，走代理需按命令临时指定。
- GitHub API 实测：直连可通（约 566 ms），经 `127.0.0.1:7890` 也可通（约 905 ms），两条线路都可用。
