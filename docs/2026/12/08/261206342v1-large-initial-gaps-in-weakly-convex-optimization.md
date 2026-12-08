# Large Initial Gaps in Weakly Convex Optimization

- 区域：精读区
- 排名：9
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Kang Liu, Quanen Wu
- 机构：A*STAR, Xi'an Jiaotong University, The Hong Kong Polytechnic University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06342v1) · [PDF](https://arxiv.org/pdf/2612.06342v1)

## TLDR
This paper shows that in nonsmooth weakly convex optimization the query complexity must grow linearly with the initial objective gap in high dimensions—even for randomized parallel algorithms—whereas in fixed dimensions a deterministic function-value algorithm achieves only polylogarithmic gap dependence, clarifying the role of dimension in whether this linear dependence is unavoidable.

## Abstract
We study how the initial objective gap affects the query complexity of finding approximate stationary points of nonsmooth weakly convex functions. The gap is the difference between the initial function value and the global infimum, and stationarity is measured by the gradient of the Moreau envelope. Over an explicit range of initial gaps, we establish a high-dimensional round lower bound matching the standard subgradient upper bound. At fixed regularity parameters and target accuracy, this bound grows linearly with the gap, even for randomized algorithms making multiple simultaneous queries per round. In fixed dimensions, we construct a deterministic algorithm using only function values whose query complexity depends polylogarithmically on the gap. These results clarify the role of dimension in determining whether linear dependence on the initial objective gap is unavoidable.


## 精读解读（中文）
### 一、研究动机
论文关注非光滑弱凸优化中初始目标间隙Δ（初始函数值与全局下确界之差）如何影响寻找近似稳定点的查询复杂度。已有工作只覆盖较小Δ或高维随机并行情形，本文追问线性依赖Δ的查询下界能延伸到多大范围，以及固定维度下能否用函数值搜索突破该线性依赖。

### 二、技术方案（Method）
在函数类F_d(G,ρ,Δ)上，以Moreau包络梯度范数≤ε为稳定判据，oracle每次返回精确函数值与整个次微分，并允许每轮至多P个并行查询。高维下界通过构造K个基函数副本并加入嵌套连接项H_i与负坐标惩罚π得到硬函数F_K，利用基函数的精确坐标局部性和次梯度范数下界控制各分支，证明任意随机并行算法的轮复杂度下界。固定维上界则设计确定性函数值算法：收缩搜索盒，并用边界函数值条件在终止时认证Moreau包络平稳性。

### 三、结果（Result）
在高维且G²/ρ≤Δ≤(G²/ρ)exp(c₁G²/ε²)的显式间隙范围内，任意有限并行预算P下的最优轮复杂度为Θ(ρG²Δ/ε⁴)，与标准次梯度上界匹配，即使随机算法每轮并行多次查询也无法消除对Δ的线性依赖。对每个固定维度d≥2和0<ε<G，构造的仅函数值确定性算法总查询复杂度为O_d((G/ε)^{d−1}[1+log(1+ρΔ/ε²)]^d)，对初始间隙仅呈多对数依赖。

### 四、结论（Conclusion）
初始目标间隙对查询复杂度的线性依赖在高维弱凸优化中在指数级间隙范围内不可避免，但在固定维度下可通过函数值空间搜索打破，达到对Δ的多对数复杂度。因此维度是决定“大初始间隙是否必然导致线性代价”的关键因素。

### 五、方法论与关键技术细节
硬实例由N≥120、m=⌊N/12⌋、a=1/(8N²)的基函数h组成，h为3/4弱凸、Lipschitz常数小于1/2，且在h>-R₀时任意次梯度范数至少1/(4√N)，并满足精确坐标局部性；组合F_K为4/5弱凸、Lipschitz常数小于7/8，初始间隙为K−1+R₀+h₀。连接项使用χ(t)及超参γ=1/8、κ=1/20、b=5/32，惩罚π在坐标低于−2a时提供1/4次梯度范数；高维下界隐藏常数可依赖成功概率p，需足够大维度并有显式维数界，固定维算法隐藏常数依赖d且复杂度仍随(G/ε)^{d−1}指数增长。局限包括下界主要针对高维、上界针对固定维且仅用函数值，以及结果为理论复杂度而非实验验证。
