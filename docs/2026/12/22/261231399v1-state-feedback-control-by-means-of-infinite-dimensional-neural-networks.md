# State-feedback control by means of infinite-dimensional neural networks

- 区域：精读区
- 排名：1
- 匹配度：5.9/10
- 来源：arxiv
- 作者：Epiphane Loko, Thomas Meurer, Christophe Prieur
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31399v1) · [PDF](https://arxiv.org/pdf/2612.31399v1)

## TLDR
The paper introduces a difference-delay neural network with infinitely many layers and neurons that generalizes classical finite neural networks and provides a procedure for constructing standard approximations, then uses it to design LMI-based state-feedback controllers that stabilize finite-dimensional linear systems without a priori bounds on network size, demonstrated on a vehicle system.

## Abstract
We introduce a novel neural network (NN) mathematical representation which consists of an infinity of layers, each containing infinitely many neurons. This architecture is modeled by a difference-delay equation in the form introduced by Hale. We first establish that such delay NN encompasses classical neural networks with a finite number of layers and/or neurons. We then provide a systematic procedure for constructing standard NNs from this generalized architecture. Furthermore, we investigate the stabilization of linear finite-dimensional systems by means of feedback laws generated from the proposed difference-delay neural network. As a consequence, our approach does not require any a priori restriction on the size of the NN and can instead be adapted to the memory capacity of the computer on which it is implemented. This result generalizes existing stabilization results based on NN state-feedback controllers, as well as those involving saturated actuator control. Finally, we demonstrate the effectiveness of the proposed methodology through applications to a vehicle system.


## 精读解读（中文）
### 一、研究动机
现有神经网络状态反馈镇定结果通常受网络深度或宽度限制，ODEnet/DiPaNet等连续化表示又只覆盖特定结构约束，因此需要新的数学表示来统一有限与无限深度/宽度神经网络，并回答深度和宽度趋于无穷时能否仍构造镇定反馈律的问题。作者希望去除对网络规模的事先限制，使网络有效规模只受计算机内存与算力约束，从而降低近似误差并推广带执行器饱和的镇定结果。

### 二、技术方案（Method）
论文提出DelayNet，用Hale型差分-延迟方程表示无限层、无限神经元网络：以τ∈[0,1]参数化神经元连续体、s∈[0,ℓ]参数化层连续体、δ>0耦合相邻层，网络状态满足z(τ,r)=L(τ,r)y（r∈[−δ,0]）、z(τ,s)=φ(s,∫_0^1 w(τ,ν,s)z(ν,s−δ)dν)（s∈[0,ℓ]），输出为u=∫_0^1 ar w(τ)z(τ,ℓ)dτ。作者在φ全局Lipschitz、φ(s,0)=0、L/w/ar w连续及相容性条件下证明解的存在唯一性，证明该架构包含有限层/有限神经元经典网络及ODEnet/DiPaNet等连续表示，并给出从DelayNet系统构造标准离散NN的步骤。控制部分将该DelayNet输出作为有限维线性系统的状态反馈，用扇区条件约束激活函数诱导的非线性，并导出保证镇定的线性矩阵不等式条件。

### 三、结果（Result）
理论上，DelayNet不仅覆盖常规有限深度和宽度NN，还覆盖无限宽度连续NN以及ODEnet/DiPaNet等无限深度表示，并可通过系统化构造获得标准NN近似；所导出的LMI条件可在不预设网络规模上界的情况下生成镇定有限维线性系统的反馈律。车辆系统仿真验证了方法的有效性，且与基于IQC和off-by-one IQC的Yin-Arcak结果相比，所估计的吸引域保守性显著降低。

### 四、结论（Conclusion）
DelayNet为统一描述有限和无限深度/宽度神经网络提供了差分-延迟方程框架，并将NN状态反馈镇定从固定规模网络推广到规模可由计算资源决定的无限维表示。该工作把NN控制器镇定、执行器饱和类非线性以及局部分析统一到LMI框架中，扩展了已有NN反馈镇定和饱和控制结果，说明无限维NN表示可用于实际系统控制并给出更少保守的吸引域估计。

### 五、方法论与关键技术细节
关键实现细节包括：DelayNet的层与神经元均由连续变量参数化，δ控制层间延迟耦合，ℓ为层连续体长度；需要φ全局Lipschitz、φ(s,0)=0、L和权重函数连续以及初始相容性条件以保证Hale型中立泛函微分方程适定。控制分析不依赖有限网络规模先验，而是通过扇区条件/局部扇区处理激活函数非线性并转化为LMI可行性，因而网络可实现规模可随内存和算力自适应；方法主要面向有限维线性被控对象和局部镇定，论文给出车辆系统仿真，但未提供统一训练损失或数值超参，其保守性与适用范围仍取决于LMI条件和扇区估计。
