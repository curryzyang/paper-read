# Optimal Accuracy Dependence for Markovian Fixed-Point Computation in Banach Spaces

- 区域：精读区
- 排名：9
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Dhruv Sarkar, Vaneet Aggarwal
- 机构：Purdue University, Massachusetts Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15538v1) · [PDF](https://arxiv.org/pdf/2612.15538v1)

## TLDR
For approximate fixed-point computation of a non-expansive operator on a Banach space observed through a finite-state Markov chain, the paper proposes a two-phase method—estimating the stationary law, reconstructing the empirical operator, and applying a Tikhonov-regularized recursion—that achieves the optimal \(\widetilde O(\varepsilon^{-2})\) transition complexity, matching lower bounds.

## Abstract
We study approximate fixed-point computation for a non-expansive operator on an arbitrary Banach space from one continuing finite-state Markov chain. In the exact-state oracle model, the mean operator is the stationary mixture $Tx=\sum_sπ(s)H(x,s)$, and observing state $s$ allows exact evaluation of the deterministic component map $H(\cdot,s)$ at chosen query points. We propose a two-phase method that estimates the stationary law, reconstructs the empirical operator through support-cover blocks, and runs a Tikhonov-regularized recursion whose successive displacements contract in the original norm. The method attains $\widetilde O(\eps^{-2})$ transition complexity in expectation and with high probability, including in nonsmooth sup and block-sup geometries. Matching $Ω(\eps^{-2})$ lower bounds hold for arbitrary adaptive randomized algorithms, both for target-$\eps$ expected residual and at any fixed failure probability $\del<3/8$. Thus the optimal accuracy exponent is $2$ for finite observable state spaces with exact conditional component maps.


## 精读解读（中文）
### 一、研究动机
研究在一条持续有限状态马尔可夫链观察下，任意 Banach 空间中非扩张算子的近似不动点计算，目标是在原范数下使残差不超过 ε。已有最接近的 Markovian PAGE-Halborn 类方法在一般有限维 Banach 几何（包括非光滑 sup 与 block-sup）只给出 Õ(ε^-3) 转移复杂度，因此核心问题是三次幂是否是非光滑 Banach 几何中不可避免的代价，还是持续维护随机算子估计造成的伪影。

### 二、技术方案（Method）
方法采用两阶段方案：先用初始轨迹段估计平稳分布 q，形成经验算子 T_q x = Σ_s q(s)H(x,s)；再通过 support-cover 块推进同一条链，使经验支撑中每个状态在检查点被观察到，从而精确评估有限和 T_q。随后运行带锚点 x0 的 Tikhonov 正则递归 G_q(x)=(T_q x+λx0)/(1+λ)，并利用标量 Poisson 方程控制经验平稳律、加权 Cauchy-Schwarz 将标量误差转化为逐点与差分扰动，在 Lχ_π(q,π)<λ 时使相邻位移在原范数下收缩。

### 三、结果（Result）
该两阶段方法在期望和高概率下均达到 Õ(ε^-2) 转移复杂度，覆盖非光滑 sup 与 block-sup 几何；对任意自适应随机算法，在目标 ε 期望残差和任意固定失败概率 δ<3/8 下均证明匹配的 Ω(ε^-2) 下界。因此，在有限可观察状态空间且条件分量映射可精确评估的模型中，最优精度指数为 2，相较最接近的一般 Banach Markovian 保证将主导指数从 3 改进到 2。

### 四、结论（Conclusion）
三次幂并非该有限状态精确状态 oracle 模型的内在限制，而是持续传播向量值随机算子误差所导致的次优结果。论文通过将统计估计与 Banach 几何递归分离，先学习平稳混合权重再确定性求解经验算子，从而在保持单条持续轨迹的同时获得阶数最优的 ε^-2 依赖。

### 五、方法论与关键技术细节
关键假设包括非扩张均值算子且有不动点、锚点到某不动点距离 R、有限不可约非周期外生马尔可夫链满足几何混合参数 C_mix、ρ 与最小平稳质量 π_min；信息模型允许同状态多点查询并精确评估 H(·,s)。误差控制使用加权卡方距离 χ_π(q,π)、标量 Poisson 集中和 Tikhonov 参数 λ 超过 Lχ_π(q,π)，复杂度还依赖状态数上界 m、Poisson 常数 U、覆盖检查点间距 t_cov 与支撑存储。局限性在于结论依赖有限可观察状态、条件分量精确可评估以及实例相关混合常数和最小平稳概率，support-cover 的存储与状态空间依赖仍是额外代价。
