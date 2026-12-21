# OpenAI 提示词写作指南

## GPT-6 Astra

- 写清任务的终点。如果用户希望看到实际运行结果，就把运行、检查和修正问题写进目标。需要继续探索时，说明探索什么、到哪里停。
- 只指向当前任务用得上的资料，说明各自的用途。检查旧提示词里的审批和检查要求，避免让模型在用户已允许继续的地方停下。

原文见 [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)。

## GPT-6.2

- 调研任务要说明哪些问题值得深挖、查到什么程度。例如，提出建议前要用证据比较几种可能的解释。
- 在 Codex 中，按调查难度选择推理强度。几项工作可以独立推进时，可让 Codex 按需使用子代理。Ultra 会自行判断何时并行。
- 修改代码时，说明项目特有的约定和调用方依赖的行为。视觉任务可提供参考图，要求按实际尺寸查看成品，交互作品还可要求试用关键操作。

原文见 [Prompting GPT-6.2 in Codex](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra) 和 [Using GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra) 的 *Prompting best practices*。

## GPT-6.3

- 需要独立判断时，给模型留出依据证据质疑假设、重新调查和纠错的空间。
- 无人值守任务要说明如何验证结果。允许模型在任务范围内换方法，如果要改变交付目标，需先征求用户同意。部分工作受阻时，让模型完成其余部分并说明哪些没做完、原因是什么。
- 应用需要展示进度时，说明汇报时机和内容。等待期间没有变化可以略过更新。
- 代写文稿时，交代读者和用途，分清哪些背景只供理解，哪些信息适合写给读者。
- 用代码制作动画时，描述动作和运动效果，区分可选工具与硬性要求。能查看渲染结果时，可要求检查帧间动作是否自然。
- 评估提示词改动时，在相同任务和实际使用的推理设置下逐项比较，保留应用依赖的约定、设计和输出格式。

原文见 [Using GPT-6.3](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra) 的 *Prompting best practices*。
