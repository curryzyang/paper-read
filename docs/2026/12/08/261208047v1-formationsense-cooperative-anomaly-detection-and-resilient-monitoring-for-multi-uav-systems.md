# FormationSense: Cooperative Anomaly Detection and Resilient Monitoring for Multi-UAV Systems

- 区域：精读区
- 排名：4
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Pengyu Wang, Zhaohua Yang, Max Q. -H. Meng, Ling Shi
- 机构：Southern University of Science and Technology, Hong Kong University of Science and Technology, The Chinese University of Hong Kong
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08047v1) · [PDF](https://arxiv.org/pdf/2612.08047v1)

## TLDR
FormationSense is a lightweight formation-aware learning framework that fuses local GPS estimation residuals with inter-UAV formation consistency to detect GPS attacks, identify affected UAVs, and monitor formation integrity in real time for resilient multi-UAV operations.

## Abstract
Unmanned aerial vehicles (UAVs) are safety-critical robotic systems increasingly used in field missions due to their advantages in distributed sensing, cooperative operation, and formation-based task execution. However, outdoor UAVs rely heavily on GPS signals and wireless communication channels, which are vulnerable to disturbances and malicious attacks. Anomalies on a single UAV may corrupt its own state estimation and further compromise the integrity of the entire formation. In this paper, we propose a lightweight formation-aware learning framework for GPS attack detection, affected-UAV identification, and formation integrity monitoring. The framework extracts local GPS estimation residuals and inter-UAV formation consistency features, then fuses their temporal and spatial information through a lightweight detector for real-time anomaly identification. A single-UAV detector can identify inconsistencies in its own GPS measurements but cannot directly assess how a suspected localization error relates to the formation. When relative measurements are reliable, formation consistency provides complementary spatial context for identifying the affected UAV and monitoring the formation as a whole. Extensive simulations and real-world three-UAV experiments demonstrate improved detection accuracy, reduced detection delay, accurate affected-UAV identification, and effective formation integrity monitoring.


## 精读解读（中文）
### 一、研究动机
户外多无人机系统高度依赖GPS与无线通信，这些信号易受环境干扰、欺骗和虚假数据注入影响；单机异常会污染自身状态估计并通过协同交互传播，进而破坏整个编队的完整性，因此需要一种能同时利用局部残差与编队几何一致性、实时检测异常并识别受影响无人机的轻量方法。

### 二、技术方案（Method）
输入为各无人机的GPS、VIO和UWB测距信息，先用协同扩展卡尔曼滤波对堆叠状态进行预测与更新，并生成GPS新息残差；残差经新息协方差加正则项归一化后，拼接方向、幅值和时间差分形成局部特征。编队层基于固定连通无向图和期望相对位置定义一致性误差，通过关联矩阵堆叠各边误差，再计算带权边不一致度、邻居均值、最大值及其时间差分，并将邻居特征按无人机编号堆叠、零填充和二值mask编码。轻量时序检测器融合上述局部与空间特征，输出异常检测和受影响无人机识别结果；确认异常后选择性剔除该机GPS测量，保留VIO、UWB和健康GPS继续协同状态估计，并支撑原有编队控制器。整体流程面向在线实时监测，训练与推理的具体网络细节以正文实现为准。

### 三、结果（Result）
论文报告在大量仿真和真实三机实验中，所提方法取得更高的检测准确率、更短的检测延迟、准确的受影响无人机识别以及有效的编队完整性监测；这些结论覆盖GPS攻击检测、异常源定位和编队级监测三类任务，并与仅依赖单机残差或统计阈值的方案形成对比。

### 四、结论（Conclusion）
所提框架通过融合局部GPS残差与编队几何一致性，实现多无人机系统中的实时GPS攻击检测、受影响无人机识别和编队完整性监测，并通过选择性隔离不可信GPS提升系统韧性；其部署依赖测量同步、坐标框架对齐和可靠的VIO/UWB辅助传感器，未来需进一步处理编队变化与传感器恢复问题。

### 五、方法论与关键技术细节
关键实现包括以协同EKF新息协方差加正则项归一化GPS残差，构造含幅值和时间差分的局部特征，并以边权alpha、邻居均值/最大值/时间差分、最大邻居数dmax、零填充和二值mask编码编队特征；确认异常后剔除受影响GPS但仍保留其数值用于残差监测。方法假设固定连通编队图、同步测量、公共坐标框架以及足够可靠的VIO/UWB，且不覆盖VIO、UWB或通信攻击；编队一致性指标由估计位置计算而非直接物理误差，相对几何因关联矩阵零空间无法检测整个编队的共同平移。预览未给出具体网络层数、损失函数与超参数，复现时需以正文实验设置为准。
