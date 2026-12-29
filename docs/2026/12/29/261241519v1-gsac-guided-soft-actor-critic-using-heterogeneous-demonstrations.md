# GSAC: Guided Soft Actor Critic using Heterogeneous Demonstrations

- 区域：精读区
- 排名：2
- 匹配度：5.3/10
- 来源：arxiv
- 作者：Banafsheh Karimian
- 机构：University of Tehran
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41519v1) · [PDF](https://arxiv.org/pdf/2612.41519v1)

## TLDR
GSAC is a Soft Actor-Critic method that uses off-policy evaluation to select a useful guide policy from heterogeneous demonstrators—without prior knowledge of their relevance or expertise—and incorporates KL-divergence regularization to accelerate learning while preserving independent exploration.

## Abstract
Reinforcement learning (RL) has shown considerable success in a wide range of decision-making problems, yet it often suffers from slow learning and sample inefficiency. Learning from demonstrations can alleviate these limitations by incorporating knowledge from other agents into the learning process. However, most existing approaches assume that demonstrations are collected from agents performing the same task as the learning agent, even when their level of expertise varies. Obtaining such demonstrations can be costly, time-consuming, or even infeasible for complex tasks. In contrast, humans can learn from the experiences of others even when their goals differ. Inspired by this ability, we propose Guided Soft Actor-Critic (GSAC), a reinforcement learning method that leverages heterogeneous demonstrator policies without prior knowledge of their expertise or relevance to the target task. GSAC uses off-policy evaluation to identify a suitable guide policy among the available demonstrators and the learning agent itself. Drawing on the free energy framework, we incorporate a KL-divergence regularization term into the Soft Actor-Critic objective to guide learning while preserving the agent's ability to learn independently. We establish theoretical convergence results in the tabular setting and evaluate GSAC on robotic manipulation tasks. Our experimental results show that GSAC can accelerate learning and improve performance using demonstrators trained on different tasks, while remaining effective in the presence of poor demonstrations.


## 精读解读（中文）
### 一、研究动机
强化学习在复杂决策任务中常因探索效率低、样本需求大而学习缓慢，从示教中学习虽能注入外部知识，但现有方法普遍假设示教者与学习智能体执行同一任务（仅水平不同），而这类示教往往获取成本高甚至在复杂任务中不可行。人类却能借鉴目标不同的他人经验，因此本文研究一个更现实的设定：学习智能体可获得一组共享状态与动作空间、但追求不同目标且专长与相关性均未知的异构示教策略，并判断能否以及如何从中获益。

### 二、技术方案（Method）
GSAC在Soft Actor-Critic框架上引入自由能视角的引导项：学习智能体拥有策略π_φ，同时给定k个示教策略Π_d={π_φ1,…,π_φk}，并为每个示教策略初始化对应的评论家Q_d={Q_θ1,…,Q_θk}；示教策略及其评论家都用学习智能体采集的经验、按标准SAC目标（策略对Boltzmann分布的KL最小化与软Bellman残差最小化）更新。随后利用离策略评估（off-policy evaluation）在学习智能体自身策略与所有示教策略中选出估计表现最优者作为引导策略π_G，并将其以KL正则形式注入学习智能体的演员与评论家目标：J=Σγ^tE[r+αH(π)−λD_KL(π‖π_G)]，当λ=0时退化为标准SAC。理论上先在表格型无限时域折扣MDP中构造导引软策略评估算子T_G^π（其软价值函数V_G同时包含−αlogπ与−λlog(π/π_G)两项），证明其为γ-压缩并收敛到唯一不动点，再通过同时最小化到Q诱导Boltzmann分布的KL与到π_G的KL完成导引软策略改进，从而建立策略改进与收敛性；在连续控制中则按上述流程用学习智能体的回放数据交替更新各示教评论家/策略、做离策略评估选引导策略、再更新学习智能体的演员与评论家。

### 三、结果（Result）
理论上在表格型设定下证明了导引软策略评估算子的压缩性与唯一不动点，以及导引软策略迭代的策略改进与收敛性质。实验在机器人操作任务上表明：GSAC即使使用在不同任务上训练得到的异构示教者，也能加速学习并提升最终性能；面对专家示教时能显著受益，在示教质量较差时仍保持有效而不被误导；与同样处理非最优教师的代表性方法TS2C相比取得更好的表现，并可借助离策略评估在示教不优于自身时退回到独立学习。

### 四、结论（Conclusion）
GSAC说明学习智能体无需假定示教者最优、次优或与目标任务相关，即可通过离策略评估动态挑选合适引导策略并以KL正则把其知识融入SAC优化，在保持自主探索能力的同时获得加速与性能提升。该工作把从示教学习从同任务假设拓展到异构示教者设定，并在理论上给出表格型收敛保证，在机器人操作任务上验证了有效性。

### 五、方法论与关键技术细节
关键假设是示教者与学习智能体共享状态与动作空间，示教者的奖励函数对学习智能体未知，且输入以策略集合Π_d形式给出（可由示教轨迹拟合得到），不同状态/动作空间的示教者留作未来工作；引导策略在示教者与学习智能体自身之间选择，仅当评估显示优于自身时才施加引导。实现上需为每个示教者维护一个评论家并用学习智能体的经验而非示教数据更新，λ≥0控制引导强度、α为熵温度，λ=0时严格退化为SAC；收敛性证明限定于有限表格MDP、有界奖励、γ∈(0,1)、α>0、引导策略具有全支撑且采用无限时域折扣设定，连续控制情形依赖函数逼近与离策略评估，缺乏相应理论保证，且需承担k个额外评论家的计算开销。
