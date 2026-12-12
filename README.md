# Natural Writing Suite

一个可在 Codex 等工具中使用的 Agent Skill。适用于中文回应、保真编辑、反防御性写作和学术写作，也覆盖文献总结、PDF 报告与 Beamer。入口是 [SKILL.md](SKILL.md)。

## 来源与贡献

这是六个上游项目的整合版，不是原创写作方法。上游作者和贡献者编写了原规则、例子和工作流；本仓库维护者只负责选取固定版本、整理文件、适配通用工具，以及增加必读顺序、模块选择和交稿检查。

| 上游项目 | 规则来源 |
| --- | --- |
| [Adkid-Zephyr/anti-defensive-writing](https://github.com/Adkid-Zephyr/anti-defensive-writing) | 中英文反防御性学术写作 |
| [molang163/chinese-natural-reply](https://github.com/molang163/chinese-natural-reply) | 中文自然回应 |
| [blader/humanizer](https://github.com/blader/humanizer) | 通用文本的模板化表达识别与改写 |
| [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) | 保真编辑、标注和修订 |
| [cangtianhuang/humanizer-academic-zh](https://github.com/cangtianhuang/humanizer-academic-zh) | 中文学术语体和润色 |
| [XYD-GIS/paper-toolkits](https://github.com/XYD-GIS/paper-toolkits) | 论文正文、引文、图表与审稿回复 |

[上游版本及收录范围](references/SOURCES.md)列出每个项目的固定提交。收录文件的内容保留原样；上游的 `SKILL.md` 在这里改名为参考文件，合并后只有一个技能入口。上游材料按各自的 MIT 许可证分发，原版权和许可声明保留在各模块的 `LICENSE` 中。

## 在 Codex 中使用

把本仓库放到 `~/.agents/skills/natural-writing-suite/`（个人范围）或项目中的 `.agents/skills/natural-writing-suite/`（项目范围），然后在任务中调用 `$natural-writing-suite`。复制时保留 `SKILL.md` 和整个 `references/`。

想让本机以后写报告时默认遵守这套规则，可在 [Codex 全局 AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) 中要求：涉及报告写作或修改时，必须先打开本技能的 `SKILL.md`，完成必读和最终稿验收。仅安装技能不会把这条要求写入个人设置。
