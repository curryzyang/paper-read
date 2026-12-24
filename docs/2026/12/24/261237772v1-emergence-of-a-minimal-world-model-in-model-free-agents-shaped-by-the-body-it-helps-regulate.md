# Emergence of a minimal world model in model-free agents -- shaped by the body it helps regulate

- 区域：精读区
- 排名：10
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Mathis Immertreu, Achim Schilling, Thomas Kinfe, Patrick Krauss
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37772v1) · [PDF](https://arxiv.org/pdf/2612.37772v1)

## TLDR
Model-free reinforcement-learning agents trained to survive spontaneously develop a minimal, causally active world model encoding bodily state, position, path, and out-of-view resources, which supports homeostatic regulation and is itself shaped by the agent’s needs.

## Abstract
Animals remember where they found water and return when thirsty. Such behaviour requires integrating information about the external world and the body's internal state. Whether model-free reinforcement learning agents spontaneously develop such interacting representations remains largely unexplored. We probed and edited the recurrent state of agents trained to survive in a partially observable multi-agent environment under a homeostatic reward. The state encoded the agent's bodily condition, position, recent path and out-of-view resources. Removing the encoded path disrupted forward movement, while rotating it redirected movement. Weakening the representation of a familiar water source reduced the likelihood of drinking there next. Conversely, perceived thirst accelerated returns to remembered water, and perceived need increased the persistence of spatial memories even under identical external observations. Model-free reinforcement learning can thus give rise to a minimal world model that supports bodily regulation and is itself shaped by the needs it helps satisfy.


## 精读解读（中文）
### 一、研究动机
动物能记住水源位置并在口渴时返回，这要求对外部世界与身体内态进行整合；但无模型强化学习智能体是否自发形成这种交互式表征仍不清楚，且已有关于位置编码、地图形成与规划的证据来自彼此独立的研究，缺乏对同一小型循环智能体的因果性检验及身体需求如何调节该模型的探讨。

### 二、技术方案（Method）
在部分可观测的多智能体生存环境 Neural MMO 中，用 PPO 训练64单元LSTM智能体，输入为3×3邻域观测与自身健康、食物、水状态，奖励为健康变化，并用滑动记忆跨步传递；随后对循环状态做线性探针解码，目标包括智能体位置、距出生点的位移、8至32步前的位移以及视野外的主水源与最近食物位置，基线为当前观测（或近k步观测）加跨记录打乱的状态配对，指标为基线误差中被真实状态消除的比例（增益），并设每步重置状态的同网络无记忆对照；进而在行为过程中对状态记忆施加移除、旋转与位移编辑（与同样大小但对读出不可见的盲写对照），同时人为改变智能体感知到的水或食物水平，测量对行进方向、返回喝水概率、记忆保持与存活的影响；对四种地图类型（结构化/非结构化 × 64/45资源格）各分析5个独立训练智能体，训练2000次更新，并在三类地图上从第25次更新起追踪训练动态。

### 三、结果（Result）
循环状态编码了身体条件、位置、最近路径与视野外资源，且超出当前观测所能提供的信息：无记忆对照的增益接近零（0.00–0.13），证明增益来自记忆而非从输入即时计算；记忆是有界的，出生位移增益从年龄8时的0.56–0.60降至年龄64时的0.02–0.21，而主水源与最近食物的增益在年龄16至256间稳定于0.22–0.35，8步前路径偏移在下落后长期维持并高于对照；因果编辑显示移除编码路径会破坏前进，旋转该路径使后续8步行进方向随之转动约相同角度，弱化熟悉水源的偏移表征会降低随后在该处饮水的概率；感知口渴可加速返回记忆中的水源，感知口渴与饥饿均提高空间记忆的保持力（即使外部观测完全相同）；路径编码在100–300次更新内达峰后持久性下降24–68%，结构化地图上这一下降与智能体定居于规律返水routine相伴，而非结构化地图上不会出现，有记忆的智能体比无记忆对照更常且更直接地返回主水源并存活更久。

### 四、结论（Conclusion）
无模型强化学习能够自发生成一个最小世界模型：它有时间上有界的记忆、超出当前观测的内容、用于控制行为并被智能体的身体需求所调节，同时其内容随训练与环境（地图结构、网络宽度）而改变；这些结果支持身体内稳态信号参与自我模型并产生跨行为域协同影响的观点。

### 五、方法论与关键技术细节
关键实现包括：64单元LSTM与PPO、Neural MMO的3×3局部观测加健康/食物/水内态、以健康变化为奖励；线性探针在留出地图上评估并用状态跨记录打乱的基线扣除，得到可解释的“增益”指标；记忆对照为每步重置状态的同一网络；编辑实验保持16步并与未编辑状态副本对比，包含等大小盲写对照以排除扰动本身的影响；需求条件按水与食物水平划为thirsty/hungry/sated分组；四类地图（structured/unstructured 64与45）各5个种子以均值±标准差报告；局限性在于世界模型是隐式且有界的、并非显式规划的动力学模型，表征随训练与环境漂移，结论基于特定生存环境与网络规模，且行为效应为群体统计而非单次轨迹的决定性证据。
