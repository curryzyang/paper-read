# AoII-Based Persistent Monitoring for Unmanned Surface Vehicles in Spatiotemporal Fields

- 区域：精读区
- 排名：8
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Razan Andigani, Yaxuan Li, Ivana Collado-Gonzalez, David Storch, Brendan Englot
- 机构：Stevens Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08053v1) · [PDF](https://arxiv.org/pdf/2612.08053v1)

## TLDR
This paper presents an Age of Incorrect Information–driven persistent monitoring framework for unmanned surface vehicles that integrates online per-target change-rate learning, spatial belief propagation, and weather-aware perception to select observation targets, and shows in VRX simulations that its advantage over non-adaptive baselines increases with temporal heterogeneity in the monitored spatiotemporal field.

## Abstract
Maritime missions such as port surveillance, environmental monitoring, and search and rescue may require unmanned surface vehicles to continually observe discrete locations of interest that cannot all be observed at once. We formulate this as a persistent monitoring problem, where the objective is to minimize the time during which a vehicle's belief about each location is incorrect, rather than simply minimizing the time since it was last observed. Using the Age of Incorrect Information (AoII) as our planning objective, we develop a framework that combines online per-target change-rate learning, spatial belief propagation over an unknown spatiotemporal field, and weather-aware perception to account for reduced detection reliability under degraded visibility. At each planning step, the planner selects the next target to observe based on observation urgency, belief uncertainty, perception reliability, and travel cost. We evaluate the framework in the VRX maritime simulator across spatiotemporal fields with different levels of temporal heterogeneity under clear, foggy, and night conditions. Results show that the proposed planner increasingly outperforms non-adaptive baselines as temporal heterogeneity increases, with little or no advantage in nearly homogeneous fields and a clear performance advantage in highly heterogeneous environments.


## 精读解读（中文）
### 一、研究动机
海上港口监视、环境监测与搜救等任务要求无人水面艇持续观测多个无法同时观测的离散目标点。论文将问题建模为持续监测，目标是最小化车辆对每个目标点的信念保持错误的时间，而不仅是上次观测以来的时间；同时需应对目标变化率未知且异质、雾和夜间导致视觉感知可靠性下降、以及目标间存在空间相关性等挑战。

### 二、技术方案（Method）
论文在VRX/Gazebo中让单艘USV监测固定位置浮标，浮标颜色由带空间相关性的时空标量场生成，各区域幅值服从均值回归OU过程并按阈值离散为四种颜色。系统包括感知、信念跟踪、规划和导航：相机与LiDAR检测浮标颜色和位置，维护每个目标的颜色估计及置信度；规划器以平均AoII为目标，在每步计算效用，融合对数观测紧迫度、信念不确定性、天气感知可靠性和旅行成本，并加入逾期覆盖下限防止饥饿。框架还包含在线逐目标变化率学习以估计重访时间常数、基于平方指数核的GP式空间置信传播，以及用天气因子缩放直接置信度、传播置信度和感知可靠性；选效用最高的目标后由Nav2执行航点。

### 三、结果（Result）
在VRX海事模拟器中，针对不同时间异质性水平的时空场，在晴天、雾天和夜间条件下评估，所提规划器随目标变化率异质性增加而越来越优于非自适应基线。近乎同质环境中优势很小或没有，在高异质环境中表现出明显性能优势，并能在感知退化条件下保持鲁棒性。

### 四、结论（Conclusion）
采用AoII而非AoI作为规划目标，并联合在线变化率学习、空间信念传播和天气感知感知可靠性，可提升异质时空场下USV持续监测的信念正确性。自适应监测的收益取决于环境中目标变化率的差异程度，时间异质性越高，自适应重访决策的价值越明显。

### 五、方法论与关键技术细节
关键实现包括：OU场参数θ=0.01 s^-1、σ=0.07，均匀布局空间尺度35 m、聚簇布局40 m；浮标颜色按场值阈值0.3、0.6、0.9划分；每个浮标有固定随机种子生成的偏移和场实现。规划参数含t0=30 s、B0=5、T_def=1400 s、w0=3、k_min=0.1、v_max=0.85、核尺度80 m或25 m、信任权重w=0.6、航速1.2 m/s、置信衰减率η=ln2/b0；AoII按真实变化率的时间尺度τ_i=1/λ_i归一化，但真实变化率和τ_i仅用于评估，规划器不可见。空间传播只更新置信度而不更新邻居颜色估计，可能提高对陈旧估计的置信度，这是方法约束；实验主要在仿真中完成，并用变化率变异系数CV衡量时间异质性。
