# Provably Probabilistic Safe Controller Synthesis for Vision-Based Neural Network Control Systems

- 区域：精读区
- 排名：1
- 匹配度：6.2/10
- 来源：arxiv
- 作者：Qianlong Hu, Hanrui Zhao, Liqian Chen, Zhengfeng Yang, Banghu Yin, Ji Wang
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11725v1) · [PDF](https://arxiv.org/pdf/2612.11725v1)

## TLDR
The paper proposes SafePVC, a framework combining cGAN-based visual modeling, RL pretraining, data-driven disturbance estimation, and martingale-guided neural stochastic barrier certificates with counterexample-driven refinement to synthesize vision-based neural network controllers with formally provable probabilistic safety guarantees.

## Abstract
The prevalence of nonlinear systems in safety-critical domains calls for controllers with safety guarantees, while vision-based control relies on high-dimensional images complicates both decision-making and formal safety analysis under uncertainty. This paper proposes a provably safe controller synthesis method for vision-based neural network control systems. We first employ a conditional generative adversarial network (cGAN) to approximate the mapping from system states to visual observations and combine it with RL-based pretraining to build a verifiable closed-loop structure. A data-driven model quantifies uncertainties from environmental perturbations, while martingale theory guides the learning of a stochastic barrier certificate (SBC) to provide rigorous probabilistic safety bounds. Furthermore, counterexamples from verification are used to alternately refine both the controller and certificate networks, ultimately yielding a controller with formally provable probabilistic safety guarantees. Experimental results on widely studied benchmarks demonstrate the efficiency and effectiveness of our approach.


## 精读解读（中文）
### 一、研究动机
视觉基神经网络控制系统广泛用于安全关键场景，但高维图像输入使控制决策与形式化安全分析都很困难。已有可达性验证方法存在过近似保守、计算开销大和多步推理误报等问题，且通常只给定性安全结论；基于控制屏障函数的视觉控制又常依赖在线优化，缺少无限时域上的全局概率安全保证。因此需要为视觉基神经网络控制系统合成兼具高性能与可证明概率安全下界的控制器。

### 二、技术方案（Method）
方法先用cGAN学习从系统状态和潜在环境扰动到灰度图像观测的映射，并将生成器蒸馏为带谱范数Lipschitz正则的紧凑MLP以提升可验证性，再用PPO在估计状态上预训练视觉控制器。随后通过数据驱动方式采样状态与扰动，以基准控制和扰动控制下下一状态之差估计状态扰动分布，构成可验证闭环系统。安全合成阶段以鞅理论约束的随机屏障证书SBC为核心，用神经网络SBC的复合损失惩罚期望下降条件及初始集/不安全集区域约束，并用蒙特卡洛估计期望、CROWN区间传播和Lipschitz界验证SBC各条件。验证产生的反例用于SBC与控制器交替优化，控制器损失包含期望下降最大化、Lipschitz正则和相对预训练策略的行为相似约束，迭代直至获得有效SBC及形式可证明的概率安全下界。

### 三、结果（Result）
在X-Plane11轨迹跟踪和CARLA紧急制动基准上，SafePVC成功构建可验证闭环并合成SBC。消融对比中，固定控制器只提供中等安全保证，联合更新方案在给定迭代内未收敛，而所提验证引导的交替优化以更少迭代获得更高的可验证安全下界。不同扰动强度实验进一步计算了控制器的安全概率下界，显示方法对扰动幅度变化具有鲁棒性；摘要和实验总体表明该方法在基准任务上有效且高效。

### 四、结论（Conclusion）
论文提出一种面向视觉基神经网络控制系统的可证明概率安全控制器合成框架，将强化学习预训练与随机屏障证书结合，在无界时域上给出形式化概率安全保证，并通过验证反例迭代改进控制器和证书网络。实验表明该方法能兼顾控制性能与高概率安全，适用于安全关键视觉控制场景；未来工作将探索更高分辨率图像生成和更复杂环境潜在变量，以扩展可验证的视觉控制系统性质与控制器合成范围。

### 五、方法论与关键技术细节
关键假设包括系统动力学已知、观测函数与控制策略未知，环境扰动经独立随机变量建模，状态空间紧且相关函数满足Lipschitz连续性。实验中cGAN在X-Plane11和CARLA的潜在变量维度分别为2和4，使用10000和400个状态-图像对并下采样，小数据下cGAN易模式崩溃，故采用MLP监督微调；PPO批大小为64、训练200k步。SBC训练采用蒙特卡洛期望估计、初始/不安全区域惩罚和Lipschitz正则，验证使用CROWN及定理3.1的Lipschitz界；优化采用SBC与策略交替更新并利用验证反例。局限在于实验中的状态扰动由人工指定均匀界近似，并非真实环境扰动经系统级网络分析得到，图像分辨率和潜在变量规模有限，且Lipschitz界与区间传播可能带来保守性。
