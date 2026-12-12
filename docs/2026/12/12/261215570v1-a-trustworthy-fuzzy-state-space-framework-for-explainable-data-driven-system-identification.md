# A Trustworthy Fuzzy State-Space Framework for Explainable Data-Driven System Identification

- 区域：精读区
- 排名：6
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Ertuğrul Keçeci, Tufan Kumbasar
- 机构：Istanbul Technical University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15570v1) · [PDF](https://arxiv.org/pdf/2612.15570v1)

## TLDR
The paper proposes xFSS, an explainable fuzzy state-space framework for trustworthy data-driven nonlinear system identification that combines additive rule-level interpretability, stability-by-design parameterization, attention-based scheduling for coupled dynamics, and a quasi-LPV control-oriented representation with reliable end-to-end training, achieving competitive or superior accuracy while providing stability and interpretability guarantees.

## Abstract
Data-driven System Identification (SysID) requires models that are not only accurate but also stable, interpretable, and reliably trainable. This work proposes \emph{explainable fuzzy state-space (xFSS)} models for trustworthy nonlinear SysID. xFSS employs an additive fuzzy state-space structure that preserves interpretability while providing stability-by-design consequent parameterization for stable state-transition dynamics. To capture coupled dynamics, xFSS employs a generalized fuzzy mapping that decouples the antecedent and consequent spaces, thereby increasing the model's representational capacity. The attention-based scheduler jointly governs the state-transition and output equation of the dynamic model, enabling flexible state--input scheduling and scheduling-dependent output dynamics while preserving rule-level interpretability. The proposed xFSS model admits a quasi-linear parameter-varying state-space representation, providing a control-oriented interpretation of the learned dynamics. An efficient end-to-end learning method is further developed to improve training reliability while preserving the fuzzy partitions. Experiments on SysID benchmarks demonstrate that xFSS achieves performance comparable to or better than state-of-the-art SysID models, while additionally providing stability guarantees, rule-level interpretability, and a control-oriented interpretation. These results establish xFSS as a promising approach to trustworthy data-driven SysID.


## 精读解读（中文）
### 一、研究动机
数据驱动系统辨识不仅要求预测精度，还需要动态稳定性、可解释性和训练可靠性；NODE/NSS 等神经模型精度强但控制视角下难以解释且稳定与训练可靠性缺乏保证，而 xFODE 虽具可解释性却存在稳定性不足、难以捕捉耦合动态以及增量状态表示受限的问题。因此本文旨在构建同时兼顾精度、稳定性、可解释性与可靠训练的模糊状态空间框架。

### 二、技术方案（Method）
面向部分可观测非线性系统，以离散状态更新建模状态转移与输出映射，采用加性模糊状态空间将动力学分解为可解释模糊规则；对每条规则使用三角隶属函数并保持 Ruspini 划分，规则后件以仿射形式参数化并嵌入稳定性约束以实现稳定状态转移，同时用广义模糊映射解耦前件与后件空间以提升表达能力。模型引入注意力调度器生成仅用于前件的调度变量，联合控制状态转移方程和输出方程，并将学习到的动力学表述为准 LPV 状态空间；训练采用保持模糊划分的端到端学习方法估计状态与参数。

### 三、结果（Result）
在 SysID 基准实验中，xFSS 的辨识与预测性能与现有先进神经及模糊 SysID 模型相当或更优，并额外提供设计稳定性保证、规则级可解释性和控制导向的 qLPV 解释。摘要未给出具体误差数值，但可复现的核心结论是：在不牺牲辨识精度的前提下获得稳定性、可解释性与训练可靠性等可信属性。

### 四、结论（Conclusion）
xFSS 为可信数据驱动系统辨识提供了一个统一框架，将高辨识性能与动态稳定性、规则级可解释性、可靠端到端训练及控制导向解释结合起来，适合支撑后续分析、监控与控制设计。

### 五、方法论与关键技术细节
关键实现包括离散欧拉式状态更新、部分可观测状态估计、单输入模糊系统加性分解、三角隶属函数左右端点与中心耦合以保持 Ruspini 划分、后件仿射参数化及稳定性约束、前件-后件空间解耦、注意力调度器、qLPV 表示和保持模糊划分的端到端训练。局限性在于原始 xFODE 的增量状态实现约束状态表示且独立模糊系统难以捕捉耦合动态，xFSS 仍需在可解释划分、稳定性约束与表达能力之间权衡，复杂度随规则数和状态维数增长；可用文本未列出具体损失、超参数和实验数值。
