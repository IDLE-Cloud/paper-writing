# 写作规则

来源：Zhuang Liu Lab `writing-guide`（CC BY 4.0），原文在 `upstream/writing-guide/README.md`。规则编号沿用原文，便于回查。

## Focus：读者、核心贡献与证据（G）

- **G.1 为读者写，不为作者自己写。** 让读者以最小的力气拿到问题、贡献和证据。能不引入新术语就不引入；多数好论文只有一个新术语（如 Transformer、ResNet）。
- **G.2 把最重要的贡献说得非常清楚。** 2–3 句话能说完；不要求贡献列表放在 intro 末尾，但要在 abstract 和 intro 里明确、结构化地讲，并在其他地方重复/改写。
- **G.3 多数实验是核心贡献的证据。** 不是“有趣的副分析”或现象；要有多个数据集/设置和所有必要基线的扎实比较。
- **G.4 不 overclaim。** 宁可 contribution 小一点；不确定时加条件。小贡献也可以写好，夸大不行。

## 结构与行文（S）

- **S.1 Related work 默认放在 conclusion 之前**，不要打断 intro→method 的主线。只有读者不先看背景就无法理解时才放在 intro 后；通常背景可以放进 intro。
- **S.2 段落 5–8 行**（不含引用），9 行接近上限；一段只讲一点，读者应能用一句话概括；否则拆开。少于 3 行就合并。
- **S.3 Abstract 不要过长**：单栏 ≤15–17 行。
- **S.4 核心贡献部分（method / benchmark 构建 / empirical analysis）要写够、写细**，不要像在强调“我没做什么”。
- **S.5 Section/subsection 标题 1–4 个词**；不要 subsubsection；要总结句就放在段首（可加粗），不要当标题。
- **S.6 不要过早挤页数**；最后 24 小时再管 9 页限制；先保证好看、不拥挤、读起来不紧张。
- **S.7 Introduction 不放方法级细节**（数据版本、工具、超参数等放 method）；读者在 intro 看不懂的短语就往后放。
- **S.8 用具体、有吸引力的标题**，不用 “Analysis”“Applications”“Interpretability” 这种空词；用核心问题或发现做标题，分析类章节尤其适合问句标题。
- **S.9 Conclusion 必须超出 abstract**：可以简要复述结果，但必须加 implications、解释或 forward-looking；只复述 abstract 是浪费篇幅。可以考虑叫 “Conclusion and Discussion”。
- **S.10 展示 failure cases 和 limitations**（VLM/VQA/generation 尤其）；放附录或正文。只展示成功会让论文显得不可信。
- **S.11 不要有只含一个 subsection 的 section**：删掉 subsection 标题合并进 section，或再加一个。
- **S.12 段落间距要合适**，不能太远或太近。

## 引用与 Related Work（C）

- **C.1 引用要精确**：引用内容与论点相关，且比未引用的更相关。分清 `\citet` 与 `\citep`：
  - `\citep{...}`：引用不是句子成分，如 “...as shown in prior work \citep{tong2024}”。
  - `\citet{...}`：引用是句子成分，如 “\citet{tong2024} show that...”。
  - 判断：去掉引用后句子语法仍完整就用 `\citep`，否则用 `\citet`。多篇按时间排序（A et al. 2023; B et al. 2025）。
- **C.2 Related work 用 `\paragraph{}` 分主题**，不要用 subsection。
- **C.3 引用密度健康**：不要过多、过少，也不要某处堆很多、某处很少。
- **C.4 格式参考指定论文**：会议（CVPR/ICML 等）只写 4 字母缩写，不写全称；删 page/volume 等信息；会议用 `@inproceedings`，arXiv 用 `@article`；有正式发表版本就用正式版；BibTeX 从 Google Scholar 取后按规则改，避免 arXiv/Semantic Scholar 的不一致格式。
- **C.5 排版不确定时看参考论文**；引用颜色用柔和的蓝色，不用红/粉/浅绿。
- **C.6 引用与正文之间要有空格**，容易漏。
- **C.7 Related work 不要过长**：2–3 段（每段 6–8 行，不含引用）通常够，4 段是上限。
- **C.8 参考文献 60+ 条**；主流方向 90+ 常见。
- **C.9 不要重复条目。**
- **C.10 不要引错论文**：同名方法可能是不同论文。
- **C.11 每条引用必须真实存在**：核对标题、作者、年份；不要相信 LLM 生成的 bib；错误条目会严重损害可信度。

## 语言风格（L）

- **L.1 能删就删**，不丢意思：`xx is a method that does ...` → `xx does ...`。
- **L.2 避免陈词滥调/AI 腔**（如 delve）；用平实、具体的词。
- **L.3 长短句混合**；不要过度使用 which、that、and、xxing（highlighting、demonstrating 等），可以断成新句。
- **L.4 每节用一致的简单现在时**；related work 可用过去时（现在时也可以）。
- **L.5 不用自夸词**（novel、critical、great）；可以用 new、comprehensive（如果确实如此）。
- **L.6 不必要时不加粗**；不必要时不大写首字母（`-`、`:` 后通常不需要大写）。
- **L.7 不用缩写形式**（isn't → is not，don't → do not）。
- **L.8 破折号（---、--、-）全文最多一两个**，除非绝对必要；AI 写的破折号要删。
- **L.9 没有引用不要写 “commonly assumed / widely believed”**；要么给引用，要么改写。

## 数字与精度（N）

- **N.1 用合适精度**：81.23% 不需要，81.2% 就够。
- **N.2 数学环境内外要一致**：要么都用 `$82.8$`，要么都不带 `$`。

## 术语、缩写与一致性（T）

- **T.1 缩写首次出现给全称**，除非引用特定前作。
- **T.2 “i.e.” 与 “e.g.” 用对。**
- **T.3 全文一致**：e.g. 是否斜体选一个；不要长短破折号混用；同一模型/方法名写法一致。
- **T.4 `\textbf{}` 段落标题的大小写格式一致。**
- **T.5 段落格式一致**：粗体标题后换行还是同行续写，全文选一种。

## 工程、工具与模板（P）

- **P.1 Overleaf 同步 Dropbox**（桌面版），方便更新图和备份。
- **P.2 用单个 `.tex` 文件**（不要拆 abstract.tex、intro.tex 等），方便全文搜索；删掉不用的旧 `.tex`。
- **P.3 方法名和缩写用 LaTeX 命令**，方便改名。
- **P.4 根目录只留一个 `main.tex`**；不同版本/会议版本只保留当前 active 版，旧版备份到本地并删掉。
- **P.5 清理过时文件**：旧图、未用 `.bib`、旧投稿版、rebuttal.tex 等；共享/投稿前删掉，本地备份。
- **P.6 浏览器装 Grammarly**，在 Overleaf 上检查拼写语法。

## 附录（AP）

- **AP.1 附录与正文同一标准**：布局、图表、格式、段落都适用。
- **AP.2 附录 >5 页时加目录**（`\minitoc` 或带 `\hyperref` 的手动列表）。
- **AP.3 不要一页只有一张小图和大量空白**；合并图、加文字或调整大小。
- **AP.4 图表周围不要过多空白**，大小和位置要自然填满页面。
- **AP.5 附录段落不要全是 1–3 行**；合并相关点成真正的段落（可比正文短）。
- **AP.6 可在 section 边界用 `\newpage`** 隔离布局影响，但不要把上一页留空超过一半。
- **AP.7 附录开头用 `\section*{\Large Appendix}`**，不要叫 “supplementary materials”。

## LLM 使用（G）

- **G.0 不要整段复制粘贴**，只取建议。
- **G.1 有判断地采纳** LLM 建议。
- **G.2 把 PDF 和 `.tex` 一起给 GPT**，至少用：“Please find all grammar/punctuation errors, typos, and inconsistencies. Go through the paper very carefully.” Claude Code、Codex 也适合。
- **G.3 用多个 LLM**（GPT-Pro、GPT-Thinking、GPT-instant、Gemini-Pro、Gemini-Thinking、Gemini-Fast、Claude 等）；强模型可以新开会话迭代，第二三轮还会发现新问题。
- **G.4 逐段发送**（含所有 caption 和附录），要求 “Please propose revision suggestions minimally/only when very necessary”。
- **G.5 把这份写作要求一起给模型**，让它逐条对照检查（“check the paper carefully with this requirement document, item by item”）。

## 会议投稿（SUB）

- **SUB.1 零语法/拼写/拼写错误**（包括 caption；caption 最后改，最容易漏）。
- **SUB.2 无 widow line**：段落最后一行只有 1–3 个词时，稍微改写把词拉回或推走。
- **SUB.3 无 widow paragraph**：段落最后一行单独溢出到下一页/下一栏时，改写拉回或推前。
- **SUB.4 图表放在最易读的位置**，通常紧跟描述它的实验设置。
- **SUB.5 检查附录**：不能有只有表/图没有文字说明的 section/subsection。
- **SUB.6 正文正好 8/9 页**（按会议要求），不多一行不少一行。
- **SUB.7 OpenReview 摘要必须最新**，不能是注册时的旧版。
- **SUB.8 OpenReview 摘要去掉 LaTeX 命令**（`\citet{}`、`\emph{}`、`\methodname{}` 等）。
- **SUB.9 删掉 PDF 里的作者注释。**
- **SUB.10 提前 30 分钟提交。**

## arXiv（A）

- **A.1 和合作者/PI 确认 primary 和 cross-list 分类。**
- **A.2 arXiv 摘要页与 PDF 摘要同步**；数学符号、引用、链接显示正常。
- **A.3 已发表/接收时在 comment 注明。**
- **A.4 用 Overleaf 的 “submit to arXiv”**；第一次提交找合作者帮忙。
- **A.5 arXiv 截止时间是每天 2 pm ET**，约 9 pm ET 上线。
- **A.6 完整 LaTeX 源码会公开**：删掉无用文件、未用图/PDF、rebuttal.tex 和所有 LaTeX 注释。

## 代码发布（Code Release C.1–C.7）

- **C.1** README 用正确 markdown，链接可点击。
- **C.2** 接收后补上会议信息。
- **C.3** 包含论文标题、机构、作者、arXiv 链接、license、致谢、bib 引用。
- **C.4** README 里给出最重要的运行命令。
- **C.5** 用 Claude Code 帮助整理代码文件组织和命名、仓库命名。
- **C.6** 用 Claude Code 帮助整理 README 结构。
- **C.7** 大多数论文用 lab 的 GitHub 和 HuggingFace 账号发布；细节问 PI。

## 传播（D）

- **D.1** 代码/模型在 lab 账号发布。
- **D.2** Twitter/X thread：用 Typefully 起草，发布前让合作者和 PI 审；第一条用论文首页截图。
- **D.3** LinkedIn post；没有账号就发给 PI 转发。
- **D.4** 项目网站或 blog；只做一个时 blog 通常更好。
- **D.5** 5 分钟左右的演示视频（PowerPoint 录制）上传 YouTube；可选宣传视频。
- **D.6** 接受邀请报告，主动争取 seminar、reading group 等。
