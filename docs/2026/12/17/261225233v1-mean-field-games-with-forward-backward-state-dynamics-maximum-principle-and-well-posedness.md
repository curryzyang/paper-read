# Mean Field Games with Forward-backward State Dynamics: Maximum Principle and Well-posedness

- 区域：精读区
- 排名：7
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Ziyu Huang
- 机构：Humboldt University Berlin
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25233v1) · [PDF](https://arxiv.org/pdf/2612.25233v1)

## TLDR
This paper extends mean field games to distribution-dependent forward–backward state dynamics, derives a necessary and sufficient stochastic maximum principle, and proves well-posedness and uniqueness of the equilibrium via an extended continuation method under a novel monotonicity condition.

## Abstract
In this article, we study mean field games (MFGs) in which the state dynamics of each player are governed by a system of distribution-dependent forward-backward stochastic differential equations (FBSDEs), extending the classical MFG framework where the state is typically described by a controlled SDE. The main contributions are twofold. First, we establish the necessary and sufficient stochastic maximum principle for this class of MFGs by introducing the related adjoint FBSDEs, and we derive the resulting coupled forward-backward system. Second, we extend the continuation method in coefficients to accommodate the two-layer coupling of our system, and prove the well-posedness of this system, yielding the existence and uniqueness of the equilibrium solution. A novel monotonicity condition on the cost coefficient is introduced, which generalizes the standard assumptions from SDE-driven MFGs to the FBSDE-driven setting. The diffusion coefficient is allowed to be control-dependent, and non-degeneracy is not required. To the best of our knowledge, this is the first well-posedness result for MFGs with FBSDE state dynamics.


## 精读解读（中文）
### 一、研究动机
标准均值场博弈通常以受控随机微分方程刻画个体状态，本文则将状态动态推广为由分布依赖的前向—后向随机微分方程系统驱动，以覆盖金融中默顿型最优控制、均值—方差组合选择和均值场风险最小化等需要前向—后向状态的应用。现有研究多讨论McKean–Vlasov型前向—后向随机微分方程的最优控制问题及最大值原理，而非博弈均衡，且缺少均衡解的适定性结果，因此本文旨在填补这一空白。

### 二、技术方案（Method）
先构造N人前向—后向随机微分博弈，其中每个玩家的状态由受控的分布依赖前向—后向随机微分方程给出，成本包含运行成本、终端成本和Y0项，玩家通过X的经验分布及(X,Y,Z)的联合经验分布相互作用；再取均值场极限，将博弈表述为固定点问题：给定联合分布流m及其边缘分布流μ，求解代表性玩家的前向—后向随机微分方程最优控制问题，并要求m等于最优控制下(X,Y,Z)的联合分布。随后引入相应伴随过程，建立必要且充分随机最大值原理，得到由状态前向—后向系统、伴随前向—后向系统、最优性条件和一致性条件组成的耦合系统。适定性证明采用适配两层耦合的系数延拓法，在状态系数关于(x,y,z,v)线性、成本凸性与正则性以及新的单调性条件下证明该耦合系统适定。

### 三、结果（Result）
本文建立了该类前向—后向状态动态均值场博弈的必要且充分随机最大值原理，并导出了相应耦合前向—后向系统；该系统包含两条前向随机微分方程、两条后向随机微分方程、最优性条件和一致性条件。通过将系数延拓法扩展至这种两层耦合结构，论文证明了耦合系统的适定性，从而得到均衡解(m,u)的存在性与唯一性。所提出的成本系数单调性条件将标准SDE驱动均值场博弈的假设推广至FBSDE驱动情形，且允许扩散系数依赖控制并无需非退化条件；据作者所知，这是前向—后向随机微分方程状态动态均值场博弈的首个适定性结果。

### 四、结论（Conclusion）
本文将均值场博弈的状态动态从经典受控SDE推广到分布依赖FBSDE，并系统建立了最大值原理与均衡解适定性理论，为FBSDE驱动的博弈问题提供了完整的理论框架。结果在控制依赖扩散、无退化要求等更一般条件下成立，拓展了现有均值场博弈适定性理论的适用范围。状态系数关于状态和控制的线性假设是当前证明的关键限制，作者指出可借助锥性质进一步放松，未来可沿此方向推广。

### 五、方法论与关键技术细节
模型输入包括完备滤波概率空间、n维布朗运动、初始随机变量ξ及初始分布μ；前向方程含依赖μ的b和σ，后向方程含终端g(X_T,μ_T)以及依赖(X,Y,Z,m_t,v)的生成元f，成本由∫h、终端Φ和φ(Y0)构成，一致性条件要求m_s为最优控制下(X,Y,Z)的联合分布。伴随过程由一条SDE和一条BSDE组成，因此最大值原理产生的耦合系统比标准均值场博弈更复杂，含两条SDE、两条BSDE、最优性条件和一致性条件。关键先验与约束为状态系数关于(x,y,z,v)线性但允许对分布非线性，成本满足凸性和正则性，h被分解为关于联合分布满足广义位移单调性的部分与关于状态和控制强凸的部分；扩散可无界且依赖控制，无需非退化。主要局限是状态系数线性假设尚未放松，且论文属于理论适定性研究，未给出数值实验或具体金融算例。
