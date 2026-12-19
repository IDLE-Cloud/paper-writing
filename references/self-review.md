# 写作自评（Paper Writing Self-Review）

来源：Zhuang Liu Lab `paper-rating`，原文在 `upstream/paper-rating/README.md`。

## 用途

对草稿的**写作与呈现**做 AI 评分，和一组参考论文对比。只评写作/呈现，不评 impact、novelty 或技术贡献。草稿基本完成、准备投稿时跑。

## 步骤

1. 建一个目录，把草稿 PDF 和下面 10 篇参考论文 PDF 放进去：

   ```bash
   mkdir review && cd review
   cp /path/to/your/draft.pdf .
   curl -fsSL https://arxiv.org/pdf/2201.03545 -o ConvNeXt.pdf
   curl -fsSL https://arxiv.org/pdf/1608.06993 -o DenseNet.pdf
   curl -fsSL https://arxiv.org/pdf/2503.10622 -o Transformers_without_Normalization.pdf
   curl -fsSL https://arxiv.org/pdf/2306.11695 -o Wanda.pdf
   curl -fsSL https://arxiv.org/pdf/2111.06377 -o MAE.pdf
   curl -fsSL https://arxiv.org/pdf/2401.14404 -o Deconstructing_Diffusion.pdf
   curl -fsSL https://arxiv.org/pdf/2403.08632 -o Decades_Battle_Dataset_Bias.pdf
   curl -fsSL https://arxiv.org/pdf/2402.17762 -o Massive_Activations.pdf
   curl -fsSL https://arxiv.org/pdf/2401.06209 -o Eyes_Wide_Shut.pdf
   curl -fsSL https://arxiv.org/pdf/2412.14171 -o Thinking_in_Space.pdf
   ```

2. 在目录里开一个**全新会话**（最高 reasoning / effort 模式），让它读所有 PDF，用 `prompts/self-review.md` 里的 prompt 打分。

## 参考论文

| 论文 | 类型 | arXiv |
|---|---|---|
| ConvNeXt | Method | 2201.03545 |
| DenseNet | Method | 1608.06993 |
| Transformers without Normalization | Method | 2503.10622 |
| Wanda | Method | 2306.11695 |
| MAE | Method | 2111.06377 |
| Deconstructing Denoising Diffusion | Empirical study | 2401.14404 |
| A Decade's Battle on Dataset Bias | Empirical study | 2403.08632 |
| Massive Activations in LLMs | Empirical study | 2402.17762 |
| Eyes Wide Shut | Benchmark | 2401.06209 |
| Thinking in Space | Benchmark | 2412.14171 |

## 打分后

- 在输出表里找到自己的草稿；重点和**同类型**参考论文比（method 对 method，empirical 对 empirical，benchmark 对 benchmark）。目标是至少达到同类参考论文的平均分。
- 可以继续追问某个维度为什么打这个分、先看哪里。
- **不要在同一个会话里让 AI 改稿再重打分**：它会针对自己的评分过拟合，分数失去意义。
- 每次重打分都**完全退出、全新会话、不看之前的分数**。
- 如何改稿由作者决定；自评是诊断，不是自动改稿。
