# Scalable Lyapunov Analysis via Continuous-Time Riccati Equations

- 区域：精读区
- 排名：2
- 匹配度：5.1/10
- 来源：arxiv
- 作者：Tristan Shah, Stas Tiomkin
- 机构：Texas Tech University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25154v1) · [PDF](https://arxiv.org/pdf/2612.25154v1)

## TLDR
This paper introduces a continuous-time Riccati-equation formulation that directly computes the sums of positive and negative Lyapunov exponents without tracking or repeatedly orthonormalizing a tangent frame, achieving O(1) sequential complexity per step and stable, scalable long-horizon analysis for high-dimensional dynamical systems.

## Abstract
Lyapunov exponents characterize the expansion and contraction of perturbations in dynamical systems, with fundamental implications for stability, prediction, estimation, and control. Existing continuous-time methods require maintaining an orthonormal tangent frame through repeated orthogonalization, projection, or specialized integration. We introduce a Riccati-based formulation that directly computes aggregate expansion and contraction rates without tracking such a frame. We prove that coupled Riccati and log-determinant dynamics recover the sums of positive and negative Lyapunov exponents, $Λ^+$ and $Λ^-$. The method reduces sequential complexity from $O(n)$ to $O(1)$, requires no prior knowledge of the number of positive exponents, and uses standard ODE solvers without orthonormalization or projection. Experiments demonstrate substantially improved scaling and stable long-horizon estimation, whereas unprojected continuous QR suffers from manifold drift and increasing error. These results open the door to scalable Lyapunov analysis of high-dimensional dynamical systems for control, estimation, and learning.


## 精读解读（中文）
### 一、研究动机
Lyapunov 指数刻画动力系统中扰动的扩张与收缩，其中正指数之和 Λ⁺ 是混沌、信息产生率、控制所需信道容量及估计不确定性的关键指标。现有连续时间方法需要沿轨迹传播正交切空间标架，并通过反复正交化、投影或特殊积分维持正交性，且在估计 Λ⁺ 或 Λ⁻ 时通常需要传播完整的 n 维标架或预先知道不稳定/稳定子空间维数。正交化在标架列之间本质上是顺序操作，限制了并行性；连续 QR 若不投影还会偏离 Stiefel 流形并导致误差增长。因此作者希望直接计算聚合扩张/收缩率，避免跟踪正交标架，并实现可扩展的高维分析。

### 二、技术方案（Method）
作者从连续时间前向 Lyapunov 方程 Σ̇ = W + JΣ + ΣJᵀ 出发，引入信息矩阵 S = Σ⁻¹ 和对数行列式 h = ln det Σ，推导出耦合 Riccati 型 ODE：ḣ = tr(SW) + 2tr(J)，Ṡ = −SWS − SJ − JᵀS。为避免 S 因数值误差离开半正定锥，进一步采用平方根形式 S = BBᵀ，得到 ḣ = tr(BᵀWB) + 2tr(J)，Ḃ = −(½BBᵀW + Jᵀ)B；实际使用时将该 ODE 与原始系统 ẋ = f(x) 一起用标准 ODE 求解器积分，取 W = I、B(0) = I 和 h(0) = 0，无需正交化、投影、矩阵求逆或行列式计算。

### 三、结果（Result）
作者证明在 W 一致正定有界、J 有界且 Σ(0) 正定的条件下，该耦合动力学的解满足 lim_{t→∞} h(t)/(2t) = Λ⁺，并进一步给出谱分裂：h(t)/(2t) 趋于 Λ − Λ⁻，从而同时得到正、负 Lyapunov 指数之和。该连续 Riccati 方法每步仅需 O(1) 顺序操作、总复杂度 O(n³)，无需预先知道正指数个数，且平方根形式在没有投影时仍保持半正定；实验报告了显著改善的扩展性和稳定的长时程估计，而未投影的连续 QR 会出现流形漂移和误差增长。

### 四、结论（Conclusion）
论文提出了一种基于连续时间 Riccati 方程的 Lyapunov 分析框架，可直接输出 Λ⁺ 与 Λ⁻ 这两个聚合量，而无需跟踪正交切空间标架或预先指定不稳定/稳定子空间维数。该方法以标准 ODE 求解器即可稳定积分，具有 O(1) 顺序复杂度和良好的维度扩展性，为高维动力系统在控制、估计和学习中的可扩展 Lyapunov 分析提供了新途径。

### 五、方法论与关键技术细节
关键实现要点包括：噪声矩阵 W 需一致正定且有界，Jacobian J 沿轨迹有界；平方根因子 B 的演化保证 S = BBᵀ 始终半正定；证明通过将连续方程离散为时间 τ 的流映射并复用离散 Lyapunov 对数行列式极限完成，同时用 Liouville 公式将 tr(J) 项识别为总指数和 Λ，从而得到 Λ⁻。复杂度优势来自右端只含矩阵乘法和迹，避免了 QR、矩阵求逆和行列式，且每步顺序操作为 O(1) 而非 O(n)。局限在于方法返回的是指数的聚合和而非单个指数谱，依赖 W 的假设和有界性条件，并需要沿真实轨迹积分 Jacobian；实验中使用 W = I、B(0) = I，未在摘要中给出具体数值指标。
