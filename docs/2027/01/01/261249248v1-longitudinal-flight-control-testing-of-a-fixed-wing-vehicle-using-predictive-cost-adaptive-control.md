# Longitudinal Flight-Control Testing of a Fixed-Wing Vehicle Using Predictive Cost Adaptive Control

- 区域：精读区
- 排名：4
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Riley J. Richards, Karl Simon, Michael Suh, Dennis S. Bernstein
- 机构：University of Michigan, Naval Air Warfare Center Aircraft Division
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49248v1) · [PDF](https://arxiv.org/pdf/2612.49248v1)

## TLDR
This paper experimentally demonstrates that predictive cost adaptive control (PCAC), using online recursive-least-squares system identification without any prior aerodynamic model or offline data, can serve as a data-driven longitudinal autopilot for a fixed-wing aircraft.

## Abstract
Autopilots for fixed-wing aircraft are typically designed based on linearized aerodynamic models consisting of stability and control derivatives obtained from wind-tunnel testing. The resulting local controllers are then pieced together using gain scheduling. For applications where the aerodynamics are unmodeled, the present paper proposes an autopilot based on predictive cost adaptive control (PCAC). As an indirect adaptive control extension of model predictive control, PCAC uses recursive least squares (RLS) with variable-rate forgetting for online, closed-loop system identification. At each time step, RLS-based system identification updates the coefficients of an input-output model whose order is specified by the user. For MPC, the receding-horizon optimization is performed by solving a quadratic program at each iteration. The present paper experimentally investigates the performance of PCAC for fixed-wing aircraft without using any prior aerodynamic model or offline data collection.


## 精读解读（中文）
### 一、研究动机
固定翼自动驾驶仪通常依赖风洞或计算建模得到的稳定性与控制导数，再通过增益调度拼接局部控制器；当气动模型昂贵、未知或因结冰、损伤等变化时，传统方案难以可靠工作。本文因此研究一种不依赖先验气动模型和离线数据的自适应自动驾驶仪，以应对未建模运动学、动力学与气动特性。

### 二、技术方案（Method）
PCAC将在线闭环系统辨识与输出反馈模型预测控制结合：用带变速率遗忘的递归最小二乘估计用户指定阶数的输入输出模型系数，遗忘因子由基于F检验的误差统计调整；将估计模型实时写成块可观测规范形状态空间模型，并预测未来输出；在每个采样时刻通过求解二次规划进行滚动时域优化，同时施加输出约束并生成控制输入。整个流程为冷启动间接自适应控制，辨识所用激励由闭环运行自生成，不需要额外探测输入或离线数据。

### 三、结果（Result）
论文报告了对固定翼飞行器纵向飞控的实验测试，PCAC在无先验气动模型、无离线数据采集、无增益调度的条件下作为冷启动自适应自动驾驶仪运行，验证了在线闭环辨识与QP滚动优化相结合的可行性。由于所给文本未包含具体实验数值和对比指标，核心可复现结论应理解为定性的实验可行性验证，而非具体性能增益数字。

### 四、结论（Conclusion）
PCAC可作为固定翼飞行器的一种数据驱动自适应自动驾驶方案，其价值在于避免传统增益调度对精确线性气动模型的依赖，并能在未建模或变化气动条件下在线更新模型并实施约束MPC。该研究支持其在高不确定性场景下的应用潜力，但宽飞行包线、长期稳定性及定量性能仍需更多实验评估。

### 五、方法论与关键技术细节
关键实现包括：模型阶数为用户指定超参数，辨识模型为线性输入输出形式，适合配平附近动力学；RLS使用变速率遗忘，遗忘启用阈值、延迟和增益等需设置；BOCF状态由输入、输出和当前系数估计显式构造，供MPC预测；每步求解QP以处理输出约束并生成控制量；PCAC依赖闭环自激励而非附加探测信号。局限性是模型线性、局部有效，冷启动初期辨识可能依赖足够激励，且文本未给出具体飞行条件、超参数、试验次数与性能指标。
