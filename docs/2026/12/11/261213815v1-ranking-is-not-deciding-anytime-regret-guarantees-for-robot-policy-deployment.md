# Ranking Is Not Deciding: Anytime Regret Guarantees for Robot Policy Deployment

- 区域：精读区
- 排名：4
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Hamed Khosravi, Ville Kuosmanen, Felix Widmaier, Xiaoming Huo
- 机构：Max Planck Institute for Intelligent Systems, Georgia Institute of Technology, Armnet
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13815v1) · [PDF](https://arxiv.org/pdf/2612.13815v1)

## TLDR
DRIVE provides anytime high-confidence regret bounds after every robot trial, enabling teams to adaptively test and stop only when a deployed policy is certifiably near-best while minimizing robot time.

## Abstract
A robotics team may have several trained policies for the same task but needs to choose one to deploy. Each policy controls the robot's actions, and choosing a poor one can lead to repeated failures. To compare them, the team can run each policy on a real robot, but these trials require robot and operator time. With limited trials, one policy may appear best even when another performs better. This raises a practical question: is there enough evidence to deploy the current choice, or should we spend more time testing? Simulation-based evaluation offers inexpensive policy estimates, but real-robot deployment still requires accounting for performance uncertainty. Sequential methods guide testing and stopping, but their estimates of the risk of a poor choice can be loose or unavailable before stopping. We seek to determine when there is enough evidence to confidently deploy a policy close to the best with minimal robot time. We introduce DRIVE (Deployment Regret Inference via Experiments), which gives a high-confidence bound on how much worse the chosen policy could perform than the best after every trial. The bound remains valid even if testing stops early. DRIVE can asymptotically minimize testing cost for a chosen performance gap. It also allows teams to start with a less strict performance requirement and tighten it as testing continues, with theoretical guarantees for both. Across all 12 ArmnetBench tasks, DRIVE selects the highest-ranked policy, yet the recorded trials certify a 10-percentage-point deployment guarantee on only one. DRIVE reduces testing time in replays of recorded trials and in simulated vision-language-action evaluations. In live SO-101 and TriFinger experiments, DRIVE adaptively selects robot trials and requires the fewest trials to certify deployment.


## 精读解读（中文）
### 一、研究动机
机器人团队常在同一任务上训练多个策略却只能部署一个，真实机器人试验耗费机器人与操作员时间；少量试验下经验排名第一的策略未必可靠，而现有序列评估方法在停止前的错误选择风险界往往较松或不可用。论文因此要在最少机器人时间下判断何时已有足够证据，能以高置信度部署一个与最优策略性能差距不超过给定容差的策略。

### 二、技术方案（Method）
DRIVE将每个策略的成败或[0,1]得分视为伯努利或均值观测，按策略对维护与累计KL散度相容的候选取值对，并以Jeffreys混合惩罚构造每对在任意时刻均成立的高概率置信集，从而得到plausible world set。每轮试验后，它同时考察经验领先策略和基于独立置信区间的minimax候选，用候选对中对手相对优势的上确界计算所选策略的最坏遗憾上界，并向上取整保证数值安全；若上界不大于epsilon则停止并认证部署，否则按不确定性和单次试验成本选择下一策略，通过解采样分配优化确定目标样本数，并支持固定容差与逐步收紧容差的steering模式。

### 三、结果（Result）
在ArmnetBench全部12个任务上，DRIVE虽都选中经验排名最高策略，但记录试验仅能在1个任务上认证10个百分点部署保证，说明排名并不等于可部署决策。回放记录试验和模拟视觉-语言-动作评估中，DRIVE缩短了测试时间；在SO-101与TriFinger实机实验中，它自适应选择试验并需要最少试验次数完成认证，且实机评估累计超过90机器人小时。

### 四、结论（Conclusion）
DRIVE把机器人策略选择表述为带随时有效遗憾证书的序贯决策问题，使团队可在每次试验后获得当前部署选择的最坏遗憾界，并可在证据不足时继续测试、证据充分时提前停止。其理论保证覆盖随时有效性、给定性能差距下的渐近测试成本最优性以及容差逐步收紧；实验支持其在真实机器人部署认证中减少试验成本。

### 五、方法论与关键技术细节
关键实现包括：结果可为二值成功/失败或[0,1]得分，遗憾按成功率或平均得分差定义；每对策略用Bernoulli KL散度加Jeffreys混合惩罚阈值，阈值按delta/(K-1)分配以保证任意时刻联合有效性，并显式向上取整避免数值误差侵蚀证书。算法有n_init热启动，超参含epsilon、delta、steering步长h与上限bar epsilon，停止条件为rho_t不大于epsilon；它维护K个策略的两两相容集，计算与优化随K和候选对数量增长，且保证依赖有限策略菜单、可重复probe与平稳或可处理环境等假设。局限是证书保守性会导致部分任务无法认证目标差距，实验也显示12个ArmnetBench任务中仅1个能认证10个百分点保证。
