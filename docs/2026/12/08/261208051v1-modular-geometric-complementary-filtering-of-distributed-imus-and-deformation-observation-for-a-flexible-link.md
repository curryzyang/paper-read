# Modular Geometric Complementary Filtering of Distributed IMUs and Deformation Observation for a Flexible Link

- 区域：精读区
- 排名：3
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Sadeq Yaqubi, Amir Hossein Barjini, Jouni Mattila
- 机构：Tampere University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08051v1) · [PDF](https://arxiv.org/pdf/2612.08051v1)

## TLDR
The paper develops a modular geometric complementary-filter observer for a distributed IMU network on a flexible link that estimates relative rotations, gyro biases, and deformation with Lyapunov-based stability and validates it experimentally on a 4.5 m hydraulic flexible link.

## Abstract
Model-based control of flexible manipulators uses the link attitude, twist and deformation; joint encoders measure the joint motion but not the deformation. This paper develops a modular observer for a network of inertial measurement units (IMUs) on one flexible link. The specific forces of neighbouring IMUs give relative-rotation measurements whose conditioning and error sources are made explicit. The network is observed by one complementary filter on the rotation group per IMU pair, with one gyro-bias estimate per IMU, and the bias updates share the pair innovations so that the observer Lyapunov function is a sum of per-pair and per-IMU terms. The estimation errors converge under exact reconstruction, exponentially from small initial errors, and are locally input-to-state stable with respect to reconstruction errors, gyro noise and bias drift; adding an IMU adds one pair and one bias estimate, and a moving base couples through a single interface term. Mode shapes convert the estimated rotations into the deformation field and the end point pose and twist. On a 4.5 m hydraulic flexible link with five IMUs and a laser tracker, after initialization the observer follows the end point pitch through the vibration within 3 mrad, where a coordinate IMU chain deviates by up to 27 mrad, and reconstructs the first bending mode with 82% of its amplitude.


## 精读解读（中文）
### 一、研究动机
柔性机械臂的基于模型控制需要连杆姿态、扭转与变形场，但关节编码器只测关节运动，无法直接给出分布变形；基于离散弹性模型的方法受模态截断和参数误差影响，而现有坐标IMU链按平面角度逐个滤波且缺乏可反馈的稳定性分析。本文因此要为柔性连杆上的分布式IMU网络设计具有模块化Lyapunov结构的几何观测器，使其可直接为PDE或虚拟分解类控制提供变形与端点状态。

### 二、技术方案（Method）
在单根Euler–Bernoulli梁上建立以节点0为根、包含关节对U和连杆内对X_j的星形IMU网络，利用相邻IMU的比力对应关系构造相对旋转测量：关节对把读数补偿到关节点，连杆内对用杠杆臂补偿平动加速度，单轴情形用atan2重构，双弯曲角情形在条件数满足时求解，否则用固定弯曲先验补足或由陀螺传播。对每个IMU对在SO(3)上运行一个几何互补滤波器，每只IMU维护一个陀螺零偏估计，零偏更新共享各对的新息，使观测器Lyapunov函数分解为逐对与逐IMU项；用陀螺递推姿态、用重构旋转校正漂移，而非训练网络。最后由模态振型把估计的相对旋转映射为变形场以及端点位姿与速度，并允许运动基座通过单一接口项进入。

### 三、结果（Result）
理论上，在重构精确时估计误差从小初始误差指数收敛，并对重构误差、陀螺噪声和零偏漂移局部输入到状态稳定；增加IMU只增加一个IMU对和一个零偏估计，运动基座仅通过一个接口项耦合。实验在4.5 m液压柔性连杆、5个IMU和激光跟踪仪上进行，初始化后观测器跟踪端点俯仰振动误差在3 mrad以内，而坐标IMU链偏差可达27 mrad。估计还以82%的幅值重构第一阶弯曲模态。

### 四、结论（Conclusion）
该工作给出了一种无需柔性体动态模型、可按IMU对模块化组装的几何观测器，为柔性机械臂基于模型控制提供带稳定性证书的变形与端点状态估计。其精度依赖于相对旋转重构的可观测条件、先验一致性和局部ISS性质，当前验证限于单根柔性连杆及无扭转Euler–Bernoulli假设，但结构上可作为完整机械臂IMU网络的基本单元。

### 五、方法论与关键技术细节
关键实现包括：相对旋转由补偿后的比力对应u_p≈R_Z u_c给出，单角可观测条件为‖a×u_p‖/‖u_p‖≥s_min，双弯曲角条件为s_2=|u_p^T R_z(φ_z)e_x|/‖u_p‖≥s_min；不满足时使用不自适应先验或陀螺传播，先验失配与未补偿变形加速度均进入重构误差界。滤波器增益k_P,Z与k_I,j分别决定校正带宽和零偏积分速度，新息ε_Z=vex(P_a(R_check R_hat^T))只在重构可靠时可信，持续性重构偏置不会被滤波消除。分析依赖重构误差有界假设，给出的是小误差指数收敛和局部ISS而非全局结论；连杆内对保留变形加速度和偏移的变形部分，类型(iii)角度仅受积分零偏误差限制且不具收敛性。方法复杂度随IMU数线性增长，但未建模扭转、采用固定先验和处理运动基座误差为外部输入是主要约束。
