# Causally aware reinforcement learning agents for autonomous cyber defence

- 区域：精读区
- 排名：6
- 匹配度：4.9/10
- 来源：arxiv
- 作者：Tom Purves, Konstantinos G. Kyriakopoulos, Siân Jenkins, Iain Phillips, Tim Dudman
- 机构：Riskaware Ltd., Loughborough University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04458v1) · [PDF](https://arxiv.org/pdf/2612.04458v1)

## TLDR
The paper proposes causally aware reinforcement learning agents that integrate a causal reward model with PPO for autonomous cyber defence, and shows they outperform causally blind model-free and neural-network model-based benchmarks in YAWNING-TITAN scenarios, improving defensive win rates and reducing isolation of high-value nodes.

## Abstract
Artificial Intelligence (AI) is seen as a disruptive solution to the ever increasing security threats on network infrastructures. To automate the process of defending networked environments from such threats, approaches such as Reinforcement Learning (RL) have been used to train agents in cyber adversarial games. One primary challenge is how contextual information could be integrated into RL models to create agents which adapt their behaviour to adversarial posture. Two desirable characteristics identified for such models are that they should be interpretable and causal. To address this challenge, we propose an approach through the integration of a causal rewards model with a modified Proximal Policy Optimisation (PPO) agent in Meta's MBRL-Lib framework. Our RL agents are trained and evaluated against a range of cyber-relevant scenarios in the Dstl YAWNING-TITAN (YT) environment. We have constructed and experimented with two types of reward functions to facilitate the agent's learning process. Evaluation metrics include, among others, games won by the defence agent (blue wins), episode length, healthy nodes and isolated nodes. Results show that, over all scenarios, our causally aware agent achieves better performance than causally-blind state-of-the-art benchmarks in these scenarios for the above evaluation metrics. In particular, with our proposed High Value Target (HVT) rewards function, which aims not to disrupt HVT nodes, the number of isolated nodes is improved by 17% and 18% against the model-free and Neural Network (NN) model-based agents across all scenarios. More importantly, the overall performance improvement for the blue wins metric exceeded that of model-free and NN model-based agents by 40% and 17%, respectively, across all scenarios.


## 精读解读（中文）
### 一、研究动机
面向网络基础设施的自主防御需要能根据攻击者态势自适应调整行为的强化学习智能体，但现有方法难以把上下文信息有效融入RL模型。作者指出理想模型应具备可解释性和因果性，而传统MDP的马尔可夫假设与黑箱神经网络奖励模型难以刻画网络安全中的真实因果动态。因此，论文旨在利用领域知识构建因果奖励模型，引导防御智能体在状态与动作空间中更优地学习。

### 二、技术方案（Method）
论文提出将因果奖励模型与Meta MBRL-Lib中修改后的PPO智能体结合，形成因果感知的模型型PPO防御智能体。其核心是用专家知识构建结构因果模型/因果图，刻画隔离、重连、节点健康、关键资产等网络安全变量之间的因果关系，并据此计算奖励，替代神经网络奖励模型。实验在Dstl YAWNING-TITAN仿真环境中训练和评估，覆盖低/高技能攻击者以及小型/中型网络等场景，并设计标准奖励与高价值目标HVT奖励两种函数；对比对象为无模型PPO和神经网络模型型PPO等因果盲基准。

### 三、结果（Result）
在所有测试场景中，因果感知智能体在蓝方胜率、回合长度、健康节点和隔离节点等指标上总体优于因果盲的先进基准。采用提出的HVT奖励函数时，隔离节点数量相对无模型智能体和神经网络模型型智能体分别改善17%和18%；更关键的是，蓝方胜率指标的整体提升幅度相对上述两类基准分别超过40%和17%。这些结果表明，引入因果奖励结构能显著改善防御策略，并减少对关键节点的破坏性隔离。

### 四、结论（Conclusion）
论文证明，将专家因果知识嵌入RL奖励建模，可在自主网络防御中同时提升策略性能和可解释性，并优于无模型及神经网络模型型基线。HVT奖励进一步表明，鼓励智能体避免破坏关键节点可改善网络整体健康状态。该因果感知框架虽在PPO上演示，但原则上可推广到其他RL算法，为可解释、因果一致的自主 cyber defence 提供了可行路径。

### 五、方法论与关键技术细节
方法关键在于用专家先验因果DAG/SCM定义奖励函数，而不是让神经网络黑箱拟合奖励；训练环境为遵循Gymnasium API的YAWNING-TITAN，任务被建模为有限时域MDP，评估覆盖不同攻击者技能与网络规模，并使用胜率、回合长度、健康/隔离节点、奖励保真度及训练/熵损失等多指标。实现上比较标准奖励与HVT奖励，强调对关键资产隔离/恢复的成本约束；局限性包括依赖因果图与无未观测混杂等假设、主要在仿真环境中验证，且摘要与预览未给出完整超参数和计算复杂度细节。
