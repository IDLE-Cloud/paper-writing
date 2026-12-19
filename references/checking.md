# AI Paper Checking：六阶段检查流程

来源：Zhuang Liu Lab `ai-paper-checking`（MIT），原文 `upstream/ai-paper-checking/PROMPT.md`。核心原则：**不偷懒、不省 token、彻底检查**——每条规则、每段、每张图、每条 bib 都查，列出所有 FAIL 和 WARN，不做 “Top 3” 摘要。

## 适用与边界

- 输入：一个论文目录（主 `.tex`、PDF、`.bib`、图源文件）。
- 输出：英文 + 中文检查报告与 PDF；问题是**建议**，作者逐条判断，不自动改稿。
- 检查标准是 `references/writing.md` 和 `references/figures.md`；规则是底线，不是上限。

## 行为准则（所有阶段）

- **彻底，不抽样。** 每条规则、每段、每张图、每条 bib 都查；所有 FAIL/WARN 都列。
- **每个问题给出可搜索的原文片段。** 引用论文里的确切文字，让作者能 Ctrl+F 找到；行号只能作补充，不能作为唯一位置。
  - 好例子：`Search: "substantially more than commonly assumed" — this claim has no citation`
  - 好例子：`Search: "\citep{tong2024mmvp}" — should be \citet (used as sentence subject)`
  - 好例子：`Figure 7, p.13 — search "cross-task transfer" in caption — heatmap numbers too small`
  - 坏例子：`Line 632 has an issue`；`Some figures have small text`
- **中间结果立刻写文件。** 每个阶段结束时写 `phase1_results.md` … `phase5_results.md`，不要等最后一起写。
- **文档在编辑就重新读。** 不要依赖缓存内容；每次检查重新读 `.tex`/`.bib`/PDF。
- **只能靠模型记忆的地方要标不确定**，引用与事实必须上网核验。

## Phase 1：准备

1. **找主 `.tex`**：包含 `\begin{document}` 的文件（不一定叫 `main.tex`）。读完整 `.tex` 和所有 `.bib`。
2. **确保有编译好的 PDF**；没有就编译：
   ```bash
   pdflatex -interaction=nonstopmode -shell-escape <main>.tex
   bibtex <main>
   pdflatex -interaction=nonstopmode -shell-escape <main>.tex
   pdflatex -interaction=nonstopmode -shell-escape <main>.tex
   ```
   编译失败就停下报告错误。
3. 读 `references/writing.md` 和 `references/figures.md` 全文；必要时回查 `upstream/` 原文与示例。

## Phase 2：检查计划 + Python 检查

1. **列出所有要检查的条目**，对每条判断：
   - 能用 Python 机械检查（正则、计数、模式匹配 `.tex`/`.bib`）→ Python 组；
   - 需要 LLM 判断（阅读理解、视觉判断、语义）→ LLM 组。
2. **针对当前论文写一个完整的 Python 检查脚本**，覆盖所有 Python 组条目。不要吝惜代码；每条检查输出 `PASS/FAIL/WARN` + 可搜索的位置字符串。
   - 可检查的例子：引用键是否存在/是否被引用、重复 bib 条目、重复标题、`\citet`/`\citep` 的使用模式、缩写形式（isn't/don't 等）、`\subsubsection`、过长的 section 标题、摘要长度、段落长度、`---`/`--` 数量、`novel/critical/great`、未加引用的 “commonly assumed/widely believed”、`\textbf` 使用、LaTeX 注释、多个根 `.tex` 文件、`\label`/`\ref` 是否对应、图表是否都被引用、caption 是否缺失、附录是否有目录等。
3. 运行脚本，结果写入 `phase2_results.md`。文档被编辑后要重跑。

## Phase 3：LLM 全文检查

- 覆盖所有 LLM 组条目，并复核 Python 组条目。
- **每次调用最多检查 5 条规则**；把所有规则拆成 5 条一批，分批并行（有 subagent 就派 subagent）。不要一次把所有规则塞进一个 prompt。
- 检查源：
  - **读 `.tex`**：内容、语言、结构、引用。
  - **读编译后 PDF**：视觉、布局、段落长度、图的外观；逐页检查，包括附录。
  - **读原始图文件**：从 `\includegraphics{path}` 解析路径并读原图；不要只看 PDF 里缩小的图；原图不可用才退回 PDF。
- **附录与正文同一标准**：段落可以稍短，但不能全是 1–3 行；段落格式一致；不因为附录就降低标准。
- 结果写入 `phase3_results.md`（每批完成就写）。

## Phase 4：分节 holistic review

这一阶段单独做。**正文每节一次独立调用**（Abstract、Introduction、Method、Experiments、Related Work、Conclusion、其他自定义章节），附录可一次；并行。

每节给出：

1. **Weaknesses**，按重要性排序（最重要在前），具体引用短语/段落位置；
2. **Strengths**，按重要性排序。

从 ICML/NeurIPS reviewer 和普通读者视角，不限上面的规则（规则是底线，不是上限）。至少考虑：

- 论证是否可信？有没有逻辑漏洞？
- reviewer 可能会问什么？缺了什么？
- claims 是否有证据支撑？
- 写作是否清楚、组织是否合理？
- 有没有冗余或不必要的内容？

结果写入 `phase4_results.md`（每节完成就写）。

## Phase 5：引用核验

对每条 bib entry：

1. **上网搜索**，核实论文存在，标题、作者、年份正确。
2. 检查 arXiv 论文是否已经**正式发表在会议/期刊**；有就建议更新条目。
3. 给每条一个**验证 URL**（Semantic Scholar、Google Scholar 或会议 proceedings 页面）。
4. **绝不依赖 LLM 记忆判断发表状态**；必须搜索核验。

可以并行（subagent）；结果写入 `phase5_results.md`（每批完成就写）。

## Phase 6：生成报告

这一阶段只合并、格式化，不重新检查。读 `phase1`–`phase5` 的结果，合并成报告。

- **开头声明**：每条都需要人工复核；自动检查可能有假阳性/假阴性。
- **严重级别**：🔴 FAIL（必须修）/ 🟡 WARN（应该修）/ 🟢 PASS / 🔵 INFO。
- **报告 PDF 用宽页面**（Letter 或更宽），避免折行。
- **结构**：
  1. Summary：FAIL/WARN/PASS/INFO 计数 + 所有 FAIL/WARN 列表；
  2. Phase 2：Python 自动检查（按类别分组）；
  3. Phase 3：LLM 全文检查（内容、语言、视觉、布局）；
  4. Phase 4：分节 holistic review（每节 weaknesses + strengths）；
  5. Phase 5：引用核验（逐条结果 + 验证 URL）；
  6. Action Items：Must Fix / Should Fix / Nice to Have。
- **输出文件**（先写完整英文，再翻译成完整中文，不混写、不删减）：
  - `PAPER_CHECK_REPORT.md`
  - `PAPER_CHECK_REPORT_CN.md`
  - `PAPER_CHECK_REPORT.pdf`
  - `PAPER_CHECK_REPORT_CN.pdf`
- PDF 可用 pandoc + xelatex 生成（宽页、目录）：
  ```bash
  pandoc PAPER_CHECK_REPORT.md -o PAPER_CHECK_REPORT.pdf \
    --from markdown-raw_tex --pdf-engine=xelatex \
    -V geometry:margin=0.7in -V geometry:paperwidth=10in \
    -V fontsize=10pt -V "mainfont=Helvetica Neue" --toc
  ```
  中文版加 `-V "CJKmainfont=PingFang SC"`（按本机字体替换）。

## 给 Agent 的执行提示

- 如果宿主支持 subagent，Phase 3 的规则分批、Phase 4 的分节、Phase 5 的引用核验都并行派；否则串行。
- 每次调用开始前读 `references/writing.md`、`references/figures.md` 和本文件。
- 不修改论文；只写报告文件。作者根据报告逐条决定是否修改。
- 所有检查结果必须能回到原文（可搜索字符串 + 文件名/图号）；无法定位的发现标为 INFO/不确定。
