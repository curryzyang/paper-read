# Energy-Constrained 3D UAV Trajectory Optimization over Multi-Access Channels via Penalty Barrier Hybrid Action Deep RL

- 区域：精读区
- 排名：10
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Gülfem Akpınar, Elif Tuğçe Ceran, Melda Yuksel
- 机构：Middle East Technical University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25228v1) · [PDF](https://arxiv.org/pdf/2612.25228v1)

## TLDR
The paper proposes PBHPO, a penalty barrier-based hybrid-action deep reinforcement learning framework with k-means sensor grouping, to optimize an energy-constrained UAV’s 3D trajectory over multi-access channels for minimizing age of information in timely IoT data collection.

## Abstract
This paper aims to optimize the trajectory of a UAV for timely data collection from sensor groups randomly scattered across a designated area. The UAV collects data from each sensor group over a multiple access channel (MAC). It starts from and returns to the data center, navigating in three-dimensional (3D) space. The goal is to minimize the age of information (AoI) while accounting for the UAV's energy consumption. To achieve this, the UAV interacts with its environment to efficiently prioritize sensor groups, selecting the optimal sequence of visits and its subsequent locations. The problem is formulated as a constrained Markov decision process (CMDP) that incorporates states, hybrid actions (both discrete and continuous), transition probabilities, and rewards reflecting both utility and energy costs. Given the complexity of the problem and the uncertainty in transition probabilities, the framework employs a deep reinforcement learning (DRL) approach utilizing a penalty-based policy gradient optimization. Specifically, we propose a novel penalty barrier-based hybrid action policy optimization (PBHPO) policy with hybrid action spaces and a penalty-based optimization strategy. This scheme is also enhanced by $k$-means sensor grouping. This work significantly improves the efficiency of UAV-assisted data collection systems by integrating multi-access communication techniques with cutting-edge DRL algorithms, ensuring timely delivery of critical information in IoT applications.


## 精读解读（中文）
### 一、研究动机
物联网数据采集需要及时且新鲜的信息，但现有UAV辅助AoI优化研究多局限于二维轨迹、点对点通信、简化能耗模型或预设传感器分组，难以刻画三维机动、多接入信道与真实推进能耗之间的耦合。为此，论文研究能量约束下UAV从数据中心出发并返回、在三维空间访问随机分布传感器组的多接入数据采集问题，目标是在满足能量约束的同时最小化AoI。

### 二、技术方案（Method）
论文将问题建模为约束马尔可夫决策过程，状态包含UAV位置、传感器组AoI与剩余能量等信息，动作采用离散选组/访问顺序与连续三维悬停位置组成的混合动作空间，奖励综合AoI效用与能量成本；每组两传感器通过多接入信道同时上传，速率需满足单用户容量和两用户和容量约束，并采用包含重量、速度、空气密度和垂直机动的三维推进能耗模型。求解上先以k-means对传感器聚类形成分组，再提出PBHPO算法，将混合近端策略优化与惩罚屏障策略优化结合，利用双critic进行约束评估和策略梯度更新，使UAV在未知传感器位置的交互环境中学习访问序列与三维轨迹。

### 三、结果（Result）
论文报告的核心发现是：与顺序接入相比，基于多接入信道的UAV-传感器通信可显著降低AoI；在三维推进能耗约束下，联合优化访问顺序与三维位置能够实现AoI与能耗之间的实际权衡；PBHPO在无传感器位置先验条件下可稳定学习并满足能量约束，且k-means分组有助于形成高效传感器组。对比表强调PBHPO同时具备三维轨迹、混合动作、多接入信道、双critic、惩罚屏障能量处理与聚类等特性。

### 四、结论（Conclusion）
该工作表明，将三维UAV轨迹优化、多接入通信、真实推进能耗约束和惩罚屏障混合动作深度强化学习结合，可为能量受限的UAV辅助物联网数据采集提供可行的AoI优化框架。PBHPO在混合离散-连续决策和约束满足方面具有优势，所提方法可扩展到其他动态、受约束的轨迹与资源分配问题。

### 五、方法论与关键技术细节
关键实现细节包括：每组固定为两个传感器并使用多接入容量约束，传感器均匀分布且UAV从数据中心起飞并返回；能耗模型覆盖三维飞行推进能耗，约束通过惩罚屏障机制而非简单加权处理，并由双critic支持约束学习；k-means用于初始化分组，PBHPO融合hybrid proximal与penalty barrier策略优化。局限在于论文预览未给出具体训练超参数、网络结构、计算复杂度和完整统计对比，复现时需补充这些实现信息，且结果依赖所设信道与能耗模型假设。
