# Convergence rates for path-dependent mean field control: from discrete to continuous time

- 区域：精读区
- 排名：2
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Mathieu Laurière, Mehdi Talbi
- 机构：NYU Shanghai, Université Paris-Cité
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27279v1) · [PDF](https://arxiv.org/pdf/2612.27279v1)

## TLDR
The paper establishes quantitative finite-population convergence rates for discrete-time mean field control on unbounded spaces with common noise and joint state-control interactions, proves sharpness through a path-dependent example, and extends these estimates to continuous-time path-dependent McKean–Vlasov control with possibly degenerate diffusion, obtaining a logarithmic convergence rate.

## Abstract
We establish quantitative convergence rates for finite-population approximations of mean field control problems. We first consider finite-horizon discrete-time problems on an unbounded state space, allowing for common noise and interactions through the joint empirical distribution of states and controls. Under Lipschitz regularity of the mean field value functions and uniform second-moment estimates, we derive explicit error bounds for the $N$-particle value functions. We also construct a path-dependent example with an explicit optimal feedback, showing that the dependence of the convergence exponent on the number of time steps is sharp. Finally, combining these estimates with a uniform time-discretisation argument, we establish a logarithmic convergence rate for continuous-time path-dependent McKean--Vlasov control problems with uncontrolled and possibly degenerate diffusion. Numerical experiments illustrate the dependence of the discrete-time rate on path dimension and the effect of common noise in a controlled Markovian model.


## 精读解读（中文）
### 一、研究动机
平均场控制用代表性受控过程的分布替代大规模合作智能体系统的经验分布，但已有结果多为定性收敛或依赖强正则性，缺少在无界状态空间、共同噪声、状态—控制联合分布相互作用以及路径依赖情形下的显式有限总体误差率。本文旨在给出从离散时间到连续时间路径依赖平均场控制的定量收敛率。

### 二、技术方案（Method）
对有限期离散时间问题，在状态空间无界、允许共同噪声且相互作用依赖状态—控制联合经验分布时，比较有限粒子与平均场的一步 Bellman 优化：利用配置中粒子位置互异时任意动作向量可由可测个体反馈实现，并条件于当前配置与共同噪声增量后粒子后续位置独立但非同分布，从而把 Fournier–Guillin 经验 Wasserstein 估计推广到独立非同分布变量，迭代比较获得价值函数误差。路径依赖情形对停止过程应用同一比较，并在离散轨迹上使用上确界范数及 Fournier 的显式界控制维数增长，得到与时间步数无关的常数；连续时间情形先对粒子与平均场问题同时做均匀网格 Euler 时间离散，证明离散问题中开环控制与适当随机化反馈价值相同并给出关于网格一致的 h^{1/4} 误差，再与固定 p 的粒子误差合并并选取网格数 p 随 N 变化。

### 三、结果（Result）
马尔可夫离散时间情形在一阶条件转移律绝对连续等假设下得到 |V_0^N−V_0(μ_x^N)| ≤ C(1+m_2^N(x)) p R_{N,d}，其中 R_{N,d} 在 d=1 为 N^{-1/2}(log(1+N))^{1/2}、d=2 为 N^{-1/2}(log(1+N))^{3/2}、d≥3 为 N^{-1/d}；路径依赖离散时间情形的界为 C(1+m_2^N(ω)) p N^{-1/[d(p+1)]}。显式标量路径依赖例子对中点初始配置给出 N^{-1/(p+1)} 的价值差，且当 d=1 时与上述指数一致，说明收敛指数对时间步数的依赖是尖锐的；连续时间无共同噪声且扩散不可控、可能退化时，误差界为 C(1+m_2^N(x))(h^{1/4}+pN^{-1/[d(p+1)]})，取 h=T/p、p 约为 log N/loglog N 可得 C(1+m_2^N(x))(loglog N/log N)^{1/4}。

### 四、结论（Conclusion）
本文建立了覆盖离散与连续时间、马尔可夫与路径依赖设置的平均场控制有限总体定量收敛率，在仅假设平均场价值函数 Wasserstein-Lipschitz、粒子价值连续和统一二阶矩估计等较弱正则条件下避免了对价值函数可微性、半凹性或最优反馈正则性的要求。连续时间的对数率反映了离散路径空间维数随 N 增长，但作者不声称该对数率是尖锐的；数值实验展示了离散时间率对路径维数的依赖以及共同噪声在受控马尔可夫模型中的作用。

### 五、方法论与关键技术细节
关键假设包括平均场价值函数的 Wasserstein-Lipschitz 正则性、粒子价值连续性、统一二阶矩估计，以及马尔可夫版本中一步条件转移律的绝对连续性；常数在正则性和矩常数关于 p 一致时可独立于 N 和 p。误差中的 p 因子来自逐步 Bellman 比较，路径依赖情形因路径维数 d(p+1) 增长而出现指数 1/[d(p+1)]，需采用上确界范数与显式经验测度界来保证常数对 p 一致。连续时间结果要求无共同噪声、漂移受控而扩散不可控且可退化，并采用路径 L² 范数下的 Lipschitz 条件和可达漂移—奖励对的闭凸性；时间离散误差为 h^{1/4} 且关于 N 一致。局限性在于连续时间路径依赖界仅为对数率且未证明尖锐，连续时间共同噪声与更一般受控扩散未纳入该显式率框架。
