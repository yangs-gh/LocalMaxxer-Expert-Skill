# LocalMaxxer Expert Skill

一个用于 LocalMaxxer 本地部署、模型下载、故障排查、视频渲染排障、中文界面维护、Agent 安全审查和 Agent Skill 管理的 AI 专家技能。

## 安装

将 `skill/localmaxxer-expert` 整个文件夹复制到当前 Agent 支持的用户技能目录，例如：

```text
%USERPROFILE%\Doubao\skills\localmaxxer-expert
```

不同 Doubao 版本的用户技能目录可能不同；当前 Windows 版本也可能使用：

```text
%LOCALAPPDATA%\Doubao\User Data\Default\.doubao\agent_mode\workspace\.user_skills\localmaxxer-expert
```

重启或开启新会话后，当问题涉及 LocalMaxxer、`lmx-engine`、GGUF/ModelScope 下载、模型清单与实际哈希校验、视频渲染超时、聊天记录解析、Agent 工具审批或中文汉化时，技能会被加载。

## 内容范围

- Windows 程序目录、模型目录、配置目录、聊天数据库和视频项目位置；
- 进程、GPU、磁盘、日志、模型分片、清单和 SHA-256 校验流程；
- Hugging Face、ModelScope、防火墙、代理和下载器子进程故障处理；
- 聊天 JSON 只读解析、PIN 加密边界和实时输出翻译规则；
- Canvas 视频脚本渲染超时的最小化隔离方法；
- 中文界面覆盖层、中文输出 Skill、安装、升级与回滚流程；
- Agent 提示词注入、Shell/文件/浏览器/桌面自动化、定时 Bot、技能供应链、更新包签名和本地数据残留风险；
- 删除、覆盖、付费、禁止写入盘符、GUI 操作和不可逆操作的确认规则。

## 安全审计文件

`skill/localmaxxer-expert/security-audit-v0.4.0.md` 保存了基于 LocalMaxxer `v0.4.0` 源码快照的静态审计备忘，包括：

- 功能边界和关键源码位置；
- P0/P1/P2 风险分级；
- 用户操作基线；
- 开发者整改建议；
- 隔离虚拟机中的动态验证清单。

该审计不是渗透测试或完整依赖审计。升级后应重新核对源码行号、文件结构、哈希、IPC、审批逻辑和更新链路。

## 安全边界

技能不包含 GitHub 令牌、聊天数据库、模型权重、原始日志、API Key 或本机用户名。路径中的用户目录统一使用 `%USERPROFILE%`、`%APPDATA%` 等环境变量表示。

技能只提供操作规范和故障判断方法，不会绕过 LocalMaxxer 的 PIN、许可证、模型授权、系统权限或操作系统安全策略。模型生成的 `confirmed=true` 不能替代独立的人工授权。

## 许可证

MIT License。
