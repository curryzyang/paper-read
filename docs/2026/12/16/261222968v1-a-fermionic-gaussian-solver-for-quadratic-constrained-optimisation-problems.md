# A Fermionic Gaussian Solver for Quadratic Constrained Optimisation Problems

- 区域：精读区
- 排名：10
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Utso Bhattacharya, Filip Marijanovic, Yi-Fan Qu, Lorenzo Fioroni, Vincenzo Savona, Manfred Sigrist, Eugene Demler
- 机构：ETH Zürich, IBM Research Europe – Zurich, École Polytechnique Fédérale de Lausanne (EPFL)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.22968v1) · [PDF](https://arxiv.org/pdf/2612.22968v1)

## TLDR
The paper introduces Constrained Fermionic Gaussian Annealing (C-FGA), a quantum-inspired solver that maps binary variables to fermionic occupations and linear inequalities to continuous slack variables, jointly optimizing them via a projected imaginary-time flow within a fermionic Gaussian ansatz with quadratically scaling parameters and achieving favorable quality–runtime trade-offs against Gurobi.

## Abstract
Quadratic constrained binary optimization (QCBO) is central to combinatorial decision-making, yet binary variables and feasibility constraints make such problems computationally hard. We introduce Constrained Fermionic Gaussian Annealing (C-FGA), which maps binary variables to fermionic occupations and linear inequalities to continuous slack variables. A hybrid projected imaginary-time flow jointly optimizes both within a fermionic Gaussian ansatz with the number of parameters scaling quadratically in system size. Benchmarked against Gurobi, C-FGA achieves favorable quality-runtime trade-offs.


## 精读解读（中文）
### 一、研究动机
二次约束二值优化（QCBO）在组合决策中非常核心，但二值变量与可行性约束使精确求解呈指数复杂度。现有量子启发式方法多面向无约束QUBO或采用惩罚项，且常受表达力—参数规模—计算开销难以兼顾的限制。本文希望利用费米子反对称结构在较低参数增长下编码非局域交换关联，并直接处理线性不等式约束。

### 二、技术方案（Method）
C-FGA将Ising变量Z_i映射为费米占据数n_i=(Z_i+1)/2，将线性不等式通过非负连续松弛变量x_α^2写成二次惩罚项，从而得到混合二值—连续能量函数。变分态限制为费米高斯态，用协方差矩阵Γ参数化，所有多点关联经Wick定理化为两点关联；退火从随机BdG混合哈密顿量h_m出发，按t_m从0到1线性插值到自洽问题哈密顿量h_p，并在每个t_m固定下联合演化投影虚时间流方程：Γ按耗散型BdG流更新，x_α按能量梯度流更新，收敛后进入下一退火步。流程还包括自适应步长、奇偶费米子宇称两个扇区独立演化并取低能者，最终对占据数取整重构自旋构型并经典评估能量。

### 三、结果（Result）
在随机生成、耦合按1/√L归一化的QCBO实例上，相对误差定义为(E_C-FGA−E_Gurobi)/|E_Gurobi|；单约束时中位误差随系统规模大致保持常数且低于约10%。多约束时中位误差从约5%量级起随约束数增加仅轻微退化，且对系统规模依赖较弱。运行时间上，Gurobi因超多项式缩放而出现超时，而C-FGA保持近似多项式缩放且对约束数依赖很小；采样多个随机BdG混合器可把获得5%以内解的概率按1−(1−p)^N提升，代表性实例中p约为3.60%。

### 四、结论（Conclusion）
C-FGA把QCBO/MBQP转化为费米高斯流形上的基态搜索，用二次规模参数和连续松弛变量联合处理二值目标与线性约束，在质量—运行时间权衡上相对Gurobi表现良好。该方法的主要价值在于以费米子高斯关联提供非局域关联表达，同时避免传统二进制松弛变量展开导致的辅助自由度膨胀。

### 五、方法论与关键技术细节
关键实现包括：Γ仅含O(L^2)独立参数；问题哈密顿量用λ_α惩罚约束，λ_α与J_ij同为1/√L尺度；退火调度为离散t_m序列，每步做投影虚时间弛豫并配自适应Δ_t_m；BdG混合器随机初始化后固定，所有基准实例复用同一混合器。局限性在于算法是启发式而非精确求解，结果依赖随机混合器、惩罚参数λ_α和退火调度，需在约束违反频率与目标误差间调参，且多约束与多次采样会增加成本；论文主要验证线性不等式约束与QCBO/MBQP设定。
