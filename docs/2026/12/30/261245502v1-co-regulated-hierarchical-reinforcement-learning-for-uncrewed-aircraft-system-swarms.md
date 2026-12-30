# Co-Regulated Hierarchical Reinforcement Learning for Uncrewed Aircraft System Swarms

- 区域：精读区
- 排名：1
- 匹配度：5.9/10
- 来源：arxiv
- 作者：Grant Phillips, Jemin George, Justin Bradley
- 机构：University of Nebraska-Lincoln, North Carolina State University, National Science Foundation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45502v1) · [PDF](https://arxiv.org/pdf/2612.45502v1)

## TLDR
This paper presents a co-regulated hierarchical reinforcement learning swarm control strategy that dynamically adapts control and communication periodicity to onboard resource limitations, enabling effective decentralized multi-target UAS swarm control with fewer resources while improving anytime collision avoidance quality of service.

## Abstract
Deploying decentralized control strategies for outdoor multi-agent Uncrewed Aircraft Systems (UASs) is challenging due to timing variations, packet loss, and computing resource limitations. In this work we address robustness to these conditions through a novel co-regulated control strategy that varies the periodicity of control inputs and communication with other agents. Co-regulation is applied to a decentralized hierarchical controller consisting of a global component governing inter-group coordination to multiple targets while a local component governs intra-group coordination of the agents as they progress to the target of interest. The control gains are "gain scheduled" according to current conditions while a cyber controller schedules the control and communication tasks for execution based on swarm performance. The control gains are found via reinforcement learning and the entire algorithm is deployed on a swarm consisting of 7 custom agents. Our results show the impact of rethinking swarming algorithms with computation and communication resource limitations in mind and indicate we can provide exceptional swarm control utilizing fewer resources while also improving the quality of service for an onboard, anytime collision avoidance algorithm.


## 精读解读（中文）
### 一、研究动机
户外多无人机集群部署面临通信时序变化、丢包和机载计算资源受限等问题，而传统控制栈多按固定周期执行所有感知、控制与通信任务，难以按任务需求动态分配资源。论文旨在将物理控制与计算/通信资源管理耦合起来，在保障集群编队、目标跟踪和碰撞规避服务质量的同时降低计算与通信开销。

### 二、技术方案（Method）
论文提出一种协同调节的 decentralized hierarchical RL 集群控制栈：全局层负责多个目标间的群间协调，局部层负责群内编队与目标跟踪。方法将每个无人机建模为未知质量与阻尼的二维动力学系统，对群内状态做坐标变换并引入误差动态和积分控制，构造线性二次型最优控制问题，以强化学习求取稳定控制增益，再按当前条件进行增益调度。机载 cyber controller 根据集群性能动态改变控制输入和群间通信的周期，并按需调度计算任务；估计器用轨迹规划补偿丢包导致的状态缺失，碰撞检测采用 reachability-based anytime 算法，运行时间越长验证越精确。整个算法在7架定制四旋翼、跟踪两个地面目标的集群上部署，控制栈不依赖动作捕捉或 WiFi。

### 三、结果（Result）
仿真与代表性户外场景中的7机集群实验表明，该控制栈能够在减少控制与通信资源占用的同时完成多目标跟踪和群内编队，并改善机载 anytime 碰撞规避算法的服务质量。论文还指出原始 HRL 公式依赖积分控制进行非零设定点跟踪时，会导致明显的直线轨迹偏离，部分智能体偏差可达约100 m；引入坐标变换和误差动态后，集群目标跟踪性能得到改善。实验验证了将计算与通信周期性作为可调控制变量后，系统对时序变化、丢包和计算约束具有更好的适应性。

### 四、结论（Conclusion）
协同调节的分层强化学习集群控制能够把无人机集群的计算、通信调度与物理任务需求联合考虑，在不依赖专用传感载荷、动作捕捉或 WiFi 的条件下实现可部署的多目标集群控制。该工作说明面向资源受限 UAS 集群设计控制栈时，应把计算与通信周期性纳入控制设计，从而在降低资源消耗的同时维持甚至提升关键机载服务的质量。

### 五、方法论与关键技术细节
关键实现包括：群内以参考智能体定义相对位置/速度误差，群质心跟踪目标；积分状态与LQR代价共同构成RL优化目标，奖励/代价中的 Qbar 通过平衡瞬态性能与直线轨迹偏差进行整定。由于真实质量与阻尼未知，RL扰动过程中取 m_i=1 kg、c_i=3，并设群半径约3 m以兼顾分离与通信连通性。协同调节由机载 cyber controller 根据集群性能在线改变控制与通信周期，估计器用于补全丢失的群内状态，anytime 碰撞验证器允许用运行时间换取精度。局限性在于实验规模为7架无人机和两个目标，RL增益与调度参数的泛化性、不同天气/通信条件及更大规模集群的可扩展性仍需进一步验证。
