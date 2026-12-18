# Offline Abstract World Model for Autonomous Racing from LiDAR

- 区域：精读区
- 排名：5
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Aimen Boukhari
- 机构：École Nationale Supérieure d'Informatique (ESI)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27239v1) · [PDF](https://arxiv.org/pdf/2612.27239v1)

## TLDR
This paper adapts an offline, reward-free, skill-conditioned abstract world model (OPOSM) to LiDAR-only, map-free F1TENTH autonomous racing, using CEM to plan over skills at inference and achieving an 82% lap-completion rate on unseen tracks versus 67% for offline IQL and 42% for online PPO-LSTM.

## Abstract
Autonomous racing remains challenging due to the difficulty of generalizing learned driving policies to unseen tracks. Conventional approaches often rely on explicit state estimation, which can introduce computational overhead and sensitivity to estimation errors. Although deep reinforcement learning (RL) has shown promising results in autonomous racing, particularly in F1TENTH, online training requires extensive environment interactions and can lead to collisions and vehicle damage. Offline learning offers an alternative by reducing the need for online experimentation. Recent advances in world models have demonstrated their potential for model-based planning and control in robotics. Inspired by recent developments in offline world modeling, this work investigates the application of Online Planning with Offline Skill Models (OPOSM) to autonomous racing. The OPOSM framework is adapted to F1TENTH by modifying its planning procedure and relying exclusively on LiDAR observations, without requiring explicit state estimates. During inference, the learned world model is used to evaluate candidate skill sequences, while the Cross-Entropy Method (CEM) iteratively optimizes them to maximize the predicted driving reward, enabling planning without further online training. Experimental results show that the proposed approach achieves an 82% lap-completion rate on unseen tracks, compared with 67% for the offline baseline IQL and 42% for the online baseline PPO-LSTM.


## 精读解读（中文）
### 一、研究动机
自主赛车学习的核心难题是策略难以泛化到未见赛道：经典方案依赖离线建图与在线状态估计，带来计算开销并对估计误差敏感；在线深度强化学习（如PPO）虽在F1TENTH上表现优异，但需要大量环境交互且探索阶段的碰撞代价高，在实车上不安全。离线学习可从固定数据集训练以避免在线试错，而世界模型与时间抽象技能（skills）提供了样本高效路径。本文因此探究把OPOSM（Online Planning with Offline Skill Models）这一无奖励、离线的技能条件世界模型框架迁移到仅用LiDAR、无地图的F1TENTH赛车，验证其在未见赛道上的零样本泛化能力。

### 二、技术方案（Method）
整体流水线含三阶段：(1) 在F1TENTH仿真器的Spielberg、Austin、Moscow Raceway三条赛道上，用以赛道中心线为目标的Pure Pursuit控制器在目标速度4/5/6 m/s下采集离线轨迹数据集，并叠加高斯探索噪声（转向σ=0.06 rad、速度σ=0.5 m/s）使数据覆盖偏离中心线与恢复状态，轨迹仅记录LiDAR观测与动作、不含奖励与全局位姿；(2) 训练无奖励的技能条件时间抽象世界模型，观测为前向π弧度视场、均匀降采样至20束并截断到10 m的2D LiDAR扫描，动作为转向∈[-0.4,0.4] rad与目标速度∈[0,8] m/s，共享编码器把20维观测嵌入隐空间；技能为16维连续隐向量z、每个技能在宏时间步T=9个底层控制步上执行，模型包含技能后验q_φ(z|τ_0:T)、技能先验p_ω(z|s_0)、技能条件底层策略π_θ(a|s,z)与时间抽象世界模型p_ξ(s_T|s_0,z)（直接从初始状态预测技能执行后的终态，跳过中间状态以避免一步模型的误差累积），按ELBO联合优化动作对数似然、长时程转移对数似然与KL正则，并采用EM式训练使后验匹配真实因果后验p(z|s,a)∝π_θ(a|s,z)p_ω(z|s_0)，防止后验把不可控环境随机性编码进技能而造成模型过度自信；(3) 推理时把训练好的模型用于采样规划，用CEM对候选技能序列迭代优化（采样、取精英、更新分布），以仅由预测LiDAR扫描构造的无地图净空（clearance）奖励评分，在宏时间尺度上闭环执行策略并周期性重规划，全程无需显式状态估计、地图或进一步在线训练。

### 三、结果（Result）
在19条训练期未见过的留出赛道（held-out tracks）上做零样本评估，该方法圈速完成率达82%（82.5%），显著优于离线RL基线IQL的67%与在线RL基线PPO-LSTM的42%；论文同时报告了碰撞率与圈速两项指标，并通过对执行技能边界处预测LiDAR扫描与实测扫描的定性对比，显示世界模型能较合理地对技能执行后的观测结果进行想象。消融实验进一步考察了推理期规划参数（规划长度、候选种群规模、CEM迭代次数与重规划间隔）对性能的影响，说明性能依赖于规划超参的合理设置。

### 四、结论（Conclusion）
研究表明，完全从离线、无奖励轨迹训练出的时间抽象技能世界模型，配合推理期基于CEM的技能序列规划，可以在仅用原始LiDAR、无地图、无显式状态估计的条件下实现跨赛道泛化，并在未见赛道上超过离线RL（IQL）与在线RL（PPO-LSTM）基线。由于奖励在测试时才指定，同一模型可复用于不同驾驶目标而无需重训练，为安全关键场景下避免在线试错的自主赛车学习提供了可行路径。

### 五、方法论与关键技术细节
关键细节与约束：(1) 数据：3条赛道、Pure Pursuit加高斯噪声（σ_δ=0.06 rad，σ_v=0.5 m/s）的奖励无关离线轨迹，仿真采用单轨动力学模型（μ=1.0489，m=3.74 kg，I_z=0.04712 kg·m²），状态7维但全局位姿(x,y,ψ)被排除在所有网络输入之外以保证无地图、跨赛道迁移；(2) 观测与动作：20束、π视场、10 m截断的LiDAR，转向±0.4 rad、速度0–8 m/s；(3) 模型超参：技能维度d_z=16、宏步长T=9、四个对角高斯分布、共享编码器e_η，损失为式(1)的ELBO（动作对数似然+终态对数似然−KL(q_φ‖p_ω)），并采用EM式后验匹配以抑制后验吸收环境随机性导致的技能效应高估；(4) 规划：CEM对技能序列优化，奖励仅由预测LiDAR计算的净空构成，可复现的对比基线为IQL与PPO-LSTM；(5) 局限：全部实验限于F1TENTH仿真器，未在实车验证；技能宏步长与规划参数需人工设定并已做消融；预测为终态式时间抽象模型，长技能序列的误差传播与LiDAR低维化（20束）在更复杂赛道上的适用性仍是潜在约束。
