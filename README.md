# tokemula-prompt-writer

在任何项目中编写、修改或交接任务 Prompt，包括根据最新执行报告续写下一批。写作会话只交付一份完整可复制的 Prompt，不执行其中的任务或提前派审。保留原目标、真实缺口和授权；目标模型由用户指定，未指定时用中性称呼。

## 使用

安装后可自动匹配写作请求，也可在 Codex 点名调用：

```text
使用 $tokemula-prompt-writer。根据最新报告和已有授权，
为执行者写一份可直接复制的下一批任务 Prompt。
```

入口是 [SKILL.md](SKILL.md)。每个新写作会话首次编写前，按 [写作原则](references/prompt-writing-principles.md) 阅读两篇指定官方原文；同会话复用。只执行、调查或审计时不需要加载这些资料。

分批、每个执行会话的压缩预算、断点和独审规则在入口统一维护。仅执行主 Agent 确认为 Ultra 时读取 [调度要点](references/ultra.md)。非 Ultra 正常执行；档位未知时保留简短条件分支。交给执行者的 Prompt 自包含，不要求对方能访问本技能。

## 安装与更新

正式维护源是 [GitHub 主分支](https://github.com/Smarpi-clever/tokemula-prompt-writer)。首次安装到空的 Codex 用户技能路径：

```sh
git clone https://github.com/Smarpi-clever/tokemula-prompt-writer.git "${CODEX_HOME:-$HOME/.codex}/skills/tokemula-prompt-writer"
```

已有安装时先核对当前来源、未提交修改和宿主元数据，不重复安装或启用旧的同用途入口。使用 CC Switch 等同步工具时，先更新它管理的源目录，再同步到客户端，避免旧副本覆盖新版。更新云端已有技能时替换正文和完整引用资料，保留宿主专有的图标和产品设置。安装不会自动改变其他客户端或云端副本。

这是用户工作流，不是 OpenAI 官方 Skill。仓库只提供独立编写的指导和来源链接，不分发第三方文章全文。公开可见不等于授予开源许可。
