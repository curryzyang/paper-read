# Stability Classification of Multidimensional Discrete Systems with Commuting Matrices

- 区域：精读区
- 排名：5
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Alain Bourget, Tyler McMillen
- 机构：California State University, Fullerton
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37962v1) · [PDF](https://arxiv.org/pdf/2612.37962v1)

## TLDR
The paper provides a complete stability classification for multidimensional discrete systems with pairwise commuting coefficient matrices, characterized by the joint spectrum and joint generalized eigenspace structure: systems are asymptotically stable when the maximal torus spectral radius is below 1, unstable above 1, and at the critical threshold neutrally stable exactly when all critical joint blocks are semisimple, extending prior results to arbitrary finite dimensions.

## Abstract
We establish a complete stability classification for multidimensional discrete systems \[ x_α=\sum_{k=1}^m A_k x_{α-e_k} \] with pairwise commuting coefficient matrices, under uniformly bounded boundary data prescribed on the open coordinate faces and attractivity understood in the sense of Pringsheim convergence. The classification is expressed in terms of the joint spectrum and the structure of the corresponding joint generalized eigenspaces. We show that the system is asymptotically stable when the maximum $\ell^1$-norm of its joint characters is less than one, and unstable when this maximum exceeds one. At the critical threshold, the system is neutrally stable if and only if every critical joint block is semisimple; otherwise, it is unstable. The proof of instability in the nonsemisimple critical case combines a reduction to two-dimensional invariant subquotients with probabilistic estimates for negative multinomial distributions, including cases of cancellation among the nilpotent coefficients. Our results extend previous classifications for two-dimensional systems and simultaneously diagonalizable matrix families to arbitrary commuting families in any finite dimension.


## 精读解读（中文）
### 一、研究动机
多维离散系统（Fornasini–Marchesini 型递推）的稳定性不仅取决于系数矩阵，还依赖边界数据与收敛方式；已有结果主要覆盖二维情形或可同时对角化的矩阵族。本文希望在边界数据一致有界、按 Pringsheim 意义收敛的设定下，把完整稳定性分类推广到任意有限维、两两交换但不必可对角化的系数矩阵族。

### 二、技术方案（Method）
研究对象为 x_α=Σ_{k=1}^m A_k x_{α-e_k}，其中 A_k 两两交换，边界取各开坐标面上的有界数据。先用同时酉三角化定义联合谱与联合特征 a，并证明最大环面谱半径等于 max_a ||a||_1；再利用联合广义特征空间分解 C^n=⊕_a E_a，将每个块写成 A_k|_{E_a}=a_k I+N_k。对临界块，通过旋转归一化、约化到二维不变子商，并结合边界表示中的多项系数及负多项分布的概率估计分析增长；当零幂系数存在抵消时，改用二阶和四阶矩估计证明总绝对系数质量无界。

### 三、结果（Result）
分类结果为：当 ρ_T=max_a ||a||_1<1 时系统渐近稳定，当 ρ_T>1 时不稳定；在临界情形 ρ_T=1 下，系统中性稳定当且仅当每个临界联合块都是半单的，否则不稳定。特别地，单个环面铅笔临界特征值的半单性不足以保证 Lyapunov 稳定，必须考察联合广义特征空间结构。该结论同时覆盖任意维数与任意交换矩阵族，并推广了二维系统及可同时对角化矩阵族的已有分类。

### 四、结论（Conclusion）
论文给出了交换系数矩阵多维离散系统在一致有界边界数据和 Pringsheim 收敛意义下的完整稳定性判据，其核心由联合谱的 l1 范数和临界联合广义特征块是否半单决定。临界非半单情形即使出现零幂项抵消仍可判定为不稳定，从而证明无需任何系数矩阵可对角化即可完成分类。

### 五、方法论与关键技术细节
关键实现点包括：边界数据取 ℓ∞(H;C^n)，Lyapunov 稳定等价于解对所有 α 的一致有界性，吸引性等价于所有有界边界下按 Pringsheim 收敛；联合谱 a 由共同特征向量定义，临界条件为 ||a||_1=1；每个联合块上的 N_k 是两两交换的零幂算子，半单即所有 N_k=0。证明中的技术难点是任意维数下临界块的多个方向交互及零幂系数抵消，解决方式是二维不变子商约化配合负多项分布的一阶、二阶与四阶矩估计；结论依赖交换性和有限维设定，非交换矩阵族及更强边界/收敛条件不在本文覆盖范围内。
