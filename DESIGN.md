# paper-writing Skill 设计说明

## 来源

`upstream/` 下 clone 了五个仓库（2026-12-19）：

| 仓库 | 提交 | 许可 | 用途 |
|---|---|---|---|
| [writing-guide](https://github.com/zlab-princeton-internal/writing-guide) | `95d019a` | CC BY 4.0 | 写作规则（G/S/C/L/N/T/P/AP/SUB/arXiv/代码/传播） |
| [figure-guide](https://github.com/zlab-princeton-internal/figure-guide) | `012037c` | CC BY 4.0 | 图表规则 + 示例 |
| [ai-paper-checking](https://github.com/zlab-princeton-internal/ai-paper-checking) | `df002c9` | MIT | 六阶段检查流程 |
| [peer-review](https://github.com/zlab-princeton-internal/peer-review) | `2faa418` | — | 双人同行评审流程 |
| [paper-rating](https://github.com/zlab-princeton-internal/paper-rating) | `203ac96` | — | 参考论文自评 |

## 映射

| Skill 文件 | 来源 | 处理 |
|---|---|---|
| `SKILL.md` | 五个仓库的综合 | 新写：触发条件、核心立场、六种模式、不可妥协 |
| `references/writing.md` | `writing-guide/README.md` | 压缩翻译，保留规则编号与关键数字 |
| `references/figures.md` | `figure-guide/README.md` | 压缩翻译，保留规则与关键细节；示例留在 upstream |
| `references/checking.md` | `ai-paper-checking/PROMPT.md` | 改写为 agent 无关的六阶段流程与报告格式 |
| `references/self-review.md` | `paper-rating/README.md` | 压缩，保留参考论文与打分规则 |
| `references/peer-review.md` | `peer-review/README.md` | 压缩，保留流程、四份交付物与关注点 |
| `references/submission.md` | `writing-guide` SUB/arXiv/Code/Dissemination + lab wiki | 汇总为清单 |
| `prompts/ai-checking.md` | `ai-paper-checking/PROMPT.md` | 可直接粘贴的检查 prompt |
| `prompts/section-review.md` | `ai-paper-checking` Phase 4 | 单节 holistic review 模板 |
| `prompts/self-review.md` | `paper-rating` | 自评打分 prompt |

## 设计取舍

- **独立**：不依赖 ResearchWorker、PaperAgent、DAG 或任何项目路径；输入就是一个论文目录或一段稿子。
- **不带预置脚本**：zlab 仓库本身没有检查脚本；`ai-paper-checking` 的做法是让 Agent 针对当前论文现写 Python 检查脚本。本 skill 沿用这一点，不携带 `audit_paper.py` / `tile_figures.py` / `check_tex.py`。
- **规则是底线**：指南允许打破规则；SKILL.md 明确“默认遵守，例外说明理由”，不做硬门禁。
- **原文留在 upstream**：压缩版进 `references/`；figure-guide 的 11 MB 示例、中英文原文都在 `upstream/`，需要时回查。
- **人工环节保留**：AI 检查报告是建议；peer review 是人类流程；自评必须新会话，避免过拟合。
- **中英混合**：规则用中文解释，保留英文术语和规则编号；检查/自评 prompt 用英文，报告要求英文 + 完整中文。

## 启用

公开仓库的克隆与安装方式见 `README.md`。已有工作区也可以把本目录链接到项目级 `.agents/skills/paper-writing` 或用户级 skills 目录。启用后 `SKILL.md` 的 `name: paper-writing` 即为 skill 名。

## 还没做

- 没有完整跑过 Check / Self-review 全流程；建议先拿一篇现有手稿验证，再按实际问题调整 references。
- Rebuttal 指南在 lab wiki 里是一个 Google Doc，未纳入；如需要可后续补 `references/rebuttal.md`。
