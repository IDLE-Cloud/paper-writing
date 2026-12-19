# Section Review Prompt

你是一位 ICML/NeurIPS reviewer，同时是论文的普通读者。审查下面这一节：

**章节**：`{{SECTION_NAME}}`
**论文**：`{{PAPER_PATH}}`
**对应图/表**：`{{FIGURES_OR_NONE}}`

先读 `references/writing.md` 和 `references/figures.md`。读这一节的 `.tex`、编译后 PDF 的相关页、以及相关图/表的原图。

输出：

## Weaknesses（按重要性排序）

1. **最严重的问题** — 引用原文短语/段落位置；说清为什么是问题、reviewer 可能会怎么问。
2. ...
3. ...

## Strengths（按重要性排序）

1. ...
2. ...

## 额外检查

- 这一节的 job 是否清楚？有没有跑题或重复其他节？
- 论证是否有逻辑漏洞？claims 是否有证据支撑？
- 有没有冗余、不必要的细节或缺失的内容？
- 非专家能否读懂核心 claim？
- 图/表是否有清楚 caption、是否在正文被引用、是否就近放置？

只写审查结果；不要改稿。问题按重要性排序，不要列 “Top 3” 后就停；列所有你注意到的。
