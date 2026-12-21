# Reinforcement Learning for Adaptive Dispatch Timing and Order Consolidation in Drone Delivery Fleets

- 区域：精读区
- 排名：8
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Ibrahim Althamary, Yunes Alqudsi, Talal Alkharobi, Gamil Ahmed
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29461v1) · [PDF](https://arxiv.org/pdf/2612.29461v1)

## TLDR
This paper proposes a hierarchical attention reinforcement-learning policy that adaptively decides whether to wait, how long to wait, or which feasible trip to dispatch in a partially observed event-driven drone-fleet dispatch model, and simulations in Dammam show it reduces combined energy, delivery-time, lateness, and unfinished-order cost versus batching and tuned rules, with the option to wait most valuable at low arrival rates.

## Abstract
Immediate dispatch can shorten delivery times but limit opportunities to consolidate orders. We model dispatch as a partially observed, event-driven semi-Markov decision process. For each available drone, a hierarchical attention policy chooses whether to wait or dispatch and then selects a wait duration or a feasible trip. A safeguard disables waiting if a trip is feasible and either the backlog is large or deadline slack is low. During training, we replay all allowed actions at each sampled decision using identical future orders. We simulated 4 DJI Matrice 600 Pro drones in three districts of Dammam, Saudi Arabia. We calibrated the energy model to two published hover durations and derived 8 weather classes from airport observations. Episode cost combines energy use, delivery time, lateness, and unfinished orders. Across 300 paired test episodes per arrival rate and 5 training seeds, mean cost was 0.026 to 0.125 lower for the learned policy than for 5-minute batching and two tuned rules. All nine comparisons favored the learned policy under the Bonferroni-adjusted decision rule. All methods delivered every order in the core tests. At 0.5 orders/min, the learned policy used 5.2 Wh more per order than the threshold rule but reduced mean delivery time by 4.4 min. Removing the option to wait increased cost most at this rate. At 1.5 orders/min, we detected no cost difference when we removed that option. Rolling OR-Tools used less energy per order than the learned policy but had a higher mean episode cost at each core rate.


## 精读解读（中文）
### 一、研究动机
即时派发可缩短配送时间，但会减少订单合并机会；无人机舰队需要在部分可观测和需求不确定条件下自适应决定等待与派发时机，以在能耗、配送时间、迟到和未完成订单之间取得平衡。

### 二、技术方案（Method）
将派发建模为部分可观测、事件驱动的半马尔可夫决策过程；对每架可用无人机，分层注意力策略先选择等待或派发，再选择等待时长或可行行程，并在存在可行行程且积压较大或截止期松弛较低时由安全保护禁用等待。训练时在每个采样决策点回放所有允许动作，并使用相同未来订单序列进行反事实评估。仿真设置4架DJI Matrice 600 Pro无人机、沙特达曼三个区域，能耗模型用两个已发表悬停时长校准，并从机场观测构造8类天气；回合成本综合能耗、配送时间、迟到和未完成订单，并与5分钟批处理、两个调参规则及滚动OR-Tools对比，在每个到达率下使用300个配对测试回合和5个训练种子。

### 三、结果（Result）
学习策略的平均成本比5分钟批处理和两个调参规则低0.026至0.125，九项比较在Bonferroni校正决策规则下均支持学习策略，且核心测试中所有方法均完成全部订单。在0.5订单/分钟时，学习策略比阈值规则每单多耗5.2 Wh，但平均配送时间缩短4.4分钟；移除等待选项在该到达率下导致成本增加最大。在1.5订单/分钟时，移除等待选项未检测到成本差异。滚动OR-Tools每单能耗低于学习策略，但在各核心到达率下平均回合成本更高。

### 四、结论（Conclusion）
自适应等待与分层注意力决策能在中低负载下通过订单合并降低综合成本，而高负载下等待的边际价值下降；学习策略并非单纯节能，而是在低到达率下以略高能耗换取更短配送时间。滚动OR-Tools虽更节能，但综合成本不占优，说明将派发时机与订单合并联合优化比仅优化路径或能耗更关键。

### 五、方法论与关键技术细节
关键实现包括事件驱动半马尔可夫建模、分层注意力策略的两阶段动作分解、在可行行程存在且积压大或截止期松弛低时禁用等待的安全保护，以及训练中在采样决策点对所有允许动作使用相同未来订单进行回放。数据与仿真基于4架Matrice 600 Pro、达曼三个2 km×2 km区域、8类天气和经两个悬停时长校准的能耗模型；成本函数同时包含能耗、配送时间、迟到和未完成订单。统计评估采用每个到达率300个配对测试回合、5个训练种子和Bonferroni校正；核心测试所有方法均完成全部订单。局限性在于结论主要来自仿真与核心到达率测试，外场部署、真实需求偏差及更极端压力场景仍需验证。
