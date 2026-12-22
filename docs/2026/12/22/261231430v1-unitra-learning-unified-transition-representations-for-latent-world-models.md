# UniTra: Learning Unified Transition Representations for Latent World Models

- 区域：精读区
- 排名：10
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Chensheng Wang, Yunfan Li, Boyun Li, Peng Hu, Yuanbiao Gou, Xi Peng
- 机构：University of Macau, Sichuan University, Tianfu Jincheng Laboratory
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31430v1) · [PDF](https://arxiv.org/pdf/2612.31430v1)

## TLDR
UniTra learns a unified, transition-centric latent representation shared across forward, inverse, and backward dynamics by combining masked-transition prediction with cross-formulation consistency, improving latent world modeling and goal-conditioned planning.

## Abstract
World models commonly learn forward dynamics by predicting future states from current states and actions. Yet the same interaction can also be formulated through inverse dynamics, which infers the action from the initial and resulting states, and backward dynamics, which infers the initial state from the action and resulting state. These formulations capture different environment dynamics underlying the same interaction, raising the question of whether they reveal a shared underlying dynamical structure. To answer this question, we propose UniTra, a transition-centric representation learning framework for latent world models. UniTra represents an interaction as a state transition and learns a unified representation across different dynamical formulations. By combining masked-transition prediction with cross-formulation consistency, UniTra encourages the learned representations to capture the underlying dynamical structure shared across different formulations. The resulting representation supports multiple dynamics readouts, including forward prediction, inverse action inference, and backward state inference. Extensive experiments provide empirical evidence for a shared, learnable dynamical structure across these formulations and demonstrate the effectiveness of UniTra in latent world modeling and goal-conditioned planning. Code will be available on GitHub.


## 精读解读（中文）
### 一、研究动机
世界模型通常只把动力学学习表述为由当前状态和动作预测下一状态的前向预测，但同一交互还可表述为逆动力学和反向动力学。现有工作多将逆/反向动力学作为辅助目标，未显式检验不同动力学表述是否揭示共享的底层动力学结构，也未学习可跨表述复用的统一转移表示。

### 二、技术方案（Method）
UniTra将一次观测-动作转移(o_t,a_t,o_{t+1})经共享观测编码器E映射为潜在状态z_t,z_{t+1}，形成T=(z_t,a_t,z_{t+1})；随后每次遮蔽一个分量构造前向、逆、反向三个视图，用共享线性投影G_z和动作MLP G_a投影并拼接为转移token序列，再由共享Transformer编码为统一表示h_t^(r)。训练目标包括：对每个视图用对应读出π_r预测被遮蔽分量的掩码转移预测MSE损失，以及对三个视图的L2归一化表示两两计算平方欧氏距离的跨表述一致性损失，并加入LeWM中的SIGReg潜在状态正则，总损失为L_pred+λ_con L_con+λ_reg SIGReg。

### 三、结果（Result）
论文在TwoRoom、Reacher、PushT、Cube四个连续控制任务上评估目标条件规划，并与LeWM、DINO-WM、PLDM、SMWM在同一数据和相同测试/规划设置下重训练比较；实验提供不同动力学表述存在共享可学习动力学结构的经验证据，并表明UniTra能支持前向预测、逆动作推断和反向状态推断等多种读出，在潜在世界建模和目标条件规划中有效。消融实验显示掩码转移预测和跨表述一致性等目标对规划性能有贡献，表示匹配与潜在距离引导动作选择的分析支持所学结构；但所给预览未包含完整表格，无法提取具体成功率数值。

### 四、结论（Conclusion）
不同动力学表述可以被统一到以状态转移为中心的共享表示中，且该表示能够同时服务多种动力学读出与规划。UniTra将世界模型学习从单一前向预测推进到对交互底层动力学结构的统一刻画，并验证了该结构在这些连续控制任务中的可学习性与实用性。

### 五、方法论与关键技术细节
关键实现包括：三个视图分别遮蔽z_{t+1}、a_t、z_t；潜状态投影共享而动作使用MLP；一致性只在归一化表示上约束方向，未归一化表示仍供读出使用，δ用于数值稳定；预测损失为逐视图MSE，总目标含λ_con与λ_reg权重，正则采用SIGReg。实验为像素输入设置并对DINO-WM省略本体感知输入，基线均在相同数据重训练、相同测试与规划设置下比较；超参和实现细节在补充材料中。局限性是当前证据限于四类任务且预览缺少完整数值结果，共享结构假设依赖同一转移的三种重构视图可用，归一化一致性主要约束方向而非幅度。
