# Reactive Control for Discrete Action Vision-Language Navigation: Bridging CoT-VLN Planners and Safe Execution

- 区域：精读区
- 排名：3
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Lakmina Gamage, Vishwani Geeganage, B. H. Sudantha, Chinthaka Premachandra
- 机构：Shibaura Institute of Technology, University of Moratuwa
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35640v1) · [PDF](https://arxiv.org/pdf/2612.35640v1)

## TLDR
This paper proposes a lightweight PPO-trained reactive low-level controller inserted between a frozen Chain-of-Thought VLM planner and the Habitat simulator to override or hold unsafe discrete commands using depth observations, thereby improving collision-free navigation while preserving planner intent and task completion.

## Abstract
Discrete vision-language navigation systems face a critical planning-execution gap as planners predict action chunks while agents execute commands step-by-step, unable to respond to obstacles appearing during execution. This problem is amplified in modern Chain-of-Thought Vision-Language Navigation (VLN) systems where inference takes several seconds. We address this with a hierarchical architecture that inserts a learned low-level controller between a frozen Vision-Language Model (VLM) planner (FantasyVLN) and the Habitat simulator. The controller operates at every action step, receiving depth observations and VLM commands, deciding whether to execute, override, or hold position. Our compact CNN policy (144K parameters) trains with Proximal Policy Optimisation (PPO) using offline replay that pre-records VLM sequences, eliminating inference overhead for single-GPU training. The reward combines intent-following, intent-miss penalty, collision penalty, and proximity shaping. On Habitat Matterport 3D (HM3D) minival across 100 episodes, our controller achieves 22% collision-free navigation with 99% task completion and 86.6% VLM intent rate, versus 6% collision-free and 100% stop rate for raw VLM execution. Ablation study confirms both collision penalty and proximity shaping reward terms are essential. Removing collision penalty increases collisions 96-fold while removing proximity shaping produces over-conservative behavior refusing 71% of forward commands. Our modular design provides per-step reactive safety for any discrete VLN planner.


## 精读解读（中文）
### 一、研究动机
离散动作视觉语言导航存在规划-执行鸿沟：VLM规划器每隔数秒输出动作块，而智能体逐步执行缓冲命令，无法响应执行期间出现的障碍，规划器视角在块末已过时，易导致碰撞和退化状态恢复失败。Chain-of-Thought VLN推理耗时数秒会放大该问题，因此需要在不修改冻结规划器的前提下引入每步反应式安全控制。

### 二、技术方案（Method）
在冻结的FantasyVLN规划器与Habitat仿真器之间插入一个学习型低层控制器。控制器每步接收64×64前向深度图、4维VLM命令one-hot和3维本体状态，经3层GroupNorm卷积编码器与融合MLP的actor-critic网络输出forward、left、right、stop、noop五类动作，决定执行、覆盖或保持位置。训练采用PPO加离线回放：先录制200条VLM命令序列，再回放深度与命令训练控制器，避免训练时调用VLM；奖励由意图跟随、意图偏离惩罚、碰撞惩罚和近距离塑形组成。

### 三、结果（Result）
在HM3D minival的100个episode上，学习型控制器达到22%无碰撞导航、99%任务完成率和86.6%的VLM意图一致率，而原始VLM直接执行仅6%无碰撞；脚本式基线无碰撞率更高但以覆盖72.5%命令为代价。消融显示移除碰撞惩罚使碰撞增加96倍，移除近距离塑形则导致过度保守并拒绝71%的前进命令。

### 四、结论（Conclusion）
该模块化分层设计为任意离散VLN规划器提供每步反应式安全执行，在不改动冻结VLM规划器的同时保留其高层推理能力，并通过离线回放使单GPU训练可行。结果说明碰撞惩罚与近距离塑形缺一不可，但22%的无碰撞率仍表明安全性与意图跟随之间需要进一步权衡。

### 五、方法论与关键技术细节
控制器约144K参数，深度按10米截断归一化到[0,1]，命令为4维one-hot，本体状态含前进速度、预留角速度位和归一化livelock计数；动作原语为前进0.25米、左右转30度、停止和noop。奖励权重为意图跟随+2.5、意图偏离-0.5、碰撞-10.0、近距离塑形-0.1×(1-dmin/1m)，其中dmin取图像中央15%前向锥的最小深度。PPO超参为rollout 2048、2 epochs、minibatch 256、学习率5e-5、熵系数0.05、价值系数0.25、GAE λ=0.95、γ=0.99、clip 0.2，训练1400次更新约290万步，使用单张RTX 3090 Ti，评估使用L40。局限包括仅用前向深度、角速度位暂未使用、离线命令序列固定、未与规划器联合适应，且无碰撞率仍有限。
