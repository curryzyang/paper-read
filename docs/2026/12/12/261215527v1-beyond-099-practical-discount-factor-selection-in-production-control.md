# Beyond 0.99: Practical Discount Factor Selection in Production Control

- 区域：精读区
- 排名：8
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Tobias Bosse, Darius Kiabi, Christophe Senger, Andrej Gisbrecht
- 机构：Robert Bosch GmbH, Karlsruhe Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15527v1) · [PDF](https://arxiv.org/pdf/2612.15527v1)

## TLDR
The paper proposes a guided discount-factor search combined with policy iteration for reentrant-flow production control, linking it to Blackwell-optimality theory and evaluating policies by steady-state throughput to balance accuracy and runtime near γ = 1.

## Abstract
In discounted Markov Decision Processes, selecting the discount factor is a practical bottleneck when the objective is steady-state production performance. Exact threshold results show that sufficiently large discount factors yield average- and Blackwell-optimal policies, but these results do not provide an operational selection rule for industrial models with large state spaces. This paper addresses that gap for a reentrant-flow production control problem. We combine policy iteration with a guided search over the discount factor and evaluate each resulting policy by steady-state throughput. We connect this search strategy to Blackwell-optimality theory and show the runtime-accuracy trade-off near a discount factor of one.


## 精读解读（中文）
### 一、研究动机
在折扣马尔可夫决策过程中，当目标是稳态生产性能时，折扣因子的选择是一个实际瓶颈。精确阈值理论表明足够大的折扣因子可得到平均最优和Blackwell最优策略，但没有为状态空间很大的工业模型提供可操作的选取规则。常规取γ=0.99可能使稳态吞吐低于可达水平，而把γ推到接近1又会显著增加策略迭代成本，因此需要兼顾稳态性能与计算代价的折扣因子选择方法。

### 二、技术方案（Method）
论文研究两机器再入流生产系统M1→M2→M1，含有限缓冲区B1和B2、离散时间、确定性加工时长1、2、1，以及几何故障与修复过程，MTTF=100步、MTTR=10步，对应每步故障概率0.01和修复概率0.1；状态为(b1,b2,α1,α2,ip)，N=12时得到1252个可行状态，交付奖励为1、否则为0，稳态吞吐按TP(π)=Σ_s μ^π(s)w(s)计算。基线是对预设折扣因子网格逐点运行折扣策略迭代，记录折扣最优策略π_γ、其稳态吞吐TP(π_γ)和运行时间。引导搜索从γ=0.99向1推进，采用热启动策略迭代：在新网格点先用前一γ的最优策略初始化，执行一次策略评估和一次贪心改进以低成本检测策略是否变化；若策略变化则运行热启动策略迭代、计算TP并更新膝点统计，否则跳过该点。膝点定义为TP(π_γ)对γ二阶导数最负的网格点，即以每单位γ增加的边际吞吐下降最剧烈处；当后续P个网格点的二阶导数不再更负时停止并返回目前最优策略。为验证该方法，论文还在[0.99,1)上用二分法估计Blackwell折扣因子：对每个测试γ计算折扣最优策略和吞吐差距ΔTP(γ)=TP(π*)-TP(π_γ)，若ΔTP(γ)=0则判为位于Blackwell侧，二分直至区间宽度不超过10^-12，取最终右端点为γ_BW*估计。

### 三、结果（Result）
实验显示稳态吞吐TP(π_γ)随γ总体单调不降：较低γ处出现较大台阶式提升，随后进入改善很小或没有改善的平台段，再逐渐逼近最佳观测值；靠近γ=1时进入Blackwell最优区域，进一步提高γ不再改善稳态吞吐。策略转移点表明折扣最优策略随γ接近1而改变，且较大改进倾向于出现在较低γ处，高γ处增益通常更小。热启动降低了策略迭代计算成本，引导搜索通过膝点停止规则在不必扫完整网格的情况下找到兼顾吞吐与运行时的折扣因子，并与二分估计的Blackwell阈值及达到指定最优性差距目标的折扣因子进行对比。

### 四、结论（Conclusion）
论文把Blackwell最优性理论应用到生产控制MDP，表明折扣优化与稳态吞吐之间的联系在有限生产MDP中可利用，γ=0.99并非普遍足够，接近1的Blackwell阈值又可能计算代价过高。提出的引导搜索以热启动策略迭代、膝点检测和耐心停止规则在实际运行时间与稳态性能之间取得平衡，可作为生产MDP中折扣因子选择的实用启发式。该方法依赖吞吐随γ单调增加这一经验规律，且不提供最坏情况下的最优性差距保证，因此适合作为可复现的工程选择规则而非精确阈值替代。

### 五、方法论与关键技术细节
关键实现包括有限MDP建模、稀疏转移矩阵与稀疏线性求解稳态分布、二元交付奖励、用策略迭代求折扣最优策略并把优化目标与评估指标分离；引导搜索使用从γ=0.99向1的预定义网格、前一γ策略热启动、单步策略评估加贪心改进检测平坦区、二阶导数膝点与耐心参数P停止；Blackwell阈值验证用[0.99,1)二分，吞吐差距ΔTP=0判据，终止容差10^-12。复杂度约束来自策略迭代随1/(1-γ)增长（至多模型规模因子），因此大γ成本高；方法局限是膝点停止为启发式、无最优性差距最坏保证、单调性并非所有有限MDP成立，且结果依赖所研究生产模型结构与参数。实验环境为16核Intel Core Ultra 7 165H、32 GB RAM、Python 3.13、NumPy和SciPy。
