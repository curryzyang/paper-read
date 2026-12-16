# The convergence problem for ergodic mean field games

- 区域：精读区
- 排名：2
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Ludovic Tangpi, Kaiwen Zhang
- 机构：Princeton University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23040v1) · [PDF](https://arxiv.org/pdf/2612.23040v1)

## TLDR
This paper proves explicit convergence rates from open-loop Nash equilibria of large \(N\)-player ergodic games to mean field game equilibria in a displacement-monotone setting with drift, volatility control, and common noise, using an ergodic Pontryagin maximum principle, well-posed infinite-horizon McKean–Vlasov FBSDEs, and uniform-in-time propagation of chaos estimates, while also analyzing when convergence extends beyond the particular feedback equilibria obtained.

## Abstract
The convergence of Nash equilibria of large N-player games to mean field game equilibria has been extensively studied over the past decade, particularly for finite horizon games. For infinite horizon ergodic games, however, this convergence problem remains less well understood and is known to fail in general. In this paper, we address the question for open-loop equilibria in the displacement monotone setting and derive explicit convergence rates. Specifically, we study ergodic games with drift and volatility control, as well as common noise, without requiring time-homogeneous coefficients. Our approach is based on a version of the Pontryagin maximum principle adapted for ergodic control problems and the resulting infinite horizon McKean-Vlasov Forward Backward Stochastic Differential Equations (FBSDEs), for which we prove well-posedness. Solutions to these FBSDEs are shown to correspond to particular equilibria of feedback nature, for which we prove quantitative convergence using uniform in time propagation of chaos estimates. In contrast to the finite horizon setting, the particular equilibria found using FBSDEs need not be unique, and we analyze situations when the convergence result can be extended for general equilibria.


## 精读解读（中文）
### 一、研究动机
过去十年，大 N 人博弈的 Nash 均衡向平均场博弈均衡收敛的问题在有限时域情形已有较充分研究，但在无限时域遍历成本情形仍理解不足，且一般情形下该收敛性会失败；作者因此研究位移单调设定下开环均衡的收敛问题，并希望给出显式收敛速率。

### 二、技术方案（Method）
论文考虑带漂移控制、波动率控制和共同噪声的遍历 N 人博弈及相应平均场博弈，不要求系数时间齐次；在耗散性以及成本函数的平滑性、凸性和位移单调性等假设下，采用适用于遍历控制问题的 Pontryagin 极大值原理，导出无限时域 McKean-Vlasov 正倒向随机微分方程（FBSDE），证明其适定性并刻画对应的反馈型均衡，再借助对时间一致的传播混沌估计建立大 N 开环 Nash 均衡向平均场均衡的定量收敛。

### 三、结果（Result）
作者证明了所导出的无限时域 McKean-Vlasov FBSDE 的适定性，并证明其解对应于特定反馈型平均场均衡；利用一致于时间的传播混沌估计，对该类均衡得到显式收敛速率。与有限时域情形不同，由 FBSDE 找到的特定均衡未必唯一，论文进一步分析了在何种情形下收敛结果可推广到一般均衡，并讨论了遍历 Nash 均衡可能出现的不同收敛模式及收敛失败的可能。

### 四、结论（Conclusion）
在位移单调、凸性、平滑性和耗散性等条件下，即使系数不满足时间齐次性且存在共同噪声及漂移/波动率控制，仍可针对特定反馈型开环 Nash 均衡恢复大 N 博弈向遍历平均场均衡的定量收敛；但该均衡选择可能不唯一，因此一般均衡的收敛需要额外条件或情形分析。

### 五、方法论与关键技术细节
关键方法点是位移单调性条件，其中要求存在常数 C_L>0，使对任意平方可积随机变量 X、X′、控制 α、α′，成本关于状态和控制的导数差与对应差异的内积在期望下不小于 C_L E[||α−α′||^2]；结合成本对 (x,a) 的凸性、系数耗散性、增长/积分条件以及平滑性，保证遍历成本有定义并支持 FBSDE 分析。技术流程包括遍历 Pontryagin 极大值原理、无限时域 McKean-Vlasov FBSDE 的适定性、反馈均衡对应关系以及均匀于时间的传播混沌估计；主要局限在于 FBSDE 给出的特定均衡未必唯一，且向一般开环均衡的扩展并非自动成立。
