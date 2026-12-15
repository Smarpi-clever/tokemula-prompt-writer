# tokemula-prompt-writer

在任意项目中编写、修改或交接下一批任务提示词。沿用 `tokemula-prompt-writer` 名称，按当前项目的材料和授权确定工作范围。写作会话负责整理下一份完整、可复制的任务 Prompt；执行、验证和独立审计留给相应会话。

目标模型由用户指定；未指定时使用“执行者”等中性称呼。不预设模型身份、版本或厂商，也不假设所有模型具备相同工具和上下文能力。

这是用户工作流 Skill，并非 OpenAI 官方 Skill。

## 工作方式

- 根据当前目标、最新报告和已有授权确定下一批，保留最难的要求，明确使用场景、可核验的结果和停止边界。
- 允许在授权内改进方法，保护现有定制、用户工作和数据，不恢复已取消任务。
- 每批预算包含验证、独立审计和交接，最多两次上下文压缩。
- 执行主 agent 为 `ultra` 时，由其自行拆分与协调，子代理承担具体工作；可并行部分并行，模型与推理强度按任务及实际工具能力选择。非 `ultra` 沿用正常流程，与 Prompt writer 档位无关。
- 主 agent 和每个子代理的单个执行会话都最多两次压缩；复用已有实现和有效证据，避免过度推理、过度测试及无关扩展。
- 执行者完成后停止修改待审材料，再自动独审。修复后验证并复审最终版本，必要条件不满足时标记 `INCOMPLETE`。

两次压缩预算和自动独立审计是本工作流约定。使用前需有当前任务材料；Skill 不包含项目源码、私有交接或运行凭据。

## 安装

将仓库克隆到 Codex Skills 目录；若设置了 `CODEX_HOME`，使用对应的 `skills` 目录：

```sh
git clone https://github.com/Smarpi-clever/tokemula-prompt-writer.git ~/.codex/skills/tokemula-prompt-writer
```

已有本地 `tokemula-astra-prompts` 时，先比较版本，避免同时启用两份同用途 Skill。此仓库不自动改动已有安装或 Codex 配置。

## 使用

支持跨项目自动调用，也可按下面的方式点名使用。只执行任务、对比或审计时无需加载写作资料。

```text
使用 $tokemula-prompt-writer。此会话只负责写 Prompt。
根据我提供的最新报告、任务入口和已有授权，写出下一批完整可复制的任务 Prompt。
按我指定的目标模型与实际工具能力组织内容；未指定模型时使用中性执行者称呼。
```

入口是 [SKILL.md](SKILL.md)，首次写作前阅读 [Prompt 写作原则](references/prompt-writing-principles.md)。交接给新写作会话时提供安装后的实际路径。

## 参考与发布内容

参考来源见 [Prompt 写作原则](references/prompt-writing-principles.md#来源)。文章名称只用于来源归属，不限制本 Skill 的目标模型。本仓库仅保留独立摘要和来源链接，不再分发第三方文章全文。

本次公开发布未添加开源许可证；公开可见不等于授予开源许可。
