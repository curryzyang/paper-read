# Post-training World Models for Control

- 区域：精读区
- 排名：3
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Francesco Capuano, Tanish Baranwal, James Harvey, Alex Goldie, Uljad Berdica, Lucas Maes, Bidipta Sarkar, Mattie Fellows, Ingmar Posner, Joao F Henriques, Jakob N Foerster
- 机构：Université de Montréal, University of Oxford, Mila
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29520v1) · [PDF](https://arxiv.org/pdf/2612.29520v1)

## TLDR
This paper shows that JEPA world models can be directly post-trained for non-differentiable planning performance via zeroth-order optimization, raising average control success from 67% to 88% without hand-engineered control heuristics or an external policy module.

## Abstract
The premise of Joint Embedding Predictive Architecture World Models (JEPA WMs) is to enable planning by predicting dynamics in latent space. Yet JEPA WMs are never trained for planning itself, so prior works focusing on downstream performance rely on hand-engineered modifications deemed useful for control, such as using expert demonstrations, auxiliary loss terms, or more sophisticated planners. In contrast, we present a recipe to directly train WMs for planning: first, learn environmental dynamics from offline data via a standard JEPA objective; then, post-train for downstream performance using zeroth-order optimization. On new, challenging control tasks, post-training raises the average success rate across four simulated environments from 67\% to 88\% under the reference planning budget, and from 28\% to 55\% under \(30\times\) more restricted planning. In both settings, post-trained WMs outperform many methods that rely on hand-engineered heuristics: a Bitter Lesson for training world models for control.


## 精读解读（中文）
### 一、研究动机
JEPA世界模型的核心前提是在潜空间中预测动力学以支持规划，但现有JEPA WM只训练潜空间动力学预测，从未针对规划本身优化；下游规划性能不可微，因此已有工作多依赖专家演示、辅助损失或更复杂规划器等手工启发式。作者希望直接把下游控制性能纳入世界模型训练，而不依赖外部策略模块或任务特定启发式。

### 二、技术方案（Method）
方法采用两阶段配方：首先利用离线、非专家、无奖励数据，以标准LeJEPA目标训练JEPA世界模型，即最小化下一潜状态预测的MSE并加入SIGReg防坍缩正则；随后固定一个非参数规划器（如CEM），从起始观测编码得到起始潜变量，采样候选动作序列并由世界模型预测终点潜变量，按预测终点与目标潜变量的成本选择动作执行；环境仅返回最终稀疏距离奖励或成功率，作者用零阶优化（Evolutionary Strategies类方法，并结合低秩扰动以支持大规模模型和种群）直接更新世界模型参数，使规划性能最大化。

### 三、结果（Result）
在四个模拟控制环境中，后训练将参考规划预算下的平均成功率从67%提升到88%，并在规划预算收紧30倍时从28%提升到55%；两种设置下，后训练后的世界模型均优于多种依赖手工启发式的方法。

### 四、结论（Conclusion）
JEPA预训练加零阶后训练构成一种简单、通用的世界模型控制训练配方：它不训练外部策略模块，而是直接改进世界模型本身，使固定规划器能够以更少搜索获得更高成功率。结果表明，针对不可微的下游规划指标直接后训练世界模型，比依赖任务特定启发式更有效，体现了控制世界模型训练中的“苦涩教训”。

### 五、方法论与关键技术细节
关键实现细节包括：预训练使用离线任务无关、无奖励数据，损失为下一潜变量MSE加λ倍SIGReg防坍缩正则；后训练通过在线环境交互获得稀疏的最终距离奖励/成功率，规划器采用CEM类采样搜索并最小化目标潜变量与预测终点潜变量之间的成本；不引入可学习策略模块，避免策略与模型参数的混合更新及策略补偿世界模型缺陷的问题；零阶优化天然适配不可微目标，低秩扰动缓解朴素ES在高维参数和大种群下的内存与计算瓶颈；局限性在于后训练需要在线交互和稀疏奖励，实验仅覆盖四个模拟环境，且规划预算、超参数与计算成本仍影响可复现性。
