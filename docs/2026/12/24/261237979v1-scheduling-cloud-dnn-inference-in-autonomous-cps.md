# Scheduling Cloud DNN Inference in Autonomous CPS

- 区域：精读区
- 排名：4
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Cem Baykal, Prateek Ganguli, Tingan Zhu, Samarjit Chakraborty
- 机构：TUM Institute for Advanced Study, The University of North Carolina at Chapel Hill
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37979v1) · [PDF](https://arxiv.org/pdf/2612.37979v1)

## TLDR
This paper proposes a causal Shift-Response Policy (SRP) that schedules delayed cloud DNN inference in autonomous cyber-physical systems by combining normalized changes in onboard perception estimates and already-issued control commands, reducing cloud requests by 34.5% versus the lowest-rate periodic baseline on F1TENTH circuits while slightly improving mean maximum cross-track error.

## Abstract
A fundamental problem in cloud robotics is to determine when a robot should request remote perception while continuing to control its motion locally. A request consumes communication and computing resources, and its result describes an earlier state of the robot. We study autonomous cyber-physical systems in which an onboard deep neural network (DNN) processes every observation and a cloud DNN provides a second estimate for selected observations. The objective is to reduce the frequency of cloud inference while limiting deviations from a reference trajectory. Existing approaches to robot offloading select a prediction source or allocate a communication budget according to prediction quality and cost. In our formulation, the local controller has already issued a command when the scheduler decides whether to request a correction for subsequent commands. We use this control response to assess the relevance of a change in perception. The proposed Shift-Response Policy (SRP) combines normalized changes in the local estimates and the issued commands to determine a request probability. SRP includes the current sample in its running statistics, whereas a second policy, SRP-o, uses the preceding statistics. We derive conditions under which a delayed correction reduces estimation error and establish bounds on observation age. In closed-loop simulations on seven held-out F1TENTH circuits with a delay of 20 control periods, SRP requested cloud inference on 4.367% of steps, compared with 6.670% for the lowest-rate periodic policy evaluated. This represents a 34.5% reduction in requests per step. The mean maximum cross-track error decreased from 55.824 to 53.067 cm, while the root mean square error increased by 0.088 cm.


## 精读解读（中文）
### 一、研究动机
在云机器人自主信息物理系统中，机器人需决定何时请求云端感知、何时仅依靠本地控制；每次请求消耗通信与计算资源，且返回结果对应机器人较早状态。既有卸载方法多按预测质量与成本选择预测源或分配通信预算，而该文设定本地控制器已发出当前命令后，调度器再决定是否为后续命令请求云端校正，因此需要利用控制响应对感知变化的相关性进行评估。目标是在限制相对参考轨迹偏差的同时降低云端推理请求频率。

### 二、技术方案（Method）
系统在每个控制步由本地DNN处理LiDAR扫描并估计左墙距离、赛道宽度和航向误差，在调度器决定q_k后可将当前扫描送入云端DNN，固定延迟L步返回。收到云端结果时，用同一扫描的云端与本地估计差c_s=f^C_s-f^E_s并按对角融合权重校正当前本地估计；SRP与SRP-o将各特征增量和已发出控制命令增量分别用运行统计量归一化，相乘得到感知偏移与控制响应指标，再与运行基线比较以确定可请求时的请求概率。两者均因果运行、每步仅需一次本地DNN推理，启动时发起云端通信并在规定无回复间隔后强制刷新，且限制同时只有一个未完成请求。仿真在7条未参与训练的F1TENTH赛道闭环进行，延迟20个控制周期，并与周期性、随机化、阈值和不确定性基线比较。

### 三、结果（Result）
在延迟20个控制周期的闭环仿真中，SRP仅有4.367%的控制步请求云端推理，而评估中最低请求率的周期策略为6.670%，相当于每步请求数降低34.5%。SRP将平均最大横向轨迹误差从55.824 cm降至53.067 cm，但均方根误差增加0.088 cm。

### 四、结论（Conclusion）
结果表明，将控制命令响应与本地感知偏移结合来调度云端推理，可在几乎不牺牲闭环跟踪精度的情况下显著减少请求次数，并略改善最坏横向偏差，同时为延迟校正的有效条件及请求间隔、观测年龄界限提供理论分析。该框架适用于本地可独立完成每步控制、云端按需提供延迟校正的自主CPS，但碰撞避免等安全结论仍需额外信息。

### 五、方法论与关键技术细节
该策略不涉及训练损失或离线模型训练，核心是在线运行统计归一化；SRP在评分前纳入当前样本并更新基线，SRP-o则使用此前统计量，请求概率由特征偏移与控制响应乘积相对基线确定。分析给出了延迟校正降低估计误差的条件、融合权重与本地误差持续性之间的关系，以及固定延迟可靠送达下请求间隔和观测年龄上界；实现假设请求可靠且按序返回、传输不延迟本地命令，并允许仅一个未完成请求。实验以平均最大横向误差、RMSE及可用时的碰撞和完赛率为指标，且由于请求会改变后续扫描和调度分布，必须闭环评估而非仅在录制扫描序列上回放。
