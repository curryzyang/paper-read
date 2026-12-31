# Pain as a Common Interface Between Failure Models and Robot Policies

- 区域：精读区
- 排名：6
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Andrey Morozov
- 机构：University of Stuttgart
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47391v1) · [PDF](https://arxiv.org/pdf/2612.47391v1)

## TLDR
The paper proposes representing diverse robot joint failures as a common two-signal “pain” interface—dull pain for weakness and sharp pain for harmful load—enabling one pain-aware policy per robot to protect joints and travel 4–6× farther than a normal policy before failure.

## Abstract
The joints of robots fail in many ways: motors overheat, gears wear, cracks grow. Today a robot is prepared for each of these failures separately. For example, a thermal model predicts how hot a motor gets, and a walking controller is trained to keep this motor cool. The same controller cannot help when a gear is worn. Nature has one signal for all such problems. Pain tells a human or an animal that a part of the body is in trouble, and helps to protect this part. Inspired by this, we propose pain as a common interface between failure models and robot policies. Every failure model is translated into the same two signals for each joint: (i) dull pain says that the joint is weak and has to be protected, and (ii) sharp pain says that the present movement harms the joint and has to be stopped. In this paper we use the concept of a pain policy: any controller that gets these two signals and changes how it moves to protect the joint that hurts, while it goes on with its task. How much pain the robot accepts is a parameter, the pain tolerance. A high-level controller can change it during the mission, for example raise it in an emergency. We build pain policies for two humanoids, two four-legged robots and two arms, with reinforcement learning, imitation learning and optimization-based control. We test them in simulation with eight failure models, four of which were never part of the training. We measure how far a robot gets before its first joint fails. With a pain policy it gets 4 to 6 times as far as with a normal policy, which does not care about its joints. It also gets 1.3 to 2.5 times as far as with a careful policy, which always keeps the load on all joints low but does not know which joint is weak. Code, policies and all runs are public.


## 精读解读（中文）
### 一、研究动机
机器人关节会以过热、磨损、裂纹扩展等多种方式失效，现有方法通常针对每种失效单独设计控制器，导致热模型对应的行走策略无法处理齿轮磨损，多故障并发时还需新控制器。作者受生物痛觉启发，提出将“疼痛”作为故障模型与机器人策略之间的通用接口：每个故障模型只需回答各关节“有多痛”，策略则只需学习“关节疼痛时如何改动作”，从而把不同故障统一到同一感知-控制通道。

### 二、技术方案（Method）
论文为每个关节定义两种疼痛信号：钝痛d_j表示关节储备已损失的比例，持续反映关节变弱并需要保护；锐痛s_j由约0.5秒平均负载ℓ_j与剩余承载能力1-d_j计算，s_j=x_j^3/(1+x_j^3)且x_j=ℓ_j/(1-d_j)，用于停止当前有害动作。多个故障对同一关节的钝痛按d_j=1-∏(1-d_j^(i))组合，再由组合后的d_j计算锐痛。策略输入为任务信息、各关节钝痛与锐痛及疼痛容忍κ，输出控制动作；κ由高层在任务中调整，信号按(1-0.9κ)缩放。作者用强化学习、模仿学习和基于优化的控制分别为两个双足、两个四足和两个机械臂构建疼痛策略，训练时仅接触固定损伤、临时疲劳、损伤加疲劳和突然失力四类故障，测试时加入过热、磨损、增长损伤和冲击载荷四类未见故障。

### 三、结果（Result）
以首次关节失效前行进距离衡量，疼痛策略在八个故障模型平均下显著优于基线：六种机器人上约为普通策略的4至6倍，约为始终低负载“谨慎策略”的1.3至2.5倍。具体均值显示，Unitree G1由普通策略16 m、谨慎策略57 m提升到疼痛策略98 m，ANYmal C由28 m、93 m提升到131 m，Franka Panda由3.4 m、4.8 m提升到12.1 m，KUKA iiwa 14由3.5 m、10.8 m提升到16.1 m；关闭疼痛信号时性能明显回落，说明增益主要来自疼痛接口而非策略本身。

### 四、结论（Conclusion）
疼痛可作为跨故障模型、跨机器人形态和跨控制方法的统一中间表示，使同一策略在不重新训练的情况下对训练中未见的故障类型作出保护性反应。疼痛容忍参数把“保护关节”与“完成任务”的权衡交给高层控制器，并可在任务中动态调整；该接口不替代具体故障模型，而是把温度、磨损、剩余寿命等不同物理量统一翻译为每关节的钝痛与锐痛。当前验证仍限于仿真，作者已公开代码、策略与运行结果，为后续真机验证和更多故障模型接入提供基础。

### 五、方法论与关键技术细节
关键实现约定是策略永不直接观察故障方程，只接收每关节归一化疼痛信号及任务和κ；κ=0时使用完整疼痛，κ=1时仍保留10%信号以避免完全麻木。锐痛基于约0.5秒负载平均，故障组合采用剩余储备乘积形式，保证任意数量故障仍压缩为每关节两个数。八类故障模型的状态和钝痛映射分别覆盖损伤累积、疲劳恢复、突然失力、电机热平衡、磨损累积、裂纹增长和冲击载荷，其中过热、磨损、增长损伤和冲击载荷从未参与训练；所有故障在仿真中加速3至30倍以便在分钟级实验中观察失效。局限性包括仅做仿真验证、疼痛信号与故障模型参数依赖人工设计、负载和疼痛映射需要按机器人标定，且高层如何最优设定κ尚未展开。
