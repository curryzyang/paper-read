# astrograd: a modular, differentiable astrodynamics library for massively parallel simulations and code generation

- 区域：精读区
- 排名：4
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Valentin Preda, Nazar Misyats, Frederik Markus, Lorenzo Capra
- 机构：University of British Columbia, European Space Agency
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19054v2) · [PDF](https://arxiv.org/pdf/2612.19054v2)

## TLDR
**TLDR:** astrograd is a modular, differentiable Python astrodynamics library that lets users assemble reusable spacecraft-simulation models once and run them unmodified across JAX, PyTorch, TensorFlow, CasADi, CPU/GPU backends, and embedded flight-processor code generation for GNC applications.

## Abstract
We introduce astrograd, a Python astrodynamics library that combines automatic differentiation, hardware-accelerated parallel execution and embedded code generation with models specific to Guidance, Navigation and Control applications. The library is built around a single idea: assemble a differentiable simulator once from reusable modules, then run it unmodified across many numerical computing backends. Simulators built with astrograd can be coupled with deep-learning components and executed with massive parallelism on machine-learning frameworks such as JAX, PyTorch or TensorFlow. The same models work directly with CasADi for optimal control and estimation, or can be compiled to embedded code for flight processors. astrograd ships with validated modules for the orbital environment, rigid body dynamics, ephemerides, frame and time conversions, numerical integration and finite-state machines needed to build sophisticated spacecraft simulators for control system development and verification. astrograd is released under a permissive open-source license for the aerospace community, together with representative examples and tutorials covering hardware accelerated robust satellite control design, frequency-domain analysis, re-entry corridor analysis, uncertainty propagation, trajectory optimization and embedded code generation.


## 精读解读（中文）
### 一、研究动机
航天器制导、导航与控制仿真需要在不同数值后端上复用同一套高保真模型，并同时支持自动微分、GPU 大规模并行蒙特卡洛验证、最优控制估计以及面向飞行处理器的嵌入式代码生成。现有航空航天、最优控制或机器人仿真工具难以单独覆盖这一完整链路，因此需要一个模块化、可微分且可跨后端运行的航天动力学库。

### 二、技术方案（Method）
astrograd 以 Python 实现，核心是后端无关的 Array 抽象，可包装 NumPy、JAX、PyTorch、TensorFlow 和 CasADi 的数组或张量，并通过统一的 2D 矩阵模型和 jacobian 封装实现自动微分与跨后端执行。库中提供时间、坐标/轨道根数、姿态与刚体动力学、环境模型、星历、数学工具、数值积分器、有限状态机、状态打包和常量等纯函数模块，用户将这些模块组装为可微分的单步状态传播函数，同一模型可在 CPU/GPU 上运行，也可在 CasADi 中用于优化或生成 C 代码。环境模型按保真度分级，积分器支持固定步长、自适应步长和稠密输出，有限状态机支持带优先级的守卫跳转并保证可追踪性。

### 三、结果（Result）
论文通过六类 GNC 案例展示库的能力，包括硬件加速的鲁棒卫星控制设计、频域分析、再入走廊分析、不确定性传播、轨迹优化和嵌入式代码生成。所有示例在同一台配备 Intel i9-13900K CPU 与 NVIDIA RTX 3070 GPU 的机器上运行，作者报告在消费级硬件上获得了显著性能提升，但预览材料未给出具体数值指标或统计对比。案例表明同一组模型可同时服务于 GPU 并行蒙特卡洛、自动微分分析、优化求解和飞行代码生成。

### 四、结论（Conclusion）
astrograd 通过单一可微分状态传播步函数和可复用分级保真模块库，将 GPU 加速蒙特卡洛验证、自动微分和面向飞行的 C 代码生成统一到同一框架中，覆盖了现有工具难以独立完成的 GNC 设计链路。该库以 ESA Software Community Licence 开源发布，后续计划扩展到热分析、光学分析以及结构或柔性体动力学，并欢迎社区贡献新环境模型、保真度层级和后端。

### 五、方法论与关键技术细节
实现上统一限制为 2D 矩阵表示以保持跨后端一致性，所有物理模块为消费并返回 Array 的纯函数，可自由组合并由 jacobian 调用各后端自动微分。环境模块覆盖点质量、J2、带谐项、完整球谐引力及 ICGEM .gfc 系数，倾斜偶极与 IGRF .shc 地磁模型，分段指数和 Harris-Priester 大气，球形与多面板气动/光压，以及圆柱和圆锥地影；星历从解析太阳月球到 JPL SPK/DE 核评估，积分器支持固定/自适应 Runge-Kutta 和稠密输出。tree 模块可将嵌套状态展平供积分器或 C 代码生成使用，fsm 提供可追踪的优先级守卫跳转，核心条件原语包括 cond、switch、select。局限在于当前模块主要覆盖轨道、姿态和环境，热、光学、结构/柔性体尚未实现，且预览未提供具体性能数值或嵌入式部署验证结果。
