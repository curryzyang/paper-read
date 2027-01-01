# Time-Consistent Moment Certificates for Chance-Constrained Stopping

- 区域：精读区
- 排名：7
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Doyoung Heo, SooJean Han
- 机构：KAIST
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49261v1) · [PDF](https://arxiv.org/pdf/2612.49261v1)

## TLDR
This paper develops a distribution-free, time-consistent certification framework for chance-constrained stopping in finite MDPs by exactly computing the first two moments of the hitting cost via linear systems and using Cantelli’s inequality to certify the budget constraint from only mean and standard deviation, achieving competitive safe utility with reduced cost variability compared to sampling-based VaR/CVaR baselines.

## Abstract
We study finite Markov decision processes with binary continue/stop actions under a probabilistic budget constraint on the cumulative cost before stopping. To avoid intractable distributional analysis, we develop a tractable, distribution-free certification framework based on exact computation of the first two moments of the hitting cost via linear systems on non-target states. Using Cantelli's inequality, we obtain a simple sufficient condition that certifies the chance constraint using only the mean and standard deviation, and which can be re-evaluated online with the remaining budget. We also establish structural properties ensuring well-posedness and monotone stopping geometry. Experiments on an energy-constrained stochastic navigation benchmark demonstrate a stability-performance tradeoff: compared to sampling-based VaR/CVaR baselines, the proposed method achieves competitive safe utility while significantly reducing cost variability.


## 精读解读（中文）
### 一、研究动机
在有限MDP的继续/停止决策中，累计成本约束本质上是概率预算约束，仅控制期望成本不足以保证安全，而完整成本分布通常难以处理。本文希望在不对成本分布做显式建模或采样的前提下，为机会约束停止策略提供可 tractable、分布无关的认证框架。

### 二、技术方案（Method）
将确定性马尔可夫停止策略约化为目标集停止策略，在非目标状态上利用限制继续转移矩阵构建线性系统，先精确求解命中成本均值，再求解二阶矩并得到方差；随后用Cantelli不等式得到充分条件 μ(x0;T)+κα σ(x0;T)≤B，其中 κα=sqrt(α/(1−α))。离线对候选目标集计算矩并筛选满足认证条件的集合，在线在状态 xt 和剩余预算 βt=B−C0:t 下重新评估同一条件，满足则继续、否则停止；同时通过几乎必然终止假设保证谱半径小于1和矩方程唯一解，并分析停止区域的单调结构。

### 三、结果（Result）
在能量约束随机导航基准上，所提方法呈现稳定性—性能权衡：与基于采样的VaR/CVaR基线相比，能够在获得有竞争力的安全效用的同时显著降低累计成本变异性。论文还给出结构性质，说明在合理的单调停止优势假设下停止几何具有单调性，并保证矩方程适定。

### 四、结论（Conclusion）
概率预算约束下的停止问题可以通过命中成本前两阶矩和Cantelli不等式进行分布无关认证，且该认证可随剩余预算在线递归复核。该方法避免分布估计与采样，提供了可解释且计算上更稳定的停止策略设计路径，但认证条件是充分条件，可能偏保守。

### 五、方法论与关键技术细节
关键实现依赖非目标状态上的两个线性系统 (I−P_T)μ=c̄ 与 (I−P_T)m2=b(μ)，无需状态增广或离散化；风险水平通过 κα=sqrt(α/(1−α)) 进入安全裕度。理论保证需要几乎必然终止和有限二阶矩假设，并由此推出 ρ(P_T)<1；在线认证每步只需用当前状态和剩余预算重新计算 μ+κασ。局限性包括Cantelli界仅使用矩信息因而保守、目标集停止策略限制、确定性马尔可夫策略设定，以及实验对比未给出具体数值指标而主要是定性和基准层面的稳定性—性能结论。
