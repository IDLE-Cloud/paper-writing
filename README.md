# paper-writing

一个独立的论文写作 Skill，面向论文规划、写作与修改、图表、完整检查、自评和投稿发布。输入可以是一个包含 `main.tex`、PDF、`.bib` 和图源文件的论文目录，也可以是一段待写或待改的稿子。

本 Skill 综合并改写自 Zhuang Liu Lab 的 writing-guide、figure-guide、ai-paper-checking、peer-review 和 paper-rating。它不依赖 ResearchWorker、PaperAgent 或任何特定研究框架。

## 六种模式

- **Plan**：先确定核心贡献、证据映射、各节任务和图表计划。
- **Write / Revise**：按读者理解顺序写作和修改，而不是拼接实验日志。
- **Figures**：规划图表、保留图源，并在编译后的 PDF 中检查可读性。
- **Check**：机械检查与 LLM 全文检查结合，逐条核验参考文献，输出中英文报告。
- **Self-review**：在全新会话中，与同类型参考论文比较写作和展示质量。
- **Submit / Release**：检查投稿、arXiv、代码发布与传播材料。

## 安装

### Kimi Code：用户级

```bash
mkdir -p ~/.kimi-code/skills
git clone https://github.com/IDLE-Cloud/paper-writing.git \
  ~/.kimi-code/skills/paper-writing
```

### Kimi Code：项目级

在项目根目录执行：

```bash
mkdir -p .agents/skills
git clone https://github.com/IDLE-Cloud/paper-writing.git \
  .agents/skills/paper-writing
```

也可以把本目录复制或链接到其他能够发现 `SKILL.md` 的 Agent skills 目录。Skill 名为 `paper-writing`。

## 使用

安装后，直接要求 Agent 使用 `paper-writing` 规划、写作、检查或自评论文。具体工作方式见 [`SKILL.md`](SKILL.md)。开始前应准备好论文目录、目标会议或期刊、模板和正文页数限制；没有编译 PDF 时先编译。

本仓库不预置通用检查脚本。Check 模式会根据当前论文生成针对性的 Python 检查脚本，再结合全文阅读和 PDF 检查；检查报告是建议，不自动改稿，所有问题都需要人工复核。

## 文件

```text
SKILL.md                 Skill 入口
references/              写作、图表、检查、自评、同行评审与投稿指南
prompts/                 检查、分节评审与自评 prompt
upstream/README.md       五个原始仓库的提交号与获取方式
NOTICE.md                上游署名、许可与修改说明
DESIGN.md                设计映射与取舍
licenses/                需要随衍生内容保留的上游许可文本
```

上游仓库的完整原文和图表示例不随本仓库重复分发；需要时按 [`upstream/README.md`](upstream/README.md) 获取。核心 Skill 不依赖这些本地克隆。

## 署名与许可

上游署名、对应提交、许可和修改方式见 [`NOTICE.md`](NOTICE.md)。CC BY 4.0 与 MIT 的要求继续适用于相应上游内容；本仓库未额外选择一个新的统一许可证。
