# Development and Field Evaluation of a Single-Antenna RTK-GNSS Navigation System for an Over-the-Row UGV in Cotton Fields

- 区域：精读区
- 排名：8
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Asifur Rahman, Hussein Gharakhani, John Wes Lowe, Jingdao Chen, Brian K. Pieralisi, Md Sazedur Rahman, Conner Wright
- 机构：Mississippi State University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35759v1) · [PDF](https://arxiv.org/pdf/2612.35759v1)

## TLDR
This study developed and field-evaluated a single-antenna RTK-GNSS navigation system for a modified over-the-row UGV in cotton fields, achieving centimeter-scale lateral path tracking and consistent waypoint acceptance to support future robotic plastic-contaminant retrieval.

## Abstract
Preharvest plastic contamination in cotton fields creates a need for autonomous ground vehicles capable of navigating crop rows and supporting robotic retrieval. This study developed and field-evaluated a single-antenna real-time kinematic global navigation satellite system (RTK-GNSS) navigation framework for a modified over-the-row unmanned ground vehicle (UGV). A controller combining cross-track error (XTE), the lateral deviation from the reference path, with proportional-derivative (PD) feedback, low-pass filtering (LPF), trajectory-derived heading feedback, steering constraints, and an adaptive-speed approach to predefined target positions (waypoints) was implemented. Straight-line guidance was evaluated on nominal 111 m reference paths at commanded speeds of 0.50, 0.75, and 1.00 m/s at Site A (gravel road) and Site B (cotton field). Waypoint navigation was evaluated at 4, 8, and 16 m spacing. The median absolute unfiltered (raw) XTE was 1.2 cm at Site A and 1.1 cm at Site B, with corresponding 95th-percentile errors of 5.5 and 3.5 cm, respectively. The mean radial waypoint acceptance distances, measured from the UGV position when the target was accepted to the commanded waypoint, were 13.8 cm at Site A and 13.5 cm at Site B, consistent with the predefined 15 cm arrival radius. The results demonstrate centimeter-scale RTK-GNSS-referenced lateral tracking and consistent target acceptance under the tested field conditions, providing a navigation foundation for subsequent integration with robotic plastic contaminant retrieval.


## 精读解读（中文）
### 一、研究动机
棉花预收获阶段的塑料袋、地膜和包装物等塑料污染会混入籽棉并在加工中破碎，增加清理难度并降低纤维质量，因此需要能在棉行间自主导航并支持机器人回收的地面平台。现有研究多集中于无人机检测，针对过行式UGV在棉田中的专用导航系统开发与田间评估仍较少，本文旨在为后续塑料污染物回收提供厘米级导航基础。

### 二、技术方案（Method）
将Farm-ng Amiga改造为具有1.68 m内部高度和1.83 m内部宽度的过行式UGV，以NVIDIA Jetson Orin Nano运行导航算法，并通过Adafruit Feather M4经CAN总线向底盘发送速度和角速度指令；定位采用ArduSimple simpleRTK2B双频ZED-F9P基准站加车载单天线RTK-GNSS，约5 Hz接收NMEA GGA位置。导航以局部等距圆柱投影建立坐标，基于当前参考段计算有符号横向偏差XTE和参考航向，由连续GNSS位移估计运动航向（位移阈值0.08 m、最近不超过10个航向做圆均值），并将XTE与航向误差经PD反馈、低通滤波、角速度及角增量约束生成转向，同时结合航点到达/保持逻辑和自适应速度控制。田间在A点砾石路和B点棉田的约111 m参考直线上以0.50、0.75、1.00 m/s测试直线跟踪，并以4、8、16 m间距测试航点导航。

### 三、结果（Result）
未滤波原始XTE的中位绝对值在A点为1.2 cm、B点为1.1 cm，95分位误差分别为5.5 cm和3.5 cm；航点接受时的平均径向接受距离在A点为13.8 cm、B点为13.5 cm，与预设15 cm到达半径一致。结果表明在测试速度、路面和棉田条件下实现了厘米级横向跟踪与稳定的航点接受。

### 四、结论（Conclusion）
单天线RTK-GNSS结合XTE/航向PD反馈、低通滤波、转向约束和自适应速度，可在无IMU条件下为改造过行式UGV提供厘米级直线跟踪和一致的航点导航能力。该导航框架可作为后续集成机械臂和塑料污染物视觉检测回收系统的地面导航基础，但本研究未评估机械臂工作空间、结构载荷和作物接触性能。

### 五、方法论与关键技术细节
系统硬件包括Jetson Orin Nano、Feather M4 CAN桥接器、ArduSimple simpleRTK2B LR双频ZED-F9P基准站/流动站和单车载天线，NMEA GGA经USB以115200 baud传输并以约5 Hz记录，指令以JSON经串口发送且发送间隔0.1 s。控制实现包含局部等距圆柱坐标转换、活动参考段XTE计算、由连续位置位移估计运动航向、PD参数整定、低通滤波、角速度上限和每次更新角指令变化限制，以及航点接受与保持逻辑和自适应减速接近。关键局限是单天线航向由平移方向近似、无IMU且忽略滑移式底盘滑移；测试速度最高1.00 m/s、参考路径约111 m，定位标称精度为0.01 m+1 ppm CEP，实际性能受天线与天空可见性等田间条件影响。
