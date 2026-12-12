---
name: natural-writing-suite
description: 用于中文对话与进度消息、中英文保真改写、反防御性写作、学术润色、文献总结、PDF 文稿、Beamer 与其他学术报告，以及论文正文、引文、图表和审稿回复。启动后必须通读六个上游模块的主规则，逐项检查语言，保留原有编辑边界和交付格式。
---

# 自然回应与写作

这里规定必读、执行和验收顺序，不替代原文。**六个上游模块的语言规范都是强制要求。** 原规则的适用条件、例外和保真边界同样必须遵守；不适用的场景不硬套，适用的规则不得因为未点名、选了另一个主模块、任务短或原文有重复而跳过。版本见 [上游来源](references/SOURCES.md)。

## 动笔前：六个模块全部必读

每个使用本技能的任务都要实际打开并读完以下文件。先读第 1 项，用于本任务的中文回复和进度消息；其余各项在写正文、改稿或起草幻灯片前读完。表格索引、摘要、搜索命中片段、先前任务的记忆都不算读过。长文件分段读到末尾；输出被截断就补读。任务继续时，若上下文压缩或有文件没读完，先补齐再写。

1. **中文自然回应：** [chinese-natural-reply](references/chinese-natural-reply/RULES.md)。
2. **反防御性写作：** [anti-defensive-writing 中文原版](references/anti-defensive-writing/RULES.md) 和 [英文原版](references/anti-defensive-writing/RULES.en.md)。
3. **通用文本去模板：** [humanizer](references/humanizer/RULES.md)。
4. **保真编辑：** [shuorenhua](references/shuorenhua/RULES.md)。
5. **中文学术语体：** [humanizer-academic-zh](references/humanizer-academic-zh/RULES.md)。
6. **Paper Toolkits：** [学术正文](references/paper-toolkits/skills/academic-writing/RULES.md)、[12 条准则原文](references/paper-toolkits/skills/academic-writing/references/principles.md)、[引文](references/paper-toolkits/skills/academic-citation/RULES.md)、[图表](references/paper-toolkits/skills/academic-figure/RULES.md)、[审稿回复](references/paper-toolkits/skills/academic-response/RULES.md)。

原规则要求继续读的模式、章节和参考文件也必须读。备用系统提示、独立 prompt、未选模式的参考材料按原条件读取，不能代替以上必读文件。简要记录实际读完的文件；有必读文件打不开时，不得声称已完整应用本技能，先说明缺的是哪一份。

## 先分清是回复用户，还是交付稿件

- 用中文对用户说话，包括进度消息：每条发出前按 `chinese-natural-reply` 自查。它管对话怎么说，不给代码、命令、文件内容、提交说明或发给其他 agent 的消息套聊天语体。用户要求把一段普通中文改自然且没有点名其他模块时，也可按它的改写条款处理。
- 编辑稿件、做审查或制作论文材料：按下表选主模块。主模块只决定专门流程和交付格式，不能豁免任何适用的语言规范。用户点名某个原技能或子模式时，按点名的走流程；正文之外的对话仍按自然回应写。

| 用户要做什么 | 读取原版规则 |
|---|---|
| 按原句保真修改、去套话、只标问题、交修订稿，或明确点名说人话 | [shuorenhua](references/shuorenhua/RULES.md)。有触发条件时读同目录的编辑边界、改写对照或修订模式。 |
| 按 Humanizer 找 AI 写作模式并重写，如普通英文稿去 AI 腔 | [humanizer](references/humanizer/RULES.md)。区分粘贴文本和文件模式。 |
| 中文论文表达层面的润色或去 AI 腔 | [humanizer-academic-zh](references/humanizer-academic-zh/RULES.md)。遵守原有学术语体、保真约束和输出格式。 |
| 论文叙事、贡献、实验组织、压缩内容或去防御性写作 | [anti-defensive-writing](references/anti-defensive-writing/RULES.md)；用英文版时读 [anti-defensive-writing-en](references/anti-defensive-writing/RULES.en.md)。 |
| 文献总结、论文精读、组会报告，以及对应的 PDF、Beamer 或其他幻灯片 | 按用户要求的载体和结构交付；同时执行学术写作、中文学术语体（中文稿）及反防御性写作的适用规则。不要因最后交付的是文件或幻灯片而跳过语言验收。 |
| 论文正文草稿、克制润色、去 AI、终稿检查、结果分析、审稿式审视或中译英，按 Paper Toolkits 工作流执行 | [academic-writing](references/paper-toolkits/skills/academic-writing/RULES.md)。 |
| 引文格式、审查、BibTeX、转换、核验或文内标注 | [academic-citation](references/paper-toolkits/skills/academic-citation/RULES.md)。 |
| 图表推荐、绘图、标题、架构图、图形摘要、流程图或图表检查与设计 | [academic-figure](references/paper-toolkits/skills/academic-figure/RULES.md)。 |
| 整理审稿意见、逐条写回复、润色或审查回复、写致编辑附信 | [academic-response](references/paper-toolkits/skills/academic-response/RULES.md)。 |

## 同一个任务用到多个模块时

- 正文、引文、图表、审稿回复等不同产物分别走对应流程。一次交付中可先按任务要求改论文叙事，再按指定流程润色表达；不要把结构重写当作保真润色的默认授权。
- 不要拼出新的默认输出格式：`shuorenhua` 默认只交正文，`humanizer` 的粘贴文本模式交初稿、残留痕迹和终稿，`humanizer-academic-zh` 有关键问题表和润色稿，Paper Toolkits 各模式另有格式。遇到冲突，先看原规则的适用范围、明确例外和用户授权，不能把重复或相近当作冲突。用户明确要求同时执行且规则确实互斥时，能分别交付就分开；必须交同一版时，先请用户选择冲突处用哪套规则。
- 区分不必要的防御措辞和会影响判断的事实、证据边界、必要局限、方法信息及真实的审稿意见。论文叙事调整不代替事实核验或审稿答复；不要因为读了叙事规则就改动保真任务不允许改的内容。

## 交稿前：对最终版逐项验收

对每一份用户会收到的正文、PDF、幻灯片或其他稿件分别检查，以实际交付的文字为准。编译通过、排版检查或审过草稿都不能代替语言验收；标题、摘要、要点、图表标题与图注、脚注、结论和讲稿也在检查范围内。改过哪一处，就重查该处及其上下文。

- **自然回应：** 对话、进度消息及最终交接语，按 `chinese-natural-reply` 文末自查。第一句先回应要点；删去给自己留后路、替读者预设误解或交代无关未做事项的句子。
- **反防御性表达：** 逐段、逐页执行 `anti-defensive-writing` 的交稿自查。专门查预先反驳、重复免责声明、无必要的「不是／没有／不能」，也查同样功能的肯定句。问这句话删掉后，读者对结果、方法、比较或下一步的理解会不会变。会变，就用最直接的说法交代一次；不会，就删。真实的对照、必要的否定结果、实验条件、证据强度和不确定性必须保留，不能为了去防御而省掉。
- **去模板与学术语体：** 依原文检查 `humanizer` 的写作模式和例外，以及 `humanizer-academic-zh` 的适用条目、保真与输出自查。不用同义词机械替换来应付检查，也不把中文学术正文改成聊天口吻。
- **保真和编辑权限：** 按 `shuorenhua` 逐句核对实际改动。核对事实、数字、术语、引文、责任主体、条件、否定、语气强度、来源和结构权限；越界或不确定是否等义，就按原规则撤销该处。
- **学术规范：** 中文学术正文、文献总结和报告逐条过 Paper Toolkits 的 12 条准则，按正文段落或幻灯片文本单元检查；涉及引文、图表或审稿回复，再查对应规则和已选模式规定的检查项。

**必读与验收都通过才算完成。** 发现违规则修正后重查；不以「已润色」「无 AI 味」或另附一篇自评代替核对。自查清单供内部执行，除非用户或所选模式要求，不附到成稿里。

## Paper Toolkits 的通用用法

- 以模块文件所在目录为基准查找它引用的 `references/`。照原流程选模式，读取所指章节并遵守原有输出结构。只在需要独立 prompt 模板时查阅 [原版 prompts](references/paper-toolkits/prompts/)；不拿模板替代模块执行协议。
- 原文中的 `$ARGUMENTS` 指用户传入的模式或参数，没指定就按原文判断。`argument-hint` 是原版参数提示；`allowed-tools` 是原平台元数据，不授予任何权限。`Read`、`Edit`、`Write`、`Grep`、`Glob`、`Bash`、`WebFetch` 用当前环境获准的读写、搜索、文件匹配、命令和网页工具完成相应动作。
- 原文说转到某个 `academic-*` skill 时，从上表打开同名模块，不需要另行安装或调用 Claude 命令。
