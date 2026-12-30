# Data, Training Duration and Repeatability: Real-Trained SO-101 Policies Evaluated in a Digital Twin

- 区域：精读区
- 排名：6
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Simon Cowling
- 机构：fysical.ai
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45470v1) · [PDF](https://arxiv.org/pdf/2612.45470v1)

## TLDR
This study evaluates ACT, SmolVLA, and π₀.₅ on an SO-101 pick-and-place task in a calibrated digital twin, finding that success rises strongly with demonstration count while extra training duration has small or inconsistent effects, and that variation across training runs and evaluation placements can be large enough to alter conclusions about closed-loop policy performance.

## Abstract
How do demonstration count and training duration affect closed-loop imitation learning, and how well do the results repeat? We train ACT, SmolVLA and $π_{0.5}$ on nested subsets of 12 to 200 demonstrations of an SO-101 pick-and-place task, at up to five training lengths from 0.25 to 4 times a length fixed in advance for each policy and data level (the centre). We evaluate 123 grid checkpoints in 9,840 rollouts in a digital twin of the bench, on ten placements with position and lighting variants. ACT has three full training grids; the other policies have one each. The twin was calibrated against earlier bench results. For the three retained policies, twin success exceeded bench success by 25 points under standard conditions (43 of 60 against 14 of 30). The effect of training duration on hardware remains untested. Averaged over the three longest grid settings, twin success rises from 24% to 83% for ACT, 15% to 79% for SmolVLA and 44% to 99% for $π_{0.5}$ between 12 and 200 demonstrations. Training for four times the centre instead of the centre adds 3.4 percentage points for ACT on average (9.2, 0.0 and 1.0 in its three runs) and 2.8 for SmolVLA. Under the branched schedule, $π_{0.5}$ loses 30 points at both 12 and 25 demonstrations between half and four times the centre; its best tested lengths there reach 68% and 94%. On 40 additional placements under standard conditions the same checkpoints lose 17.5 and 12.5 points. At 25 demonstrations and 100,000 steps, two ACT runs with similar full-chunk action errors succeed in 60 and 33 of 80 trials. Four placements, singled out after the results were seen, account for the entire net difference. Under standard conditions the advantage narrows from 35 points on the original ten placements to 5 on the additional 40. These results show how training runs and placement selection can affect estimates of closed-loop performance on this task.


## 精读解读（中文）
### 一、研究动机
研究关注在低成本 SO-101 机械臂的闭环模仿学习中，演示数量与训练时长如何共同影响策略成功率，以及单次训练与有限评测位置下的结果是否可重复。现有配方通常只给一个固定训练步数、每个配置只报告一次训练运行，难以判断性能不足来自数据量还是训练不足，也缺少对种子间波动和评测位置选择偏差的量化。

### 二、技术方案（Method）
在 12 至 200 条嵌套演示子集上训练 ACT、SmolVLA 和 π0.5，并为每个策略与数据量预设中心训练步数，在其 0.25、0.5、1、2、4 倍处设置最多五个训练长度；SmolVLA 与 π0.5 采用恒定学习率加分支式冷却调度共享主训练运行，ACT 直接取主运行检查点。用经真实台架结果校准的 Isaac Sim 数字孪生，在 10 个位置与光照变体上对 123 个网格检查点执行 9840 次闭环 rollout，并补充 40 个新位置上的 560 次 rollout，同时记录离线留出动作误差及孪生与台架的一致性指标。ACT 额外完整重复三次训练网格以直接估计训练运行间变异，并用预设规则比较同一检查点在不同运行和位置集上的表现。

### 三、结果（Result）
对三种保留策略取三个最长训练网格设置平均，演示数从 12 增至 200 时孪生成功率由 ACT 的 24% 升至 83%、SmolVLA 的 15% 升至 79%、π0.5 的 44% 升至 99%；训练到中心步数的 4 倍相对中心仅平均增加 ACT 3.4 个百分点、SmolVLA 2.8 个百分点，而 π0.5 在分支调度下于 12 和 25 条演示时从半倍到四倍中心反而损失 30 个百分点。校准显示孪生标准条件下成功率比台架高 25 个百分点，即 43/60 对 14/30。重复性方面，25 条演示、10 万步的两个 ACT 运行在离线动作误差相近时分别取得 60/80 与 33/80，四个事后挑出的位置解释了全部净差异；同一批检查点在新增 40 个位置上标准条件成功率下降 17.5 与 12.5 个百分点，原有 10 个位置上的 35 个百分点优势缩小为 5 个百分点。

### 四、结论（Conclusion）
演示数量是闭环成功率的主要驱动因素，额外延长训练通常收益有限，且在 π0.5 的分支调度下可能明显损害低数据设置；训练运行间变异和评测位置选择足以主导或反转看似显著的性能差异。数字孪生适合进行大规模筛选，但与真实台架存在系统偏差，且训练时长对硬件的效果尚未验证，因此该任务的策略比较应报告多次运行、多种位置集与不确定性。

### 五、方法论与关键技术细节
数据为 225 条遥操作演示，训练时裁掉演示开始前的空闲段；输入为 30 Hz 的双 640×480 相机与六个关节位置，SmolVLA 和 π0.5 另接语言指令，ACT 无语言输入。参考配置包括 ACT 动作块 100、SmolVLA 与 π0.5 动作块 50 且流匹配推理 10 步，所有策略同步推理、完整执行动作块且不做时间集成；SmolVLA 仅训练动作专家并冻结 VLM，π0.5 全量微调并启用 EMA 0.99，训练使用 LeRobot 固定提交与预设种子及预注册式分析规则。孪生通过相机标定、手眼标定、夹爪几何测量和负载下垂测量校准， grasped 判定为夹爪垫接近球面 8 mm 内，评测指标包括均方根曲线误差、Spearman ρ、Pearson 相关与平均最大排名违规。关键局限是扩散策略因孪生未充分验证而被排除、仅三种策略保留、训练时长对真实硬件未测试，且 10 个原始位置与事后选出的四个位置会显著影响差异估计。
