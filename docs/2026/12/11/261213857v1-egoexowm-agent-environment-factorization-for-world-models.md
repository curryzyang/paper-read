# EgoExoWM: Agent-Environment Factorization for World Models

- 区域：精读区
- 排名：5
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Raktim Gautam Goswami, Prashanth Krishnamurthy, Mike Rabbat, Farshad Khorrami, Yann LeCun
- 机构：Advanced Machine Intelligence Labs, New York University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13857v1) · [PDF](https://arxiv.org/pdf/2612.13857v1)

## TLDR
EgoExoWM improves world models by using a minimal analytical ego model to predict the agent’s own future states and conditioning a learned agent-environment interaction model on these predictions, reducing learnable complexity and achieving better robotic control with far fewer parameters and robustness to agent changes.

## Abstract
World models learn system dynamics from observation, typically by training large networks to predict future states from the current state and actions. Most natural systems, however, split into an agent (ego) and the environment (exo) it acts on, such as a robot arm manipulating objects on a table. The full system may be high-dimensional and noisy, but the agent itself is low-dimensional and well defined, and its motion follows well-known deterministic equations. As such, learning the agent's dynamics from data spends capacity on a solved problem. We, therefore, propose EgoExoWM, a world model in which the agent predicts its own future states with a minimal analytical ego model, and these predictions condition a learned model that captures the agent-environment interaction. We show that this reduces the complexity of the dynamics the overall model must learn, so it needs significantly fewer parameters. In fact, on the OGBench Cube and Scene robotic tasks, EgoExoWM outperforms established baselines by 13 percentage points with roughly a third of their predictor parameters. Beyond saving compute, its ego model lets EgoExoWM adapt to changes in the agent, such as controller gains and frequencies, with minimal performance drop. Project Page: https://raktimgg.github.io/egoexowm-website/


## 精读解读（中文）
### 一、研究动机
自然系统通常可分解为低维、定义明确且运动方程已知的智能体（ego）与高维、含噪声且接触复杂的环境（exo），但现有世界模型把二者放在同一网络中联合学习，浪费容量去重新发现已解决的智能体动力学并需从数据推断其约束。将已知的智能体动力学与未知的智能体—环境交互分离，可降低整体模型需要学习的动力学复杂度。

### 二、技术方案（Method）
EgoExoWM以可测的智能体内部状态r_k和图像I_k为输入，先用解析ego模型把动作序列逐步积分，得到忽略接触的意图状态，并转换为关键点条件；视觉编码器将图像编码为e_k，交互预测器以s_k=e_k⊕r_k和意图关键点为输入，用残差因果Transformer预测K步后的环境与智能体状态。训练使用无奖励、无目标的play数据，采用预测损失与正则化损失，测试时以该世界模型作为MPC的转移模型，根据当前观测和目标图像搜索动作序列。

### 三、结果（Result）
在OGBench Cube和Scene机器人任务上，EgoExoWM比已建立的基线平均成功率高13个百分点，而预测器参数量约为其三分之一；其解析ego模型还使模型在控制器增益和控制频率变化时仅出现很小性能下降，并在仿真、真实机器人及BEV导航评估中展示了有效性。

### 四、结论（Conclusion）
EgoExoWM通过智能体—环境因子分解，把已解决的智能体动力学移出学习器，只学习真正未知的交互，从而显著降低学习复杂度并提升参数效率；结果表明结构化先验能让世界模型以更少参数取得更高控制成功率，并对智能体侧变化保持鲁棒。

### 五、方法论与关键技术细节
关键实现是ego模型按每个控制步内的n个δt子步积分，机器人采用PD控制与刚体动力学、导航采用运动学自行车模型，而学习预测器仍在K步跨度上输出；条件不用原始意图状态而用前向运动学关键点、腕部旋转和夹爪开度等并做训练集标准化，实验显示优于直接状态条件。视觉侧可选从零训练的CLS-token模型或冻结DINOv2的patch-token模型，多相机拼接patch并加视图嵌入，交互预测器为残差因果Transformer，训练含预测与SIGReg类正则化以防表征坍缩。局限是依赖智能体内部状态可测及动力学/标定已知，接触与环境交互仍靠数据学习，解析ego模型的误差可能传播，超参涉及K、n、δt及控制器增益Kp、Kv等。
