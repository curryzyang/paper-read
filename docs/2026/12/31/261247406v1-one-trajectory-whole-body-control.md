# One Trajectory, Whole-Body Control

- 区域：精读区
- 排名：9
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Zhongxiang Lei, Jinyan Liu, Xuesong Li
- 机构：Beijing Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47406v1) · [PDF](https://arxiv.org/pdf/2612.47406v1)

## TLDR
A single learned whole-body policy enables a humanoid to follow just one timed wrist- or ankle-trajectory in the initial upright frame—implicitly handling gait, balance, and base motion from proprioception without external motion capture—achieving precise simulated spatial writing and tracking.

## Abstract
AI agents increasingly invoke manipulation skills by specifying end-effector trajectories. How much information must an agent provide to control a humanoid? For the motions studied, one timed XYZ path for a wrist or ankle suffices. The agent gives the path in the initial upright frame. The policy tracks the selected endpoint in space and uses the other three as body-relative posture cues. In simulations with ideal proprioception, the robot estimates base displacement from joint and inertial signals without external motion capture. The agent prescribes no gait, base motion, joint trajectories or end-effector orientation. At matched lengths, hand paths sampled before inverse kinematics cover 83.4% and 82.4% of the 5 cm grid cells for the left and right hands, respectively. The simulated G1 writes inscriptions up to 4.45m wide. Of 880,873 frames with targets beyond initial reach, 60.6% pass a fixed-shoulder test for reach extension, but only 16.7% have a wrist error of at most 10 cm. In a diagnostic replay, using simulator base displacement reduces mean error on these frames from 38.95 to 15.50 cm. Tracking accuracy on hardware remains untested.


## 精读解读（中文）
### 一、研究动机
AI 智能体通常用末端执行器轨迹调用操作技能，但固定基座机械臂只需逆运动学即可跟随腕部轨迹，而人形机器人还必须同时维持平衡、落脚并协调躯干与基座运动。论文因此追问：在仍能产生期望末端运动的前提下，调用方最少需要指定多少信息，以及如何在改变局部坐标系的情况下保持轨迹语义不变。

### 二、技术方案（Method）
提出 Gungnir：调用方为整条路径选定一个腕部或踝部，并在初始直立坐标系中给出带时间戳的 XYZ 点列，不提供朝向、步态、基座指令、落脚点或关节轨迹。控制器用关节与 IMU 信号在线估计基座位移与偏航，把目标映射到当前直立坐标系，以被选末端的三维跟踪误差驱动全身，其余三个末端则作为相对参考姿态的局部姿态线索；单一共享策略 π 输出全部 29 个关节动作，回放时输入当前目标及随后 49 个采样点，手动模式下则锁存实测偏移并关闭预览窗口。训练前先采用覆盖引导采样合成手部路径——在逆运动学求解之前采样候选路径，再由命令条件运动先验 CMP 从本体感觉与命令状态预测下一关节姿态并作为策略输入特征。

### 三、结果（Result）
在长度匹配时，逆运动学之前采样的手部路径分别覆盖左右手 5 cm 网格单元的 83.4% 与 82.4%；仿真 G1 仅凭本体感觉完成了宽达 4.45 m 的书写与空间跟踪任务，并在 1 Hz、50 N 侧向推扰下保持跟踪。在 880,873 帧目标超出初始可达范围的统计中，60.6% 通过固定肩部的可达扩展检验，但仅 16.7% 的帧腕部误差不超过 10 cm；诊断性回放显示，用仿真器基座位移替代在线估计可把这些帧的平均误差从 38.95 cm 降至 15.50 cm。硬件上的跟踪精度尚未测试。

### 四、结论（Conclusion）
在所研究的运动范围内，一条在初始直立坐标系中定义的带时间戳 XYZ 路径足以驱动人形机器人完成全身协调的末端跟踪，无需调用方规定步态、基座运动、关节轨迹或末端朝向。该接口的极简性仅指调用方提供的信息量，策略本身仍可很大并依赖丰富的本体感觉；且接口限于位置跟踪，无法直接指定力、朝向、多约束或接触选择，在线基座定位误差仍是超范围目标精度偏低的主要瓶颈。

### 五、方法论与关键技术细节
关键实现包括：所选末端的目标误差在直立坐标系中化简为 e=Y_t^T(p*−p)，其范数等于世界系距离，因此基座平移 δ 只改变被选末端的误差而不强迫其他肢体补偿；其余三个末端的参考位置在训练时由参考基座姿态插值得到，执行时则锁存起始实测偏移，从而无需调用方额外提供目标点。姿态预测器接收四个目标和 one-hot 选择向量，并通过完整旋转转到体坐标系；与 ResGAC 的贴地偏航系不同，这里的直立原点随基座三维移动。带单点选择的零空间维度为 d−rank(J_i)（J_i 为保留 d 列的端点雅可比），说明单点约束下仍有大量全身姿态可选，策略依靠跟踪、接触与平衡奖励在其中做选择，但这些奖励不保证稳定性。局限包括：依赖理想本体感觉与仿真，硬件未验证；仅支持位置跟踪；在超出初始可达范围的帧上通过可达扩展检验但腕部精度有限（平均误差 38.95 cm，理想基座位移下为 15.50 cm），说明在线位移估计精度对性能至关重要。
