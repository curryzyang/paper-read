# HARP: Hindsight Reflection Autonomously Improves Robot Policies

- 区域：精读区
- 排名：2
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Catherine Glossop, Celine Tan, Surya Krishnapillai, Kyle Stachowicz, Sergey Levine
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13865v2) · [PDF](https://arxiv.org/pdf/2612.13865v2)

## TLDR
HARP is a framework that uses a vision-language model’s hindsight reflection to convert robot experience into subtask-level corrections for autonomously improving language-conditioned policies, complemented by a VLM-based foresight critic (FLUTE) at inference and demonstrated on autonomous driving.

## Abstract
Real-world robot policies must operate in unseen settings and perform tasks beyond the support of their training data. While scaling up pretraining has enabled broadly capable robot policies, learning autonomously from experience allows policies to continually improve as they encounter new scenarios. A central challenge to achieving this is incorporating prior knowledge into the learning process, allowing robots to interpret their mistakes and determine how to improve their behavior with the benefit of hindsight. To address this, we introduce HARP, a general framework for autonomous improvement of language-conditioned robot policies through hindsight reflection. HARP uses the prior knowledge and semantic reasoning capabilities of a vision-language model to reflect on robot experience, determining which decisions led to successful outcomes, caused failures, or introduced risks even when no failure occurred. This feedback is converted into subtask-level corrections, aligned with an overall task strategy. These corrections supervise ongoing updates to a high-level policy, improving its ability to guide the language-conditioned low-level policy through subsequent interactions. To incorporate prior-knowledge guidance at inference time, we apply best-of-N using a VLM-based foresight critic, which we term FLUTE, that judges the policy's outputs and selects the most promising candidate. We instantiate HARP and FLUTE for autonomous driving. Combined, they yield an 8.5% improvement over the base policy in driving performance on a challenging subset of the Bench2Drive benchmark and a 17.5% improvement on a subset of the Fail2Drive benchmark. For code, checkpoints, and more examples, please visit our website: harp-flute.github.io


## 精读解读（中文）
### 一、研究动机
真实环境中的机器人策略需要在未见场景和超出训练数据分布的任务上持续工作，仅靠扩大预训练难以保证部署后的持续改进。核心难点在于如何把先验知识引入经验学习，使机器人能够借助事后视角理解错误并决定如何改进行为。HARP 旨在实现语言条件机器人策略的自主改进，让策略在交互中不断从成功、失败和潜在风险中学习。

### 二、技术方案（Method）
HARP 以视觉语言模型作为先验知识和语义推理模块，对机器人交互经验进行事后反思，判断哪些决策导致成功、失败或在未发生失败时引入风险。反思结果被转化为与整体任务策略对齐的子任务级纠正信号，并用于监督高层策略的持续更新，使其更好引导语言条件低层策略执行后续交互。推理阶段引入基于 VLM 的前瞻评论器 FLUTE，通过 best-of-N 候选评估选择最有希望的策略输出；作者将 HARP 与 FLUTE 实例化到自动驾驶任务中。

### 三、结果（Result）
在 Bench2Drive 的困难子集上，HARP 与 FLUTE 组合相比基础策略取得 8.5% 的驾驶性能提升；在 Fail2Drive 的子集上取得 17.5% 的提升。结果表明，利用 VLM 事后反思生成子任务级监督并更新高层策略，再结合推理时 best-of-N 前瞻筛选，能够有效改善语言条件机器人策略在挑战性场景中的表现。

### 四、结论（Conclusion）
HARP 提供了一种通过事后反思实现语言条件机器人策略自主改进的通用框架，将 VLM 的先验语义推理转化为可监督的高层策略更新信号，并在推理时利用 FLUTE 进行候选筛选。自动驾驶基准上的增益说明该思路可提升基础策略在困难与失败相关场景下的性能。该方法为机器人策略从自身经验中持续学习提供了可复现的框架，但其更广泛任务上的泛化性和部署成本仍需进一步验证。

### 五、方法论与关键技术细节
方法关键点包括：以 VLM 对交互轨迹进行事后语义反思，区分成功决策、失败决策和潜在风险决策；将反思反馈转成子任务级纠正，并与整体任务策略对齐；用这些纠正监督高层策略更新，低层策略保持语言条件执行；推理时用 FLUTE 对多个候选输出做前瞻评判并执行 best-of-N 选择。实现上依赖 VLM 先验与语义推理质量，best-of-N 会增加推理计算开销，且实验主要在 Bench2Drive 和 Fail2Drive 的特定子集上验证，跨任务泛化与 VLM 误判风险是潜在局限。
