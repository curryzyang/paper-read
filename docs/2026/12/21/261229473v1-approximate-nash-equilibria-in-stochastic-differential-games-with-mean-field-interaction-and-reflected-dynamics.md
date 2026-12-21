# Approximate Nash Equilibria in Stochastic Differential Games with Mean-Field Interaction and Reflected Dynamics

- 区域：精读区
- 排名：10
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Ayoub Laayoun, Badr Missaoui
- 机构：Mohammed VI Polytechnic University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29473v1) · [PDF](https://arxiv.org/pdf/2612.29473v1)

## TLDR
This paper constructs an approximate Nash equilibrium for finite \(N\)-player symmetric nonzero-sum stochastic differential games with mean-field interactions and reflected dynamics, assuming a Lipschitz continuous Markovian mean-field game equilibrium, and establishes the convergence rate \(\mathcal{O}\left(N^{-\min(1/4,1/d)}(\log N)^{\frac{1}{2}\mathbf{1}_{\{d=4\}}}\right)\).

## Abstract
We study a class of symmetric nonzero-sum stochastic differential games with reflected dynamics and mean-field interactions. The state process of each player is constrained to remain within a prescribed domain $D \subset \mathbb{R}^d$ by means of a reflection mechanism. Assuming the existence of a Lipschitz continuous Markovian mean field game equilibrium, we construct an approximate Nash equilibrium for the corresponding finite $N$-player game. Our analysis allows the drift and volatility coefficients to depend on both the control and the mean-field term in a multidimensional setting. Finally, we establish the convergence rate $$ \mathcal{O}\left( N^{-\min\left(\frac14,\frac1d\right)} (\log N)^{\mathbf{\frac{1}{2}}\mathbf{1}_{\{d=4\}}} \right) $$ for the approximation error of the associated Nash equilibrium.


## 精读解读（中文）
### 一、研究动机
本文研究一类带反射动态和平均场相互作用的对称非零和随机微分博弈。有限N玩家博弈因经验分布耦合和高维状态而难以直接求解纳什均衡，因此希望利用平均场博弈极限构造可计算的近似纳什均衡。与已有反射平均场工作相比，本文允许波动率同时依赖控制变量和平均场项，并在多维状态空间中处理问题。

### 二、技术方案（Method）
先建立代表代理的反射随机微分方程模型：状态被反射机制约束在区域D内，成本包含运行成本、边界反射项h·dK和终端成本，并用固定点条件μ_t=Law(X_t)定义平均场博弈解。假设存在Lipschitz连续的马尔可夫均衡策略α(t,x,μ)，再将该策略用于N玩家反射SDE系统，其中每个玩家通过经验测度μ_t^N=(1/N)Σδ_{X_t^{j,N}}相互作用。通过比较单个玩家偏离MFG策略前后的成本，结合反射SDE的稳定性估计、经验测度收敛和Lipschitz假设，证明该策略组合构成近似纳什均衡并给出误差阶。

### 三、结果（Result）
在系数关于状态、平均场测度的Wasserstein距离和控制变量满足Lipschitz条件及相应增长条件下，若平均场博弈存在Lipschitz连续马尔可夫均衡，则将其策略用于有限N玩家博弈可构造近似纳什均衡。近似误差满足O(N^{-min(1/4,1/d)}(log N)^{(1/2)1_{d=4}})，其中d为状态维数，N为玩家数。该结论将反射平均场博弈的近似均衡结果推广到波动率依赖平均场与控制且状态为多维的情形。

### 四、结论（Conclusion）
马尔可夫平均场博弈均衡可为相应有限N玩家对称非零和反射随机微分博弈提供近似纳什均衡，且其偏差随N增大按上述显式速率收敛。该结果说明平均场方法是处理带边界反射、平均场耦合和可控波动率的多维随机微分博弈的有效途径。

### 五、方法论与关键技术细节
关键假设包括控制集A紧、D为开凸集且具非空内部、反射方向由η给出、h为适应有限变差过程且具有二阶矩、初始分布λ属于P_{q'}(D̄)且q'>4、b和σ关于x、W2平均场距离及控制Lipschitz、f和g满足Lipschitz与二次增长条件。误差分析依赖经验测度到平均场测度的收敛、反射SDE的矩估计和单玩家偏离成本比较；收敛率在d≤4时为N^{-1/4}量级并在d=4出现(log N)^{1/2}因子，在d>4时退化为N^{-1/d}。局限性在于论文假设Lipschitz马尔可夫平均场均衡已存在而未证明其存在性，且结果针对对称非零和博弈与特定反射机制，收敛率未必最优。
