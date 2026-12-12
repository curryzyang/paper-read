# Cable-Constraint Fusion for GNSS-Denied Multi-Vessel Towing: Distributed Load-Pose Estimation and the Price of Staleness

- 区域：精读区
- 排名：7
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Hadi Hajieghrary
- 机构：Georgia Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15504v1) · [PDF](https://arxiv.org/pdf/2612.15504v1)

## TLDR
A distributed filter using taut-cable constraints enables GNSS-denied multi-vessel towing fleets to estimate a shared load’s pose up to a single global \(SE(2)\) gauge correctable by one absolute fix, while delayed neighbor packets incur an unexpected first-order staleness cost that a three-scalar-per-packet correction can substantially reduce.

## Abstract
Autonomous vessels towing a shared load through a confined harbor cannot measure the load pose: quay walls block satellite positioning, and no vessel sees the load. The towing cables supply that measurement: a taut cable turns a vessel's odometry into the load's motion through a locally computable map, and a distributed filter fuses $τ$-stale packets from neighbors into the estimate. Two results follow. The residual ambiguity is exactly one global $SE(2)$ gauge no fusion rule can remove, so one absolute fix at one vessel corrects the whole fleet through packet exchange alone. More surprising: delayed fusion pays a first-order price for staleness, not the smooth, second-order cost expected, set by the transport mismatch the lag commits between reconstructions---steepest at the lags assumed safe. We derive this exactly, prove the first-order expansion under stated conditions, and confirm it event by event on two numerically independent plants. The remedy, three extra scalars per packet, provably halves the leading coefficient under smooth motion and empirically removes $45$--$71\%$ of the excess on the reduced plant, $15$--$27\%$ on the multibody plant. The coefficients are architecture-specific and simulation-only; the estimator assumes co-located attachments while the multibody plant retains $3.24$--$\SI{4.00}{\meter}$ offsets.


## 精读解读（中文）
### 一、研究动机
在受限港口中，多艘自主船共同拖曳同一重载时，岸壁遮挡卫星定位且没有船只能直接看到负载，因此负载位姿不可测；论文旨在利用拖缆约束和船间延迟数据包，在GNSS拒止下实现分布式负载位姿估计，并量化通信延迟（陈旧性）的代价。

### 二、技术方案（Method）
方法将张紧拖缆视为约束：由单船自身里程计与可观测的缆向通过局部可计算映射把船体运动转换为负载运动，再用分布式滤波器融合邻居发来的τ步陈旧数据包，形成DIEKF-Σ估计；分析上把残余不确定性刻画为一个全局SE(2)规范自由度，并推导延迟融合的陈旧性代价及其一阶展开。并提出每包仅增加三个标量的补偿方案，用于降低陈旧性主导误差。

### 三、结果（Result）
残余模糊性恰为一个全局SE(2)规范，任何融合规则都不能消除，因此一艘船获得一次绝对定位（位置与航向同时）即可通过数据包交换校正整个船队；延迟融合的陈旧性代价是一阶而非预期的二阶平滑代价，且在被视为安全的滞后附近最陡。三标量补偿在平滑运动下可证明将主导系数减半，在缩减平台上实证去除45%–71%的超额误差，在多体平台上去除15%–27%，并在两个数值独立平台上逐事件验证。

### 四、结论（Conclusion）
拖缆本身可以提供负载位姿信息，船间仅交换普通延迟数据包即可维持相互一致的估计；通信延迟存在可量化的一阶代价，可通过每包三个额外标量显著缓解，但系数依赖架构且仅来自仿真。方法未闭环控制，假设缆绳保持张紧、评估配置中连接点共位，多体平台仍有3.24–4.00 m偏移，需在实际集成前补充作业精度要求与验证。

### 五、方法论与关键技术细节
关键实现细节包括：输入为各船里程计、缆向观测和带时间戳的邻居数据包，需把时间戳对齐到共享时基（容差见附录配置）；无需船间测距；绝对修正必须同时提供位置和航向，仅有位置不能消除航向规范分量。分析给出陈旧性代价的精确表达式和一阶展开条件，并用两个数值独立平台逐事件复核；补偿仅需每包三个标量。局限为系数架构特定、仅仿真、假设拖缆张紧与共位连接，多体平台连接偏移3.24–4.00 m，且估计未接入控制器。
