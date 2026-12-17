# Optimal Dirichlet Boundary Control for 2D Stochastic Navier--Stokes Flows

- 区域：精读区
- 排名：1
- 匹配度：5.8/10
- 来源：arxiv
- 作者：Nguyen Duc Phuong, Erkan Nane, Suleyman Ulusoy
- 机构：American University of Ras Al Khaimah, Auburn University, Industrial University of Ho Chi Minh City
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25192v1) · [PDF](https://arxiv.org/pdf/2612.25192v1)

## TLDR
This paper develops a rigorous first-order optimality framework for Dirichlet boundary control of 2D stochastic incompressible Navier–Stokes flows with multiplicative noise, establishing optimal-control existence, one-sided Gâteaux differentiability through a solenoidal Stokes lifting, and adjoint-based duality and boundary-traction optimality conditions under explicit integrability and decay assumptions.

## Abstract
We study an optimal Dirichlet boundary control problem for the two dimensional stochastic incompressible Navier--Stokes equations on a bounded domain. The control prescribes the boundary velocity and the dynamics are driven by multiplicative noise. A solenoidal Stokes lifting gives a homogeneous variational formulation, energy bounds and weighted stability estimates. For a quadratic velocity tracking cost, we prove existence of an optimal control on a nonempty compact convex admissible class with box and flux constraints. Under an additional decay condition on the diffusion and bounded data path norms, we establish exponential integrability, the linearized stochastic Oseen equation and one-sided Gâteaux differentiability of the control to state map. A backward adjoint problem yields a variational duality identity and first-order necessary conditions. Under an additional exponential moment condition we prove strong adjoint regularity and represent the boundary derivative by the negative adjoint traction. We obtain a projection onto the full admissible set; reduction to pointwise box formulas requires a flux multiplier and additional feasibility.


## 精读解读（中文）
### 一、研究动机
在二维有界区域上，随机不可压缩 Navier–Stokes 流的可用执行器常位于壁面，因而通过 Dirichlet 边界速度实施控制具有直接的工程与数学意义。已有随机边界控制研究多关注 Navier 型边界律；将控制改为非齐次 Dirichlet 速度迹会改变函数空间、提升方式和边界导数表达，并且乘积噪声与不可压缩约束的耦合使稳定性、线性化和伴随分析更加困难。本文旨在为这类问题建立完整的一阶最优性系统，包括存在性、灵敏度、对偶恒等式与必要条件。

### 二、技术方案（Method）
在有界 C² 区域上考虑由柱状 Wiener 过程驱动、噪声系数 G(t,y) 具 Lipschitz 与线性增长条件的随机 Navier–Stokes 方程，控制 g 为满足法向通量相容条件的 Dirichlet 边界速度，并在具有盒约束、通量约束、紧凸性和路径范数一致有界性的渐进可测容许类上最小化二次速度跟踪加边界正则化代价。核心步骤是先构造无散 Stokes Dirichlet 提升，将非齐次边界问题化为齐次变分方程并证明加权稳定性；利用容许类紧性以直接法得到最优控制存在性，再在噪声衰减与数据路径范数有界假设下建立指数可积性、线性化随机 Oseen 方程及控制到状态映射的单边 Gâteaux 可微性。随后建立后向伴随问题，证明变分对偶恒等式并推出一阶必要条件；在额外的指数矩和噪声强度限制下证明强伴随正则性，将边界导数表示为负伴随牵引力，并给出到完整容许集的投影。

### 三、结果（Result）
作者证明在非空紧凸容许类上存在最优 Dirichlet 边界控制，并得到加权稳定性、指数能量可积性和控制到状态映射的单边 Gâteaux 可微性。在线性化随机 Oseen 方程与后向伴随问题框架下，建立了控制变量与伴随变量之间的变分对偶恒等式及一阶必要条件；在额外指数矩条件与充分的噪声强度约束下，边界梯度可由负伴随牵引力表示。最优性条件可写成到完整容许集的投影，但若要化为逐点盒公式，还必须引入通量乘子并满足额外可行性。

### 四、结论（Conclusion）
本文建立了一个较完整的二维随机不可压缩 Navier–Stokes 方程 Dirichlet 边界控制的一阶最优性框架，涵盖适定性、最优控制存在性、线性化与灵敏度、伴随对偶和必要条件。其结论强调非齐次边界迹、不可压缩通量约束和乘积噪声的相互作用：伴随牵引力给出边界导数，但通量约束使最优性投影不能简单化为逐点盒投影。该框架为后续数值求解与随机边界控制算法设计提供了理论依据。

### 五、方法论与关键技术细节
问题设定在二维有界连通 C² 区域，黏度 ν>0，时间区间 (0,T)，噪声为柱状 Wiener 过程且 G 定义于完整速度空间 L²(O)² 并满足 Lipschitz 与线性增长；非齐次 Dirichlet 数据需满足法向迹相容条件。分析使用无散空间 H、V、Stokes 算子及特征函数投影，并通过无散 Dirichlet 提升处理非齐次边界，代价函数允许法向与切向控制采用不同正权重。关键工具包括二维 Ladyzhenskaya 插值、三线性项估计、Itô 公式、BDG/Doob 不等式、Gronwall 引理及路径范数界；可微性、伴随正则性和牵引力表示依赖额外噪声衰减、指数矩条件及对噪声强度的充分限制，而容许类还需盒约束与通量约束并满足所选控制类中的可行性。主要局限是结果仍属解析理论，且完整容许集上的投影需通量乘子，不能直接退化为逐点盒约束公式。
