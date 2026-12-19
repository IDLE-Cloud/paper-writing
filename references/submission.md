# 投稿、arXiv、代码发布与传播清单

来源：`writing-guide` 的 SUB / arXiv / Code Release / Dissemination 部分与 lab wiki。原文见 `upstream/writing-guide/README.md`。

## 整体时间线（lab wiki）

- 开始写的时候就读 writing guide 和 figure guide，不要等到最后。
- 至少提前 **5 天**完成满足所有要求的完整草稿。
- 投稿前：做一次 [peer review](peer-review.md)（和另一位 lab 成员），跑 [AI paper checking](checking.md) 和 [写作自评](self-review.md)。
- 项目只有在论文 + 代码/数据公开发布后才算完成，不只是投稿。

## 会议投稿（SUB）

- **零语法/拼写错误**（包括 caption；caption 最后改、最容易漏）。用 Grammarly、ChatGPT、Gemini 各查一遍。
- **无 widow line**：段落最后一行只有 1–3 个词 → 稍微改写，把词拉回或推走。
- **无 widow paragraph**：段落最后一行单独溢到下一页/下一栏 → 改写拉回或推前。
- **图表在最好读的位置**：通常紧跟描述它的实验设置。
- **检查附录**：不要忘记附录；任何 section/subsection 不能只有表/图没有文字说明。
- **正文正好 8/9 页**（按会议要求），不多一行不少一行。
- **OpenReview 摘要最新**：不能是注册时的旧版。
- **OpenReview 摘要去掉 LaTeX**：`\citet{}`、`\emph{}`、`\methodname{}` 等。
- **删掉 PDF 里的作者注释**。
- **提前 30 分钟提交**（OpenReview）。

## arXiv（A）

- 和合作者/PI 确认 primary 和 cross-list 分类。
- arXiv 摘要页与 PDF 摘要同步（数学符号、引用、链接显示正常）。
- 已发表/接收：在 abstract 页 comment 注明。
- 用 Overleaf 的 “submit to arXiv”；第一次提交找合作者帮忙。
- 截止时间：每天 **2 pm ET**；约 **9 pm ET** 上线。
- **完整 LaTeX 源码会公开**：删除所有不必要文件、未用图/PDF、`rebuttal.tex` 和 `main.tex` 里的注释。

## 代码发布（Code Release）

- README 用正确 markdown，链接可点击。
- 接收后补上会议信息。
- 包含论文标题、机构、作者、arXiv 链接、license、致谢、bib 引用。
- 在 main README 给出最重要的运行命令。
- 用 Claude Code 帮助整理代码文件组织、命名和 README 结构。
- 大多数论文用 lab 的 GitHub 和 HuggingFace 账号发布；细节问 PI。

## 传播（Dissemination）

论文公开（arXiv/接收）后准备：

- **GitHub 代码发布**：code/models 用 lab 账号。
- **Twitter/X thread**：Typefully 起草；发布前让合作者和 PI 审；第一条用论文首页截图。
- **LinkedIn post**：没有账号就发给 PI 转发。
- **项目网站或 blog**：只做一个时 blog 通常更好。
- **演示视频**：约 5 分钟幻灯片录制，上传 YouTube；可选宣传视频。
- **Talks**：接受邀请报告，主动争取 seminar、reading group 等。

## 投稿前快速检查

- [ ] 写作指南逐条自查（或跑 `checking.md`）
- [ ] 图表指南逐条自查（字体、字号、竖线、caption、布局、导出）
- [ ] AI paper checking 报告：FAIL 清零，WARN 逐条判断
- [ ] 引用逐条核验（存在、作者年份、正式版本）
- [ ] 自评：新会话打分，和同类型参考论文比
- [ ] Peer review：两人两小时，双方满意
- [ ] 页数正好、无 widow、无拼写错误、无作者注释
- [ ] OpenReview/arXiv 摘要同步、无 LaTeX 命令
- [ ] 代码/数据/README/传播材料（如适用）
