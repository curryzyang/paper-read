# Learning Virtual Passive Dynamic Walking Using the Kneed Walker Model for Guiding Policies

- 区域：精读区
- 排名：5
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Cong-Thanh Vu, Chi-Cheng Lai, Yen-Chen Liu
- 机构：National Cheng Kung University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08048v1) · [PDF](https://arxiv.org/pdf/2612.08048v1)

## TLDR
The paper proposes a hierarchical reinforcement learning framework that uses a kneed passive dynamic walker model to guide humanoid robot policies, achieving more natural, stable, and energy-efficient walking with approximately 16–31% lower cost of transport in Sim2Sim validation.

## Abstract
Bipedal walking is a fundamental mode of locomotion in nature and has long inspired the development of humanoid robots. Passive dynamic walking stands out among bipedal locomotion strategies for its energy efficiency and human-like gait, but suffers from low stability and sensitivity to terrain. In this paper, we propose a novel method for realizing passive walking on a physical robot by combining a kneed walker model, a variant of passive dynamic walking, with reinforcement learning. Specifically, we develop a hierarchical control framework in which high-level behaviors are planned using a simplified passive walking model, while low-level control is handled by a reinforcement learning policy trained to bridge the gap between the idealized model and real-world dynamics. The method is validated in a Sim2Sim setup using two different robot platforms in the MuJoCo simulation environment. The proposed approach is compared to baseline methods, demonstrating that it significantly reduces energy consumption - by approximately 16% and 31% in cost of transport (CoT) for the two types of robots. Additionally, it generates more natural and stable motions, as shown by lower ground reaction forces.


## 精读解读（中文）
### 一、研究动机
被动动态行走具有高能效和类人步态，但稳定性差、对地形敏感，且简化模型常忽略膝关节动力学；仅靠奖励函数训练强化学习策略又容易产生不自然运动。本文希望利用含膝关节的Kneed Walker被动模型为强化学习策略提供参考，从而在保持被动行走能效优势的同时提升稳定性和适应性。

### 二、技术方案（Method）
首先基于Kneed Walker构建两阶段被动行走模型，并按Unitree G1和H1的物理参数生成无驱动下坡行走的参考轨迹，包括质心、足端位置以及髋/膝关节角和角速度。随后采用分层控制：高层将机器人状态与被动参考轨迹共同作为观测，并通过被动跟踪奖励和速度跟踪任务奖励引导策略；低层由PPO训练的actor-critic全连接网络输出目标关节位置，策略频率50 Hz，PD控制器频率1 kHz。训练在MuJoCo中进行，并使用域随机化，最终以两个机器人平台开展Sim2Sim验证。

### 三、结果（Result）
与基线方法相比，所提方法在两类机器人上显著降低能耗，运输代价CoT分别约降低16%和31%；同时产生更自然、更稳定的运动，表现为更低的地面反作用力。Sim2Sim结果表明策略未明显过拟合，生成运动与被动参考轨迹较为接近，说明策略有效捕获了被动行走特征。

### 四、结论（Conclusion）
研究表明，将Kneed Walker被动模型作为参考和奖励引导，可让强化学习策略学习到兼具能效、自然性和稳定性的双足行走控制，并在不同机器人平台上泛化。当前结论主要基于MuJoCo中的Sim2Sim验证，尚需真实机器人实验进一步确认现实部署效果。

### 五、方法论与关键技术细节
被动模型采用无锁膝三自由度与锁膝两自由度两阶段动力学，并用角动量守恒处理knee-strike和heel-strike离散碰撞；腿段按髋、大腿、小腿点质量及杆长参数简化。奖励权重为CoM 0.5、足端0.5、关节角0.4、关节角速度0.2、速度0.5，网络为三层隐藏层[512,256,128]的ELU全连接actor-critic。关键局限包括仅Sim2Sim验证、点质量建模忽略连杆惯性、依赖简化被动模型与参考轨迹质量，真实世界Sim2Real差距仍未验证。
