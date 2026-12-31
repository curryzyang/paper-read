# On the Finite-Time Analysis of Intrinsic Decentralized Riemannian Optimization

- 区域：精读区
- 排名：7
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Duc Toan Nguyen, César A. Uribe
- 机构：Rice University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47449v1) · [PDF](https://arxiv.org/pdf/2612.47449v1)

## TLDR
The paper provides a finite-time convergence analysis of intrinsic decentralized (stochastic) (sub)gradient optimization on bounded geodesically convex domains of Riemannian manifolds with two-sided curvature bounds, proving linear Fréchet-variance contraction, \(O(1/t)\) network disagreement, and \(O(T^{-1/2})\) convergence guarantees that recover Euclidean rates in the flat limit and are supported by experiments on decentralized Riemannian medians on \(SE(3)\) and PCA over the sphere.

## Abstract
We provide a finite-time analysis of the intrinsic decentralized (stochastic) (sub)gradient method for decentralized optimization on Riemannian manifolds. The analysis holds on geodesically convex domains of bounded diameter in manifolds with sectional curvature bounded above and below, a setting that includes positively curved spaces such as spheres, rotation groups, Grassmannians, and the Bures-Wasserstein manifold. We first prove that the exact Fréchet-mean consensus operator contracts the Fréchet variance linearly, with a factor that reduces to the Euclidean factor $σ_2(W)^2$ in the flat case. Building on this contraction, we establish $O(1/t)$ network disagreement and exact $O(T^{-1/2})$ guarantees for nonsmooth geodesically convex objectives and for smooth non-geodesically-convex objectives, with deterministic and stochastic oracles. In the flat limit, the bounds recover the rates and network dependence of Euclidean decentralized gradient descent, so curvature enters only through explicit geometric constants. Experiments on decentralized Riemannian medians on $SE(3)$ and decentralized PCA over the sphere support the theory.


## 精读解读（中文）
### 一、研究动机
在黎曼流形上进行去中心化优化时，现有的有限时间分析要么依赖外在嵌入与投影（这类分析得到的常数不是几何不变量，而且无法覆盖商流形与双曲空间），要么只限制在非正曲率的 Hadamard 流形上；但球面、SO(3)、Grassmann 流形与 Bures-Wasserstein 流形等常见应用都位于正曲率空间，而正曲率会使欧氏分析中最常用的求和平均、凸性比较和谱论证同时失效。本文因此要在有上下界截面曲率的有界直径测地凸区域上，为内蕴去中心化（随机）（次）梯度方法建立可显式看出曲率依赖关系的有限时间保证。

### 二、技术方案（Method）
论文研究一个内蕴去中心化优化框架：每个智能体维护候选解 x_i，对邻居的候选解按权重做加权 Fréchet 均值（WFM）精确共识，再沿指数映射执行局部（次）梯度步；局部目标只在自身数据上可用，目标函数形式为 f_i = E_xi[g_i(x, xi)] 或经验平均。技术核心是先证明：精确 WFM 共识算子会让 Fréchet 方差按一个线性因子收缩，而该因子在平坦情形下退化为 σ_2(W)^2；再利用这个收缩来界定网络不一致，并分别对非光滑测地凸目标和光滑非测地凸目标（随机 oracle 与确定性 oracle）建立收敛递推。所用几何假设是：流形的截面曲率有上下界，并且优化域是测地凸的、直径有界。

### 三、结果（Result）
论文得到 O(1/t) 的网络不一致（disagreement）速率，并在非光滑测地凸目标与光滑非测地凸目标下分别给出 O(T^{-1/2}) 的精确收敛保证，同时涵盖确定性 oracle 与随机 oracle。当流形退化为平坦欧氏空间时，这些界恰好恢复欧氏去中心化梯度下降的速率与网络谱依赖，因此曲率只通过显式几何常数进入界中。在 SE(3) 上的去中心化黎曼中位数与球面上的去中心化 PCA 实验中，数值结果支持上述理论。

### 四、结论（Conclusion）
本文为内蕴去中心化黎曼（随机）（次）梯度方法提供了首个覆盖正曲率流形、按几何常数显式衡量曲率影响的有限时间分析，说明正曲率并不会改变欧氏式收敛阶与网络依赖结构，只会改变常数项。该结果统一覆盖共识、非光滑测地凸（如黎曼中位数）与光滑非测地凸（如球面/Grassmann PCA、Bures-Wasserstein 重心）等应用场景。

### 五、方法论与关键技术细节
关键技巧在于：精确加权 Fréchet 均值满足一阶最优性条件（邻居点在新迭代点切空间中的加权对数之和为零），这相当于用黎曼关系替代了“x_i 是邻居点加权平均”的说法，并恰好消去一阶交叉项；而单步 Log-Exp 共识不会产生这种抵消。正曲率下 Sturm 方差不等式只以随直径趋近 π/(2√K_max) 而消失的亏损成立，因此所有依赖 d² 凸性的步骤都要改用定量的正曲率替代式，并且 Fréchet 均值可能不唯一。除此之外，还需要在切空间表示中双向控制曲率对两两距离造成的畸变。局限在于：每步都需求解局部 Fréchet 均值的精确共识（计算开销高，且在正曲率下可能不唯一），并要求有界曲率与有界直径；曲率常数的显式依赖性使界在接近共轭半径时变得保守。
