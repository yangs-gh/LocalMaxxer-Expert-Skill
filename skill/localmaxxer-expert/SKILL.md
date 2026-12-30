---
name: localmaxxer-expert
description: Use when working on the local Windows deployment, model downloads, GPU/network troubleshooting, chat or video-task records, Chinese localization, Agent Skills, or GitHub packaging for LocalMaxxer. Covers Qwen GGUF/ModelScope downloads, manifest verification, firewall rules, video renderer timeouts, encrypted chat PIN behavior, and safe rollback procedures.
---

# LocalMaxxer 专家技能

## 触发后的第一原则

1. 先做只读检查：进程、端口、磁盘、文件大小、哈希、日志和最近修改时间；不要凭界面文案推断完成状态。
2. 涉及收费、付费下载、删除模型或旧分片、覆盖原文件、结束未知进程、修改防火墙、向 F 盘写入时，先说明影响并取得明确确认。
3. 接管鼠标、键盘、窗口点击、输入框或桌面 GUI 操作前，必须先说明具体动作并取得用户明确确认。只读 PowerShell、文件生成和命令行检查可按当前确认模式执行。
4. 用户偏好新参数、新工作流、新脚本或新方案另存为新文件；不要覆盖原有模型、工作流、聊天数据库或脚本。删除前说明占用和影响。
5. 长任务展示进度、日志位置和预计时间；用户可以选择继续、暂停或改成后台执行。

## 本机固定环境

- 程序目录：`D:\LocalMaxxer\LocalMaxxer`
- 主程序：`D:\LocalMaxxer\LocalMaxxer\LocalMaxxer.exe`
- 模型根目录：`D:\LocalMaxxer\Models`
- 配置目录：`%USERPROFILE%\AppData\Roaming\LocalMaxxer`
- 聊天数据库：`%APPDATA%\LocalMaxxer\chats.json`
- 视频项目：`%APPDATA%\LocalMaxxer\video-projects\<chat-id>`
- 用户 Skill：`%APPDATA%\LocalMaxxer\skills\<skill-id>\SKILL.md`
- 安装包：`D:\LocalMaxxer\LocalMaxxer-Win64-Setup.exe`
- 硬件：RTX 3060 Ti 8GB、32GB 内存、Windows 11、D 盘 NVMe；禁止向 F 盘写入数据或应用。
- 当前版本曾为 `v0.3.0`。版本变化后重新核对源码和文件结构，不要把旧哈希当成永久事实。

## 常规诊断顺序

### 1. 进程与资源

用 CIM 或 `Get-Process` 查看 `LocalMaxxer.exe`、`lmx-engine.exe`、`node.exe`、`ffmpeg.exe`，同时采样 CPU、内存、启动时间和响应状态。GPU 用：

```powershell
nvidia-smi --query-gpu=utilization.gpu,memory.used,power.draw,temperature.gpu --format=csv,noheader
```

单次低 CPU/GPU 不能证明卡死；至少间隔 10–30 秒采样。若 `lmx-engine` CPU 接近 0 且任务长期无文件变化，再检查是否在等待网络、权限弹窗、下载器或渲染空闲超时。

### 2. 模型文件是否真正完成

界面显示“saved”不代表最终文件、清单和哈希都正确。完成判断必须同时满足：

- 最终文件名不是 `.part`；
- 字节数与内置清单或 ModelScope 文件 API 一致；
- SHA256 一致；
- 对应组件目录存在 `manifest.json`，且 `files[].file/sha256/bytes` 完整；
- LocalMaxxer 重启或刷新后能识别并加载。

若长度正确但哈希不一致，不要直接重命名。保留旧 `.part` 和 `.sums`，用 ModelScope 等国内源重新下载到正式文件名；验证通过后再由用户决定是否删除旧分片。

内置模型定义优先从当前安装版本读取：

- `resources\app\dist\main\downloads.js`
- 搜索 `repo`、`revision`、`path`、`bytes`、`sha256`、`dir`、`manifest`

ModelScope 常用文件 API：

```text
https://www.modelscope.cn/api/v1/models/<owner>/<repo>/repo/files?Recursive=true
```

下载脚本应支持断点续传、重试、日志、下载后 SHA256 校验和 manifest 生成。日志默认放 `D:\LocalMaxxer\Scripts\`。

### 3. 网络与防火墙

Hugging Face 直连异常时，可先检查 DNS、443 端口、系统代理和下载器子进程；不要在未确认时修改系统代理或防火墙。

程序级出站规则曾使用：

- `LocalMaxxer Network Control - Main UI`
- `LocalMaxxer Network Control - Inference Engine`

对应程序为 `LocalMaxxer.exe` 和 `resources\engine\lmx-engine.exe`。用户要求临时联网时禁用规则；恢复阻断前再次确认。下载器可能是独立的 `lmx-download-*.exe` 或 `curl.exe`，不要只检查主进程。

### 4. 聊天、PIN 与历史输出

聊天 JSON 可能是单行大文件。不要整文件 `Read`，先解析顶层结构、消息数、角色、文本长度、步骤数和时间；只提取用户要求的最新消息或指定字段。

LocalMaxxer 的本地聊天 PIN 用于 AES-256-GCM 加密；连续错误可能清除数据，且没有找回机制。不得尝试破解、绕过 PIN 或导出密钥。若聊天已加密且用户忘记 PIN，应明确说明数据恢复限制，不要伪造解密结果。

翻译 Agent 实时输出时：

- 只翻译最新新增的自然语言文本和工具状态，不重复整段历史；
- 保留代码、命令、路径、变量、JSON、哈希、模型名、原始日志、报错和参数；
- 工具固定标签可给中文解释，但不要改写可执行参数；
- 用户明确“只翻译最新输出”时，不要顺带总结旧消息。

PowerShell 中不要把 `foreach` 语句直接通过管道接到 `Format-Table`；先把结果收集到 `$rows`，再输出。

## 视频任务排障

LocalMaxxer 的视频功能是生成 `video.duration/fps/width/height`、`draw(ctx,t,W,H)` 等 Canvas 脚本，再由内置渲染器逐帧编码；它不是普通的图生视频扩散任务。

典型错误：

```text
Rendering stopped responding. draw() may contain an endless loop or be far too slow
```

该类错误约 90 秒无帧进度时触发，并有约 20 分钟总超时。连续完整重写脚本仍失败时，不要再让模型重复同类修改。按以下顺序隔离：

1. 新建最短诊断脚本，只画背景、移动矩形或文字，不调用 `character()`、`particles()`、`grade()`、`camera()` 等封装。
2. 最小脚本成功后，只加一个静态角色或一个特效；每次只改一类，并另存版本。
3. 若静态角色失败，检查 `character()` 的参数、`pose`/`mood` 时间轴、返回的 `hands` 等字段是否与当前版本 API 匹配。
4. 若最小脚本也失败，排查渲染工作线程、编码组件、内存/显存、后台进程和安装完整性，而不是继续改动画内容。
5. 从 `chats.json` 的最后一条 assistant `steps` 中提取 `status/detail/args/path/ms`；工具错误详情通常比界面摘要更准确。
6. 视频产物可能在 `%APPDATA%\LocalMaxxer\video-projects\<chat-id>`、用户视频目录或应用打开的媒体目录；用最近修改时间和 `.mp4/.webm` 搜索，不要假设只有一个输出位置。

用户终止任务后，不要自动继续生成；先汇报已完成状态、失败原因和可选下一步。

## 中文界面与中文模型输出

### 界面汉化

当前版本没有官方语言包。已验证的第一阶段方案是运行时覆盖：

- 源文件：`ui/i18n/zh-CN.js`
- 入口：`ui/index.html` 增加 `<script src="i18n/zh-CN.js"></script>`
- 原始备份：`ui/i18n-backup\<timestamp>\index.html`
- 中文 Skill：`%APPDATA%\LocalMaxxer\skills\chinese-output\`

翻译器应跳过 `code`、`pre`、`textarea`、`.md`、`.bubble`、`.tool-body`、`.tool-detail`、日志、路径和代码类元素，避免破坏聊天、参数和错误详情。动态工具标题可能被原应用的 `titleOf()` 定时刷新为英文；若需持久汉化，第二阶段再做小范围源码补丁或在官方支持 i18n 后迁移。

修改前端前关闭 LocalMaxxer；修改后让用户完全退出并重启。若白屏或异常，恢复最近 `index.html` 备份并移除注入标签。

公开安装包：

```text
https://github.com/yangs-gh/LocalMaxxer-Chinese-Pack
```

仓库包含 `install.ps1`、`uninstall.ps1`、README、`zh-CN.js` 和 `chinese-output` Skill。不要把聊天记录、模型权重、本机路径备份或 GitHub 令牌上传到公开仓库。

### 模型中文输出

模型权重不能被“汉化”；应通过系统提示、Skill 或会话指令让输出使用中文。`chinese-output` Skill 要求：

- 说明、计划、进度、总结、提问和可见思考默认简体中文；
- 代码、命令、路径、URL、模型名、哈希、JSON 字段、原始报错保持原样；
- 涉及删除、覆盖、付费、外发数据、防火墙、进程结束和不可逆操作时先确认。

已有聊天不会因安装 Skill 自动改写；新会话或显式启用 Skill 后生效。

## 安装、升级与回滚

- 安装包哈希和发布版本以 GitHub Release 及当前下载文件为准；本机记录只作历史参考。
- 模型目录迁移后，确认 `%APPDATA%\LocalMaxxer\settings.json` 的 `modelsDir` 指向 D 盘，并在重启后验证模型扫描。
- 升级可能覆盖 `index.html`、`zh-CN.js`、源码补丁和防火墙配置。升级后重新运行安装脚本、检查哈希与模型清单。
- 卸载或清理模型前，区分：最终模型、`.part`、`.sums`、日志、脚本、下载器缓存、聊天数据库和生成媒体。删除前说明每类内容的用途及是否可重新下载。
- 回滚前端时恢复 `i18n-backup` 中最近的 `index.html`；回滚 Skill 时把 `skills\chinese-output` 移走，而不是直接删除。
- 若 GitHub 推送需要认证，优先使用已有的 Git 凭据管理器；不要在聊天、日志或提交信息中输出令牌。

## 交付偏好

- 先给结论、当前状态和可直接执行的命令，再给必要解释。
- 长流程分阶段汇报：检查、下载、校验、安装、界面验收、清理。
- 每个阶段完成后等待用户确认，再进入删除、重启、防火墙变更或下一阶段改造。
- 不把“任务已提交”说成“任务已完成”；必须有进程、文件、哈希、清单、日志或界面反馈作为证据。
