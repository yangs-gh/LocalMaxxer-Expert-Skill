# LocalMaxxer Expert Skill

一个用于 LocalMaxxer 本地部署、模型下载、故障排查、视频渲染排障、中文界面维护和 Agent Skill 管理的 AI 专家技能。

## 安装

将 `skill/localmaxxer-expert` 整个文件夹复制到当前 Agent 支持的用户技能目录，例如：

```text
%USERPROFILE%\Doubao\skills\localmaxxer-expert
```

重启或开启新会话后，当问题涉及 LocalMaxxer、`lmx-engine`、GGUF/ModelScope 下载、模型清单校验、视频渲染超时、聊天记录解析或中文汉化时，技能会被加载。

## 内容范围

- Windows 本机路径、模型目录、配置目录和视频项目位置；
- 进程、GPU、磁盘、日志和哈希校验流程；
- Hugging Face、ModelScope、防火墙和下载器故障处理；
- 聊天 JSON 只读解析、PIN 加密限制和实时输出翻译边界；
- Canvas 视频脚本渲染超时的最小化隔离方法；
- 中文界面覆盖层、中文输出 Skill、安装与回滚流程；
- 删除、覆盖、付费、F 盘写入、GUI 操作和不可逆操作的确认规则。

## 安全边界

技能不包含 GitHub 令牌、聊天数据库、模型权重、原始日志、API Key 或本机用户名。路径中的用户目录统一使用 `%USERPROFILE%` 表示。

技能只提供操作规范和故障判断方法，不会绕过 LocalMaxxer 的 PIN、许可证、模型授权或系统权限。

## 许可证

MIT License。
