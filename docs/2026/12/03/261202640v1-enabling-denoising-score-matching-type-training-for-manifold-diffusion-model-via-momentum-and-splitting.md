# Enabling Denoising Score Matching Type Training for Manifold Diffusion Model via Momentum and Splitting

- 区域：精读区
- 排名：6
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Lingkai Kong, Yuchen Zhu, Molei Tao
- 机构：Georgia Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02640v1) · [PDF](https://arxiv.org/pdf/2612.02640v1)

## TLDR
The paper introduces **splitting diffusion**, a DSM-style training framework for diffusion models on general Riemannian manifolds that replaces the intractable Brownian forward process with a tractable splitting scheme—an Ornstein–Uhlenbeck momentum update in the tangent space followed by deterministic geodesic transport—requiring only the exponential map as a geometric oracle.

## Abstract
Denoising score matching (DSM) is the cornerstone of scalable diffusion model training. However, DSM becomes inapplicable on curved manifolds: the curved geometry makes the forward diffusion process nonlinear and the transition kernel is no longer tractable. Existing approaches therefore revert to implicit score matching (ISM) with expensive Brownian simulation, approximate the intractable heat kernel, or bypass the transition kernel altogether via flow matching with the logarithm map, each incurring significant computational cost or approximation error on general manifolds. We propose \emph{splitting diffusion}, a new framework that restores DSM-like training on general Riemannian manifolds by replacing the intractable Brownian forward process with a splitting scheme that alternates two steps: (1) an Ornstein-Uhlenbeck velocity update in the tangent space, whose transition kernel has a closed-form solution; (2) a deterministic geodesic transport step. This splitting yields a fully tractable transition kernel locally, enabling DSM-style training while requiring only the exponential map as a geometric oracle. The effectiveness of splitting diffusion is demonstrated on complicated manifolds and high-dimensional data. Code is available at https://github.com/konglk1203/SplittingDiffusion


## 精读解读（中文）
### 一、研究动机
在一般黎曼流形上，DSM依赖前向扩散转移核可显式处理；但曲率使Brownian前向过程非线性、转移核不可解。现有方法要么进行昂贵的Brownian模拟并用隐式score matching，要么近似热核，要么依赖log map的flow matching，都会带来显著计算成本或近似误差。本文旨在恢复一般流形上的DSM式免模拟训练，并尽量只要求指数映射作为几何oracle。

### 二、技术方案（Method）
把流形值数据提升到切丛T M上的(x,v)，采用分裂前向扩散：在每个时间区间固定摩擦系数γ_n，先在切空间执行Ornstein-Uhlenbeck速度更新，其转移核为闭式高斯；再执行由测地喷雾决定的确定性测地输运，实践中仅需指数映射。该zig-zag分裂在局部给出完全可处理的转移核，因此可用DSM目标训练score网络s_θ(y,τ)，在欧氏切纤维中匹配∇_y log q_τ(y|x0)，反向阶段在切丛上利用学到的score模拟时间反演动力学生成样本。

### 三、结果（Result）
理论结果表明，分裂方案使前向转移核局部可解，从而在一般流形上实现DSM式训练，且无需Brownian模拟或热核近似。对比表中，本方法同时具备一般流形适用、含动量、免转移核且仅需指数映射；而RSGM/RDM需Brownian模拟或热核近似，RDM_mix需桥过程模拟，Riemannian flow matching需log map。实验在复杂流形和高维数据上验证了有效性，核心对比结论是减少几何oracle需求并规避不可处理转移核带来的误差。

### 四、结论（Conclusion）
分裂扩散通过动量与算子分裂，把不可处理的流形Brownian前向过程替换为闭式OU速度更新加确定性测地输运，使DSM式训练可推广到一般黎曼流形并保持较低几何oracle需求。该方法为复杂流形生成建模提供了兼顾可扩展性与实现可行性的路线，但当前不覆盖带边界流形及流形结构未知、需从数据学习的场景。

### 五、方法论与关键技术细节
关键实现包括：以切丛上的动能Langevin动力学为建模对象，含测地喷雾S(x,v)和摩擦调度γ_n；分裂调度t_n与分裂时间τ≈2t，每个区间两个子步交替，OU子步有闭式高斯核，测地输运子步由指数映射实现；训练损失为DSM平方误差，score网络在局部切坐标中参数化。复杂度优势是只需指数映射oracle、免Brownian模拟和热核近似；局限是有限分裂步长与调度带来离散化近似，且依赖连通无边界流形与势函数假设，不处理边界或未知流形结构。
