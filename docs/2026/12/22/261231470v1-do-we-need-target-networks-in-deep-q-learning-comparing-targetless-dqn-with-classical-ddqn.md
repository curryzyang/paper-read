# Do We Need Target Networks in Deep Q-Learning? (Comparing targetless DQN with classical DDQN)

- 区域：精读区
- 排名：6
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Arunselvan Ramaswamy, Anton Linder
- 机构：Indian Institute of Technology Bombay, Karlstad University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31470v1) · [PDF](https://arxiv.org/pdf/2612.31470v1)

## TLDR
This paper’s finite-time analysis shows that target networks in deep Q-learning contribute only to numerical stability—not to finding an optimal policy or mitigating overestimation—and can be dropped after initial training, while Double DQN’s advantage is only transient and vanishes asymptotically.

## Abstract
We analyze the role of a target network in finding an optimal policy in Deep Q-Learning, an important Deep Reinforcement Learning (DeepRL) algorithm. It is generally regarded as a key component of a successful implementation. We mathematically compare the performance of the DQL with and without a target network in various learning scenarios. We do this by presenting a finite-time analysis for online DQL. We calculate the rate at which the two policies, with and without a target network, diverge. We show that the rate is governed by the average Euclidean distance between the state-actions explored by the two versions. We also found that dropping the target network after some initial training does not affect the quality of the policy found. Surprisingly, we found that dropping the target network reduces training variance, boosting numerical stability in the later training stages. A target network is used by Double Deep Q-Learning (DDQL), a popular variant of DQL, to mitigate the overestimation (of the Q-function) problem. We show that this mitigation is only transient, and they both have identical asymptotic performance. To summarize, our analyses suggest that a target network only contributes to numerical stability, not towards finding an optimal policy or in mitigating the overestimation problem.


## 精读解读（中文）
### 一、研究动机
目标网络通常被视为深度Q学习成功实现的关键组件，但它需要额外存储一份DQN，并且会拖慢更新；同时Double DQN利用目标网络缓解Q函数高估问题。论文旨在从理论上厘清目标网络究竟对寻找最优策略、数值稳定性和高估缓解分别起什么作用。

### 二、技术方案（Method）
论文对在线深度Q学习进行有限时间/渐近理论分析，在平方Bellman损失和小批量梯度更新框架下比较带目标网络与无目标网络的DQN。二者先经过Tw步预热并共享相同初始权重，此后带目标网络版本使用每隔T步同步的θ_t^-作为自举目标，无目标网络版本直接用当前θ_t；在激活函数二阶连续可微、状态与权重有界、步长满足Σγ_t=∞且Σγ_t²<∞、奖励连续等假设下，通过引理证明Q值与梯度有界、相邻迭代Q值差趋于零以及目标网络与在线网络最大Q值差趋于零，并进一步推导两版本策略/权重差异的有限时间发散界。随后将该分析扩展到Double DQN，考察其高估缓解效应的持续性。

### 三、结果（Result）
核心结论是：带目标网络与无目标网络DQN的策略差异速率由两个版本所探索状态-动作对之间的平均欧氏距离控制，而不是由目标网络本身保证更优策略；在初始训练后丢弃目标网络不会损害最终策略质量，反而可降低训练方差并提升后期数值稳定性。对于Double DQN，目标网络对Q函数高估的缓解只是暂时的，带目标网络与无目标网络版本具有相同的渐近性能，因此不能证明DDQN能找到优于DQN的策略。论文以理论界和渐近结论为主，未报告具体数值实验指标。

### 四、结论（Conclusion）
目标网络的主要贡献是训练过程中的数值稳定性，而不是帮助收敛到更优策略或从根本上解决Q函数高估问题；因此可在预热后移除目标网络以减少额外存储和计算，而Double DQN相对DQN的优势不应被理解为渐近策略质量上的必然提升。

### 五、方法论与关键技术细节
关键实现细节包括：损失为小批量平方Bellman误差，目标值含折扣因子α和最大化下一状态动作Q值，目标网络权重每T>1步同步一次；理论假设要求激活函数二阶连续可微（如GELU、sigmoid）、状态与DQN权重几乎必然有界、学习率满足Robbins-Monro条件、奖励连续。分析依赖样本路径相关的紧集、Q函数及梯度有界、相邻迭代变化消失等引理，并将DDQN的高估缓解界定为瞬态效应；局限在于结论主要是数学渐近与有限时间界，未给出大规模实证超参或计算复杂度实验。
