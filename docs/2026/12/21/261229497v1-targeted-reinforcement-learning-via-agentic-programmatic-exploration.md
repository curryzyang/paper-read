# Targeted Reinforcement Learning via Agentic Programmatic Exploration

- 区域：精读区
- 排名：2
- 匹配度：4.9/10
- 来源：arxiv
- 作者：Bowen Li, Ziyong Ma, Matteo Merler, Yichao Liang, Yifan Lin, Qianwei Wang, Sebastian Scherer, Ruwan Wickramarachchi, Jonathan Francis, Tom Silver
- 机构：Carnegie Mellon University, University of Cambridge, Fondazione Bruno Kessler, Princeton University, University of Tübingen, University of Toronto, Bosch Center for AI
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29497v1) · [PDF](https://arxiv.org/pdf/2612.29497v1)

## TLDR
EdgeRunner uses programmatic exploration to reveal task structure and target deep reinforcement learning only at unresolved gaps, enabling hybrid skill libraries that match or exceed human-expert performance and transfer from simulation to real long-horizon robot tasks.

## Abstract
Long-horizon robot tasks demand diverse skills. Equipping LLM-based coding agents with deep reinforcement learning (RL) could enable hybrid skill libraries that combine modular programs with end-to-end learned policies. However, we observe that agents can overestimate the effectiveness and necessity of RL, invoking it prematurely for overly difficult or trivial tasks, resulting in prolonged training. We present EdgeRunner, an agentic system that uses programmatic exploration to inform task decomposition and RL allocation. Our key insight is that synthesizing and testing programmatic skills reveals task structure that helps agents revise their initial judgments before committing to RL. EdgeRunner first constructs a graph of candidate sub-MDPs through programmatic exploration. If no complete solution emerges within budget, the agent ranks unresolved gaps and generates RL training environments to learn end-to-end bridge policies. The resulting skills are composed to execute the full task. We evaluate EdgeRunner on two simulated tasks across a tabletop arm and a Unitree G1 humanoid, where it achieves performance comparable to or better than that achieved by a human expert. Our experiments show that programmatic exploration guides agents toward targeted RL subproblems. We further demonstrate sim-to-real transfer of the learned skills in a long-horizon whole-body loco-manipulation task.


## 精读解读（中文）
### 一、研究动机
长时程机器人任务需要多样化技能，将LLM编码智能体与深度强化学习结合可形成模块化程序与端到端策略互补的混合技能库。但作者观察到，编码智能体常高估RL的有效性与必要性，在未测试现有原语能力前就过早把过难或过简单的子问题交给RL，导致训练时间显著延长。因此核心研究问题是：如何利用程序化技能开发的执行证据，改进智能体对哪些子任务应分配给深度RL的决策。

### 二、技术方案（Method）
EdgeRunner将任务建模为完全可观测、有限时域、目标导向的MDP，以状态区域为节点、成功技能为有向边构建MDP图，初始仅含初始与目标区域。第一阶段进行双向程序化图探索：受RRT-Connect启发，智能体在初始侧或目标侧提出新区域并选择前沿区域，编写并测试程序化技能以连接源区域与目标区域，成功则加入节点与边，并更新可达的初始侧/目标侧集合，直至找到完整路径或耗尽探索预算。若预算内无完整路径，智能体依据图结构与失败执行历史对未解决的桥接缺口排序，为选中的桥接子MDP生成RL训练环境并调用深度RL求解器训练端到端策略，成功一条桥接边即加入图中并停止。最后重构智能体对混合技能库去冗余、补充失败恢复行为并生成程序化高层规划器，评估时冻结技能且不再调用LLM。

### 三、结果（Result）
在桌面UR机械臂加Robotiq夹爪和Unitree G1人形两个模拟长时程操作任务上，EdgeRunner取得了与人类专家相当或更好的任务表现，并优于直接分配RL的智能体及可与手工定义子MDP的方案相比。实验显示程序化探索能识别可达中间区域，从而把RL聚焦到更窄、更可学的桥接子问题上，提升学习效率与鲁棒性。作者还在Unitree G1的长时程全身移动操作任务中展示了所学混合技能的sim-to-real迁移。

### 四、结论（Conclusion）
程序化探索不仅是获取可执行技能的途径，其失败与成功历史还能作为执行依据，帮助编码智能体在提交RL之前修正初始判断并定向分配RL子问题。这表明基于执行证据的程序化探索是將深度RL principled地整合进智能体机器人技能合成的有效机制，可构建兼具模块化程序与端到端学习策略的混合技能库。

### 五、方法论与关键技术细节
任务定义中初始与目标区域由程序化分类器给出，回合从初始区域均匀采样，首次在H步内到达目标得+1奖励，否则为0；学习受输出token成本与墙钟时间双重预算约束，训练在Isaac Lab、评估在MuJoCo或真机，以检验跨模拟器和真实迁移。图节点为状态区域子集，边记录经测试的技能转移，双向扩展维护初始侧可达集与目标侧可达集；桥接候选排序利用图拓扑和程序化探索的失败证据，RL仅针对选中的桥接子MDP生成训练环境，成功即break以避免无谓训练。局限包括依赖模拟器源码访问与可用程序化工具、任务规模仅为两个模拟任务加一个真机演示，且仿真环境构建（如Real2Sim）被视为互补工作而非本文解决。
