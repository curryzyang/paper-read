# Back to State: Explicit Physical State World Models for Continuous Control

- 区域：精读区
- 排名：4
- 匹配度：5.1/10
- 来源：arxiv
- 作者：Youyuan Long, Gökhan Solak, Heng Zhang, Arash Ajoudani
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41525v1) · [PDF](https://arxiv.org/pdf/2612.41525v1)

## TLDR
S-TD-MPC is a continuous-control world model that propagates normalized physical states alongside learned latent features to provide explicit state predictions, and with MPC-aligned value learning it matches state-of-the-art TD-MPC performance (2.2% higher average return) while enabling zero-shot transfer, deployment-time state constraints, and analytic reward evaluation.

## Abstract
Temporal difference learning for model predictive control (TD-MPC) and its recent variants achieve strong continuous control performance by learning task-oriented latent dynamics and performing short-horizon planning entirely in latent space. For state-based control, however, this removes the physical semantics from imagined trajectories and makes physical state predictions unavailable for deployment-time objectives. Prior work has attempted to recover explicit state predictions from latent world models, but reconstruction-based approaches can suffer substantial performance degradation on challenging high-dimensional continuous control tasks. In this work, we introduce State TD-MPC (S-TD-MPC), which directly propagates the normalized physical state while augmenting it with learned latent features recomputed at each imagined step, providing explicit physical state predictions while retaining strong representation capacity. We further align value learning with MPC through MPC-based Bellman targets and introduce reanalysis via Bellman target bounds to refresh stale planner targets selectively. Beyond the training objective, we study three capabilities enabled by explicit state predictions: zero-shot transfer across tasks with shared dynamics, deployment-time state constraints, and analytic reward evaluation during training. Experiments on challenging continuous control tasks show that S-TD-MPC matches the performance of state-of-the-art methods in the TD-MPC family, achieving an average return 2.2% higher than the strongest baseline, while enabling these constraint-aware and transferable control capabilities.


## 精读解读（中文）
### 一、研究动机
现有 TD-MPC 及其变体面向连续控制时，完全在潜空间内学习面向任务的潜在动力学，并做短时域规划；这对基于状态的控制虽有效，却剥离了想象轨迹中的物理语义，使部署时无法获得物理状态预测。已有工作试图从潜世界模型恢复显式状态预测，但基于重构的方法在高维连续控制任务上性能明显下降。因此，需要一种既提供显式物理状态预测、又保持强表征能力的世界模型。

### 二、技术方案（Method）
作者提出 State TD-MPC（S-TD-MPC）：在想象 rollout 中不再只推演潜变量，而是直接传播归一化后的物理状态，并在每个想象步用当前状态与动作重新计算学习到的潜特征，再把该潜表征与物理状态拼接，送入后续的动力学与价值预测，从而同时获得显式状态与任务导向表征。训练上引入 MPC-based Bellman targets，让价值学习与 MPC 规划目标对齐；并利用 Bellman 目标上下界进行 reanalysis，有选择地刷新陈旧的规划器目标。推理与规划流程：从真实状态出发，逐动作并行展开短时域轨迹，在显式状态空间评估目标与约束并选取动作。

### 三、结果（Result）
在具有挑战性的连续控制任务上，S-TD-MPC 与 TD-MPC 系列最强基线持平，并取得平均回报高 2.2% 的结果；同时验证了显式状态预测带来的三类能力：共享动力学的跨任务零样本迁移、部署时的状态约束满足，以及训练中基于解析奖励的评估。结果表明显式状态建模没有牺牲原有潜空间规划的性能，反而扩展了可用能力。

### 四、结论（Conclusion）
显式传播归一化物理状态、并在每步重算潜特征，是替代重构式状态预测的有效方案：它保留了潜世界模型的表征与规划优势，又恢复轨迹的物理语义，使 TD-MPC 系列能够支持约束感知规划、跨任务迁移与解析奖励计算。S-TD-MPC 在性能与 TD-MPC 系列相当的同时，提供了更实用的部署接口。

### 五、方法论与关键技术细节
关键设计：状态以归一化形式传播，潜特征由编码器在每个想象步用新状态与动作重新计算，而不是依赖解码器重构损失，这避免了重构式方法在高维任务上的性能退化；价值目标采用 MPC 生成的 Bellman 目标，以对齐规划与价值学习；reanalysis 利用 Bellman 目标上下界做选择性刷新，降低陈旧目标带来的偏差。奖励可在训练中以解析形式直接评估。局限来自摘要层面：尚未给出各任务的具体超参数、规划时域与模型规模，部署约束的满足率与迁移任务的具体设置需参考正文与实验表。
