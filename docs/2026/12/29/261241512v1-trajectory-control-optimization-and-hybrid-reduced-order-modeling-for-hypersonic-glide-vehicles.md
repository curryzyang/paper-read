# Trajectory-Control Optimization and Hybrid Reduced-Order Modeling for Hypersonic Glide Vehicles

- 区域：精读区
- 排名：8
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Diganta Bhattacharjee, Darryl Williams, Graham V. Candler, Maziar S. Hemati, Matthias Heinkenschloss, Jonathan R. Cangelosi, Radek Tezaur, Charbel Farhat
- 机构：Stanford University, Rice University, University of Minnesota
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41512v1) · [PDF](https://arxiv.org/pdf/2612.41512v1)

## TLDR
This paper develops an integrated multidisciplinary framework that combines a hybrid reduced-order aerodynamic model with constrained trajectory optimization and linear time-varying model predictive control to design and robustly track dynamically feasible, downrange-maximizing trajectories for hypersonic glide vehicles under aerothermal and control constraints.

## Abstract
This paper presents a multidisciplinary design analysis and optimization framework for the longitudinal trajectory optimization and closed-loop control of hypersonic glide vehicles. Rapid force and moment evaluations are achieved using a low-order aerodynamic model that captures essential hypersonic flow physics. The model is constructed through a combination of projection-based model order reduction and polynomial regression trained on high-dimensional computational fluid dynamics data. The trajectory optimizer maximizes downrange distance subject to vehicle geometry, survivability limits (e.g., maximum dynamic pressure and stagnation heat rate), and mission-specific constraints. A closed-loop controller, grounded in the principles of linear time-varying model predictive control, then enforces these constraints dynamically within a tracking formulation. We demonstrate the framework on a representative re-entry trajectory that cannot be successfully flown using open-loop control alone. Finally, Monte-Carlo-style randomized simulations under atmospheric density, aerodynamic coefficient, and initial-condition perturbations confirm robust closed-loop tracking and constraint satisfaction.


## 精读解读（中文）
### 一、研究动机
高超声速滑翔飞行器（HGV）的多学科设计分析优化（MDAO）现有研究多采用简化气动模型且不纳入闭环控制，导致仿真与真实响应之间存在较大偏差，并可能在后期设计阶段引发额外迭代。更根本的问题在于，开环优化得到的名义轨迹即便满足动压、驻点热流等航迹级约束，也未必是物理可实现且可由有限控制权限的闭环控制系统跟踪的：HGV 欠驱动、气动控制权限有限、安全包线边界裕度狭窄，且攻角、倾侧角等飞行状态并非可直接瞬时施加的控制输入，而需由舵面偏转经执行机构动态演化。因此需要将气动建模、轨迹优化与闭环飞行控制作为紧耦合模块纳入统一的 MDAO 框架，同时评估轨迹级可行性与动力学可实现性。

### 二、技术方案（Method）
针对给定 HGV 几何，先以高保真 CFD（US3D 求解可压缩 Navier–Stokes 方程，层流、完全气体、辐射平衡 ε=0.85，基于平均气动弦长 c̄=3.6 m 的雷诺数约 6×10⁵）结合 LINK3D 自动网格与 Multi-Mesh 网格变形生成涵盖安定面偏转 δ∈[-15°,15°] 的气动数据库；再构建混合降阶气动模型，用基于固定空间网格的投影降阶模型（PROM）表征刚体基准气动力与力矩，用多变量多项式回归修正安定面偏转引起的气动系数增量，从而规避含运动舵面的几何与网格拓扑难题。随后在纵向运动方程（平距、高度、速度、攻角、航迹角、俯仰角及执行机构动力学，m_a=1000 kg、I_y=247 kg·m²、S=4.4 m²）上，以配点与松弛方法将无穷维最优控制问题离散为非线性规划，在动压、驻点热流、几何与任务约束下最大化航程；再将动压与热流限值改写为速度约束，以软约束形式嵌入基于凸优化的线性时变模型预测控制（LTV-MPC）跟踪控制器，显式处理舵偏与速率等物理控制约束，并在闭环仿真中逐时滚动求解控制指令。

### 三、结果（Result）
该框架在一条代表性再入轨迹上得到验证：该轨迹仅靠开环控制无法成功飞行，而经 LTV-MPC 闭环跟踪后可在满足动压与驻点热流等生存性约束的前提下被稳定跟踪。在同时扰动大气密度、气动系数与初始条件的蒙特卡洛式随机仿真中，闭环系统表现出鲁棒的跟踪性能，并持续满足约束条件，说明优化得到的轨迹具备动力学可实现性而非仅在离散配点处可行。

### 四、结论（Conclusion）
将高保真气动数据驱动的混合降阶模型、受约束轨迹优化与含物理控制约束的 LTV-MPC 闭环控制统一在一个模块化 MDAO 框架中，能够同时评判 HGV 轨迹的任务/生存性可行性与闭环可跟踪性；该方法可显著缩小传统简化气动加开环优化流程与真实飞行响应之间的差距，且其模块化结构便于推广至三维轨迹与其它任务目标。

### 五、方法论与关键技术细节
关键实现要点：气动模型为 PROM（固定网格基准流）+ 多元多项式回归（舵偏修正）的混合架构，需 CFD 稳态收敛并保持网格连通性以支持舵偏参数化；轨迹优化中将执行机构视为纯积分器，闭环仿真中改用一阶滞后滤波器，大气采用指数模型（ρ0=1.225 kg/m³、a_h=0.14/km），安定面偏转限幅 ±15°。热流与动压限值被重铸为速度约束并以软约束处理，以避免 MPC 不可行，控制量通过凸规划求解以显式施加舵偏及速率约束。局限在于仅考虑纵向（二维）运动、几何与质量特性固定、安定面共联假设相同偏转，且 CFD 采用层流与辐射平衡等简化假设，未涵盖三维机动、湍流与结构柔性等效应。
