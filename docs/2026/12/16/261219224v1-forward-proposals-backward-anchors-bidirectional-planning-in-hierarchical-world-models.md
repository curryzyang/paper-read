# Forward Proposals, Backward Anchors: Bidirectional Planning in Hierarchical World Models

- 区域：精读区
- 排名：10
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Yican Zhao, Haoyu Liu, Ruizhe Wang, Bolin Yang, Miao Xu, Fuji Yang, Bingo Wing-Kuen Ling, Zelin Zang
- 机构：Southern University of Science and Technology, Chinese Academy of Sciences, Zhejiang University, Tsientang Institute for Advanced Study
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19224v1) · [PDF](https://arxiv.org/pdf/2612.19224v1)

## TLDR
FoBA is a bidirectional planner for frozen hierarchical JEPA world models that splices goal-conditioned backward anchors onto learned forward proposals and uses a calibrated reachability head to reject and rank candidates, substantially improving success on visual planning benchmarks without fine-tuning the world model or exceeding the official planner’s model FLOPs.

## Abstract
Hierarchical world models plan from pixels by searching for action sequences whose predicted outcome matches a goal. Every plan grows forward from the current state, so when the direct route is blocked the most promising candidates all lead into the obstacle. We introduce FoBA, a planner for frozen hierarchical JEPA models that pairs learned forward proposals with a backward module. The module generates backward anchors, candidate plan endings conditioned on the goal that are spliced onto forward prefixes, and a reachability head that rejects splices moving away from the goal and ranks all candidates with a penalty calibrated to its held-out error. Without fine-tuning the world model, FoBA beats every released LeWM, H-JEPA and HWM model with its official planner on all seven standard and hard tasks of Push-T, Cube, AntMaze and FourRoom. On the same frozen model it lifts the official planner's success rate by up to 47 percentage points (pp), from 56.5% to 96.8% on Cube, 68.7% to 96.3% on AntMaze, 55.0% to 95.8% on a hard FourRoom layout and 3.5% to 50.5% on the hardest one, using no more model FLOPs per episode than the official planner (63% of them on AntMaze). With search budgets of up to eight times the default, the official planner's best tested configuration stays 5 to 39 pp below FoBA. On harder task variants the backward module adds up to 12.7 pp and cuts closed-door stalls by a quarter.


## 精读解读（中文）
### 一、研究动机
分层世界模型从像素进行规划时通常只在当前状态向前搜索动作序列，使预测结果接近目标；但当最短潜空间路径被墙、关闭的门或需绕推的物体阻挡时，最 promising 的前向候选会集中撞向障碍，梯度细化还会把候选进一步推入该局部最优，导致智能体在障碍前振荡直至回合结束。

### 二、技术方案（Method）
FoBA 保持分层 JEPA 世界模型完全冻结，仅替换规划器的提议与排序方式：用无奖励轨迹构造 hindsight 三元组训练一个目标条件混合密度前向策略，一次性生成多个候选动作序列并以官方代价评分；同时训练后向模块，其中后向策略生成以目标为条件的候选计划终点（backward anchors），再与前向前缀拼接，reachability head 估计状态到目标的剩余步数，拒绝使拼接点远离目标的候选，并用按 held-out 误差校准的惩罚项对所有前向与拼接候选统一排序。推理时在携带后向模块的层级从当前状态展开前向提议、生成并验证后向锚点拼接，选取得分最高候选并执行首个动作块后重规划；顶层前向提议只作为官方求解器的初始种子，世界模型本身不微调。

### 三、结果（Result）
在 Push-T、Cube、AntMaze、FourRoom 的七个标准与困难任务上，FoBA 在相同冻结模型下超过所有已发布 LeWM、H-JEPA、HWM 模型配官方规划器的结果，并将同一模型官方规划器成功率最高提升 47 个百分点：Cube 从 56.5% 到 96.8%，AntMaze 从 68.7% 到 96.3%，困难 FourRoom 从 55.0% 到 95.8%，最难布局从 3.5% 到 50.5%。每回合模型 FLOPs 不多于官方规划器，在 AntMaze 上仅为其 63%；即使官方规划器使用最高 8 倍默认搜索预算，其最佳配置仍比 FoBA 低 5 至 39 个百分点。困难变体上后向模块最多再贡献 12.7 个百分点，并将 FourRoom 的关门停滞从 1800 回合中的 512 次降至 375 次。

### 四、结论（Conclusion）
前向提议与目标侧后向锚点的双向候选池，加上经校准的 reachability 评分，可以在不微调分层世界模型的前提下显著缓解前向搜索在障碍物前的局部最优问题，并在多个视觉规划基准和更难布局上稳定超越官方规划器及更强搜索预算。机制消融表明后向策略与 reachability head 的贡献随任务变化：长距离目标下后向锚点本身带来主要增益，而 FourRoom 中 reachability head 更像重排前向计划的 critic；这支持将目标侧生成与校准可达性判断作为冻结世界模型规划器的通用增强。

### 五、方法论与关键技术细节
训练数据仅需无奖励离线轨迹，通过随机时间偏移与目标增强构造 hindsight 监督；前向策略为 K 分量混合密度网络，前向候选池包含采样序列与零动作回退，顶层用比例 ρ 混合前向提议与原始高斯先验种子；后向策略学习 hindsight 段的结束动作或动作块，底层输出最后动作及其前驱，顶层输出到目标的动作序列；reachability head 回归时间距离，并用 held-out RMSE 校准惩罚，dead zone 使候选与最佳代价差距小于约四分之一该误差时惩罚为零，去除 dead zone 会使 FR-Hard 成功率下降 14 点。关键约束是后向模块只加在一个层级、所有候选共享同一校准得分且测试时不检索训练状态或使用地图；惩罚权重、dead zone 等超参和完整层级选择需参考附录设置，论文正文未给出全部数值。
