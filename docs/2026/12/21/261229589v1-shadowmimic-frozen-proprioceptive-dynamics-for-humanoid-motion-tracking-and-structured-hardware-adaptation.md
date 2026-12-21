# ShadowMimic: Frozen Proprioceptive Dynamics for Humanoid Motion Tracking and Structured Hardware Adaptation

- 区域：精读区
- 排名：7
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Fangcheng Jin, Yuqi Wang, Xiaoze Yuan, Guodong Yang, Zhengtao Zhang, En Li, Xinran Yu, Hongzheng Sun, Xiaolong Hui, Tianbo Yang, Boqian Liu
- 机构：Beijing Institute of Technology, Beijing Zhongke Huiling Robot Technology Co., Ltd., Chinese Academy of Sciences, University of Chinese Academy of Sciences
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29589v1) · [PDF](https://arxiv.org/pdf/2612.29589v1)

## TLDR
ShadowMimic introduces a single frozen proprioceptive dynamics predictor that is reused both for online delay compensation and rollout-free blind actuator identification, enabling offline structured hardware adaptation of humanoid motion-tracking policies and demonstrating recovery under actuator/inertial mismatch—including on a physical Unitree G1 with an unmodeled payload and leg-gain degradation.

## Abstract
World-model humanoid trackers can now train on a single GPU, yet their dynamics models rely on privileged simulator states and cannot be used onboard to diagnose latency, hardware wear, or unmodeled payloads. We present ShadowMimic, which pairs a proprioceptive whole-body motion tracker with a single frozen proprioceptive dynamics predictor reused across two timescales: online delay compensation and blind actuator identification from short onboard logs without motion capture, torque sensors, or simulator rollouts. Using the identified actuator profile for offline policy adaptation, we study which dynamics errors matter for closed-loop control. On two contrasting simulated plants, structured physical surrogates yield higher closed-loop completion than learned residual MLPs despite higher one-step prediction error. Across six out-of-family plants, adaptation recovers most of the oracle completion gap under actuator and inertial mismatch (with limited stance-slip recovery), but shows no detectable recovery under low ground friction. Conditioning the training-time world model alone on one cohort bit recovers most of the benefit of joint world-model and critic conditioning without adding actor inputs. On a physical Unitree G1 carrying an unmodeled chest payload, blind identification from unrelated dance logs enables one adapted policy to complete loaded kicks without safety stops while retaining unloaded execution, and lowers joint tracking error across alternating paired trials under severe leg-gain degradation.


## 精读解读（中文）
### 一、研究动机
世界模型人体运动跟踪器虽可在单GPU上训练，但其动力学模型依赖仿真器特权状态，无法机载用于诊断延迟、硬件磨损或未建模负载；域随机化、历史适配器和在线系统辨识也难以同时提供在线补偿与显式执行器模型供离线策略再训练。本文因此研究仅用机载本体感觉的单一冻结动力学预测器能否同时支撑在线延迟补偿和离线盲执行器辨识，并厘清哪些动力学误差真正影响闭环控制。

### 二、技术方案（Method）
ShadowMimic将21自由度、50Hz控制的人体全身跟踪器与一个冻结的44维本体感觉动力学预测器F0配对，控制坐标统一采用相对PD弹簧偏转δu_t=u_t^cmd−q_t。Stage I以无参考的SE接触混合世界模型Fξ学习动力学：输入航向不变55维状态、δu、上一命令偏转、仿真PD力矩估计和物理域上下文，预测双足接触概率及四种接触模式的条件增量，结合半隐式积分与解析正运动学，并以K_wm=16自回归训练；策略采用带参考前馈跳连的残差Actor和显式113维跟踪误差增广的R-SHAC评论家，在H=16想象步上优化多端点λ回报、动作平滑与软力矩裕度。Stage II冻结策略并校准44维F0，用3帧本体感觉历史和状态条件阻抗预测短时响应，由轻量GRU融合F0两步预测与去死区创新生成有界在线修正。Stage III复用同一F0，仅凭10–76.8秒、无力矩传感器的50Hz机载日志盲辨识每关节有效增益、偏置、附加阻尼、库仑阻力、死区、速度下垂和偏转帽等结构化执行器参数及整数延迟，再以1比特队列条件进行Real-to-Sim离线策略适配。

### 三、结果（Result）
在两个对比仿真对象上，结构化物理代理虽具有更高的一步预测误差，却取得高于学习残差MLP的闭环完成率，且H=16开环评估在磨损条件下改善代理排序。对六个族外对象，执行器与惯性失配下适配可恢复大部分oracle完成率差距，但对支撑期滑移恢复有限，在低地面摩擦下未检测到恢复。仅对训练期世界模型加入1比特队列条件即可恢复联合世界模型与评论家条件的大部分收益，且不增加Actor输入。实体Unitree G1承载4.5kg未建模胸部负载时，基于无关舞蹈日志的盲辨识使同一适配策略完成负载踢腿且无安全停机并保留空载执行，在严重腿部增益退化交替配对试验中降低关节跟踪误差。

### 四、结论（Conclusion）
结果表明，一个仅依赖机载本体感觉的冻结动力学预测器可复用于50Hz在线延迟补偿和无rollout的离线执行器辨识，而显式结构化物理代理比单纯降低一步预测误差更有利于闭环控制。队列感知训练和基于辨识执行器剖面的离线适配能显著缓解执行器与惯性失配，但其收益存在明确边界，尤其不能替代低摩擦等环境动力学建模。该框架为硬件磨损、未建模负载和延迟的机载诊断与策略再适配提供了可部署路径。

### 五、方法论与关键技术细节
部署观测y_t仅包含IMU角速度、投影重力、关节偏移和排除四个噪声踝关节速度后的17维关节速度，Actor只用104维步特征、8帧因果Conv1D本体感觉历史和10个多尺度未来参考token，不使用全局XY或根线速度；93维仿真状态中的49维辅助状态和47维物理上下文仅用于训练期世界模型与评论家。Fξ采用双足接触概率的四模式混合、SO(3)指数映射和解析FK，R-SHAC使用H=16、γ=0.99、λ_a=0.95，Actor参考跳连系数0.4，并加入动作平滑和软力矩裕度损失；F0在约3.6分钟标称抖动仿真数据上校准，一步关节RMSE为1.27°，在线补偿GRU约0.77ms CPU ONNX、训练21.7分钟，死区ε=0.008、最大修正0.35rad并含抗积分饱和。Stage III的辨识参数为每关节7维共147维加整数延迟，日志时长短且无力矩/动捕，辨识时对缺失的四个踝速度通道零填充。主要局限是低地面摩擦无可检测恢复、支撑期滑移恢复有限，且在线延迟补偿在标称硬件上仅验证了小修正，结构化执行器空间对更复杂接触或环境失配的外推能力仍受约束。
