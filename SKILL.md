---
name: paper-writing
description: >-
  Write, revise, audit, and submit academic papers with the Zhuang Liu Lab
  writing and figure guides. Use when drafting or polishing a paper section,
  planning figures and tables, running an exhaustive AI paper check,
  self-rating a draft against reference papers, preparing a conference or
  arXiv submission, or releasing code and dissemination materials.
---

# Paper Writing

这是一套独立于任何研究框架的论文写作 Skill。输入是一个论文目录（`main.tex`、PDF、`.bib`、图源文件），或者一段待写/待改的稿子。规则来自 Zhuang Liu Lab 的 writing guide、figure guide、AI paper checking、paper-rating 与 peer-review；原文与示例在 `upstream/`。

## 核心立场

- **为读者写，不为作者自己写。** 让读者以最小的力气拿到问题、贡献和证据。
- **贡献 2–3 句话说清。** 摘要、引言和方法里反复明确，不让读者猜。
- **实验服务核心贡献。** 不是“有趣的副分析”；关键 claim 要有多个数据集/设置和必要基线支撑。
- **不 overclaim。** 宁可 contribution 小一点；不确定就加条件。
- **规则是底线，不是牢笼。** 指南本身允许打破规则，但要知道为什么。
- **写作是思考。** AI 是检查器和陪练，不是作者；不要整段复制 AI 输出。

## 开始之前

1. 找到论文根目录：包含 `\begin{document}` 的 `.tex`（通常 `main.tex`）、编译出的 PDF、`.bib`、图源文件。
2. 确认目标会议/期刊、模板和正文页数限制；没有 PDF 先编译。
3. 先读 `references/writing.md` 和 `references/figures.md`；需要原文或例子时回查 `upstream/`。
4. 至少通读一遍当前稿子，再进入下面的模式。

## 六种模式

### 1. Plan

写之前先把论证定下来，不先堆章节。

- 用 2–3 句话写核心贡献（主张是什么、证据是什么、改变了什么）。
- 列证据映射：每个 claim 对应哪个结果/表/图/定理。
- 给每节一个 job；related work 默认放在 conclusion 之前（除非背景确实必须在 intro 交代）。
- 规划图表：每张图/表服务哪个 claim，视觉编码不重复；Figure 1 是核心 teaser。
- 估页数：正文、附录、参考文献各占多少；核心贡献部分要有足够篇幅。

输出一份简短的工作计划（可以写在 `paper/PLAN.md` 或用户指定的位置），不要变成填表。

### 2. Write / Revise

按 `references/writing.md` 写或改。逐节确认这一节的 job，再动笔。

- **Abstract**：≤15–17 行（单栏）；自包含、有贡献、有结果；不写方法细节。
- **Introduction**：四步——具体场景与失败/代价（带引用）；核心问题（一句话）；为什么朴素组合不行；`\ours` 与主要发现，最后给贡献列表并标证据坐标（节/图/表/定理）。
- **Related work**：默认放 conclusion 前；2–3 段，用 `\paragraph{}` 分主题；4 段是上限。
- **Method**：核心贡献部分写够、写细；假设说清为什么合理、哪里会破；定理后给 proof sketch，完整证明放附录。
- **Results**：先给现象，再给 2–3 个支撑数字，再解释机制；不要把表格逐行念一遍；至少一个 cost/trade-off 对比；negative results 和边界条件直接写。
- **Conclusion**：必须超出 abstract，给 implications、解释或 forward-looking；不要只复述结果。
- **Limitations / failure cases**：明确写，放正文或附录；不要只展示成功。
- **段落**：5–8 行，9 行接近上限；一段只讲一点；少于 3 行就合并。
- **标题**：section/subsection 1–4 个词；用具体问题或发现做标题，不用 “Analysis”“Applications” 这类空词；不要 subsubsection。
- **数字**：不手写；从真实结果/宏生成；3 位有效数字左右；数学环境内外格式一致。
- **术语**：首次出现给全称；缩写、大小写、时态、拼写全文一致。
- **引用**：`\citet` 作句子成分，`\citep` 作括号引用；多篇按时间排序；60+ 条；不重复；每条真实存在、作者年份正确、优先用已发表版本。

### 3. Figures

按 `references/figures.md` 做图与表。

- 先规划再画：每图服务哪个 claim；不同图用不同视觉编码；核心方法用**一张简单图**说清，复杂细节放后面的图或附录。
- 读者只看图表和 caption 就能拿到核心结论；重要图表要有详细 caption。
- 图中文字用 Arial / Helvetica；字号接近 caption，不能明显更小；在编译后 PDF 100% 缩放下检查。
- 图内默认纯黑文字/边框/箭头；不要加粗；箭头短；文字放进框里；不要拥挤或过空。
- 图用 PDF 矢量导出；裁掉白边；用代码（HTML/CSS 或 Python）画图并保留源文件；避免 AI 生成的 HTML 风格（全大写、粗体、灰字、阴影、灰箭头）。
- 表格：去掉竖线；行距够；数值列等宽、表头居中；只加粗每列最好结果。
- 布局：重要图占满整行；图在首次引用半页以内；所有图表都要在正文被引用；并排图左右/上下对齐。
- 变化与节奏：图类型混用，图表穿插，避免连续两页没有图表。
- 生成后用编译 PDF 检查：图例/刻度/标签是否碰撞、裁切、字号过小；有问题回源文件改。

### 4. Check

按 `references/checking.md` 和 `prompts/ai-checking.md` 做一次彻底检查。**不抽样、不省 token、每条都查。**

1. **准备**：找到主 `.tex`；编译 PDF；读 `references/writing.md`、`references/figures.md` 全文。
2. **分类 + 脚本**：把规则分成“可用 Python 机械检查”和“需要 LLM 判断”；针对当前论文写一个 Python 检查脚本（读 `.tex`/`.bib`），运行，结果写入 `phase2_results.md`。
3. **LLM 全文检查**：每条规则都查；每次调用最多查 5 条规则，分批并行；读 `.tex` 查内容/语言/结构/引用，读 PDF 查视觉/布局/段落，读原始图文件查图；附录与正文同一标准；结果写 `phase3_results.md`。
4. **分节 holistic review**：正文每节一次独立调用（附录可一次）；给 weaknesses（按重要性）+ strengths；从 ICML/NeurIPS reviewer 和普通读者视角看论证、证据、清晰度、冗余；结果写 `phase4_results.md`。
5. **引用核验**：每条 `.bib` 都要 web search 核实存在性、标题、作者、年份；已发表则更新为正式版本；每条给验证 URL；绝不靠模型记忆；结果写 `phase5_results.md`。
6. **报告**：合并前五阶段结果，不重新检查；输出 `PAPER_CHECK_REPORT.md`（英文）和 `PAPER_CHECK_REPORT_CN.md`（完整中文翻译），再生成 PDF；报告开头声明“每条都需人工复核”；用 FAIL/WARN/PASS/INFO；每个问题给可搜索原文；结构：Summary → Python 检查 → LLM 审查 → 分节审查 → 引用核验 → Action Items。

检查报告是建议，不自动改稿；作者逐条判断。

### 5. Self-review

按 `references/self-review.md` 和 `prompts/self-review.md`，在一个**全新会话**里给稿子打分。

- 文件夹里放稿子 PDF + 10 篇参考论文 PDF。
- 每个 PDF 独立读全文，按 8 个维度 0–100 打分：Overall、Title、Abstract、Figure 1、Figures and tables、Introduction、Method description、Experiment design。
- 输出按 Overall 排序的对比表；和同类型参考论文比，目标至少到同类平均分。
- 可以追问理由；**不要在同一个会话里改稿再重打分**，每次重打分都要新会话。

### 6. Submit / Release

按 `references/submission.md` 走投稿、arXiv、代码发布和传播清单。

- 投稿：零拼写/语法错误（含 caption）；无 widow line/paragraph；正文正好 N 页；图表放在最易读的位置；附录完整；OpenReview 摘要最新、无 LaTeX 命令；PDF 无作者注释；提前 30 分钟提交。
- arXiv：确认 category；摘要与 PDF 同步；删除注释和未用文件（完整源码公开）；已发表则在 comment 注明。
- 代码：README 用 markdown、链接可点；含论文/机构/作者/arXiv/license/引用；最重要的运行命令；用 lab 账号。
- 传播：GitHub、X thread、LinkedIn、blog/项目页、5 分钟视频、talks；发布前让合作者和 PI 看。

## 不可妥协

- 不编造引用、数字或结果；每条引用核验，每个数字有来源。
- 不 overclaim；不确定就写条件。
- 不用 AI 腔（delve、novel、critical 等）；不整段复制 LLM 输出。
- 检查报告必须标明需要人工复核；不自动改稿。
- 自评不在同一会话里改完再打分。
- 不为规则而规则；例外要能说出理由。

## 文件

| 文件 | 用途 |
|---|---|
| `references/writing.md` | 写作规则压缩版（G/S/C/L/N/T/P/AP/SUB/arXiv/代码/传播） |
| `references/figures.md` | 图表规则压缩版 |
| `references/checking.md` | 六阶段检查流程与报告格式 |
| `references/self-review.md` | 参考论文与自评流程 |
| `references/peer-review.md` | 人工同行评审准备 |
| `references/submission.md` | 投稿、arXiv、代码发布、传播清单 |
| `prompts/ai-checking.md` | 可直接使用的检查 prompt |
| `prompts/section-review.md` | 单节 holistic review 模板 |
| `prompts/self-review.md` | 自评打分 prompt |
| `upstream/` | 五个原始仓库（写作指南、图表指南、AI 检查、同行评审、自评） |
| `DESIGN.md` | 来源映射与设计说明 |
