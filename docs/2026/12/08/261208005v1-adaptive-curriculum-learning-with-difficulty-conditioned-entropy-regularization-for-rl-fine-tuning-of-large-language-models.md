# Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of Large Language Models

- 区域：精读区
- 排名：2
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Mahmoud Elgenedy
- 机构：Stanford University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08005v1) · [PDF](https://arxiv.org/pdf/2612.08005v1)

## TLDR
This paper proposes combining adaptive three-stage curriculum learning with difficulty-conditioned entropy regularization in RLOO-based RL fine-tuning of LLMs to improve training efficiency and reasoning reliability—especially on harder tasks—while preserving knowledge ceiling performance.

## Abstract
Reinforcement learning (RL) fine-tuning has been shown to significantly improve reasoning capabilities of large language models (LLMs). However, during early training stages of hard tasks, base model rarely solves a problem and reward signal becomes very sparse, making early-stage RL optimization challenging and very inefficient. In addition, using a flat entropy regularization to encourage exploration for hard tasks is suboptimal. We propose combining adaptive curriculum RL training with difficulty based entropy regularization to enhance Reinforce Leave-One-Out (RLOO) algorithm. Specifically, adaptively increasing curriculum complexity based on training accuracy allows the model to warm up fast on easier examples to reach acceptable accuracy, then gradually transition toward more difficult reasoning tasks. In addition, difficulty-conditioned entropy regularization encourages more exploration for difficult examples while avoids unnecessary exploration noise for easier ones. For the Countdown arithmetic reasoning, our proposed combined technique achieves up to 44.7\% and 51.2\% pass@1 on medium and hard difficulty questions respectively, outperforms best settings of flat entropy baselines, while preserving performance at pass@16 knowledge ceiling. In other words, baseline flat entropy tuning can either help with reliability or knowledge ceiling, while our proposed algorithm is shown to enhance reliability while maintaining knowledge ceiling. We also observe smoother training dynamics and better generalization with curriculum learning, especially with an extended intermediate difficulty stage. Our results highlight that complementing RL fine-tuning with adaptive curriculum and difficulty-based exploration yields more robust and efficient training.


## 精读解读（中文）
### 一、研究动机
RL微调能显著提升大语言模型的推理能力，但在困难任务的早期训练中，基础模型很少解出问题，奖励信号稀疏，导致优化困难且效率低。同时，对所有样本使用统一的平坦熵正则并不合理：简单题本已较确定，额外探索会引入噪声，而困难题才更需要多样化探索。

### 二、技术方案（Method）
论文在RLOO框架上结合自适应三阶段课程学习与按难度条件化的熵正则。数据为Countdown算术推理，按难度分为3数题（easy）、4数题且目标值≤55（medium）和4数题且目标值>55（hard）；训练先用easy，当滚动窗口（W=30）平滑准确率≥0.7进入第二阶段，medium准确率达到τ2后进入hard阶段，默认τ2=0.3、扩展设置τ2=0.4，并设有hard性能下降时的回退机制。RLOO每组采样k=8个回答，用组内留一平均奖励作基线，损失由策略梯度、KL约束和熵项组成；难度条件化熵系数在最佳配置中设为easy=5×10⁻⁵、medium=hard=2×10⁻⁴，使难题探索更强、简单题噪声更少。

### 三、结果（Result）
在Countdown测试中，组合方法在medium和hard子集上分别达到44.7%和51.2%的pass@1，优于平坦熵基线的最佳设置，同时保持pass@16知识上限不下降。平坦高熵（10⁻³）偏向维持pass@16但pass@1较低，平坦低熵（2×10⁻⁴）提升pass@1却牺牲知识上限，而所提方法避免了这一可靠性—知识上限权衡。训练曲线还显示课程学习带来更平滑的动态，扩展medium阶段（τ2=0.4）时泛化更好。

### 四、结论（Conclusion）
结果表明，将自适应课程调度与难度条件化探索结合到RLOO中，可在不牺牲知识上限的前提下提升困难推理任务的可靠性，并改善训练稳定性和样本效率。作者据此认为，按难度逐步增加数据难度并匹配探索强度，是提升LLM强化学习微调鲁棒性与效率的有效方向。

### 五、方法论与关键技术细节
实验以Qwen2.5-0.5B的Countdown SFT检查点为起点，奖励为表达式正确则1否则0；训练100步、batch size 128、梯度累积128、学习率1×10⁻⁵、k=8，基础KL系数和熵系数均为0.001。课程以滚动窗口W=30的按难度平滑准确率触发阶段转换，要求窗口填满且满足各阶段最小步数；难度阈值用4数题目标值中位数55划分medium/hard。评估包括easy/medium/hard上的pass@1/2/4/8/16、平滑训练准确率、KL散度和重要性权重；局限性在于仅在单一小型模型和Countdown任务上验证，训练步数较短，且激进熵配置可能导致策略不稳定。
