# Path-Space Distributionally Robust Assessment of AGC Systems under Stochastic Excitations

- 区域：精读区
- 排名：10
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Yiwei Qiu, Yi Zhou, Tao Wu, Yi Lu, Shi Chen, Buxiang Zhou, Kaigui Xie
- 机构：State Grid Sichuan Electric Power Company, Sichuan University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13709v1) · [PDF](https://arxiv.org/pdf/2612.13709v1)

## TLDR
The paper proposes a path-space distributionally robust uncertainty quantification framework that uses a KL-divergence ambiguity set over complete renewable power trajectories to stress-test AGC performance under stochastic-process model misspecification, providing tractable worst-case expected performance and dispersion measures validated on single-area and IEEE 118-bus systems.

## Abstract
Quantifying uncertainty in automatic generation control (AGC) in renewable power systems typically treats a prescribed stochastic input model as exact. However, model misspecification may distort renewable bias, persistence, and spatiotemporal dependence, causing conventional uncertainty quantification (UQ) to underestimate adverse outcomes. This paper develops a path-space distributionally robust UQ (DR-UQ) framework for assessing AGC performance under stochastic-process model uncertainty. An ambiguity set based on Kullback-Leibler (KL) divergence is defined over the probability laws of complete renewable power trajectories. The framework determines the worst-case expected performance, its dispersion under the same least-favorable law, and the associated adverse renewable drift. An efficient deterministic solution method is developed for linear-quadratic systems, together with an equivalent-covariance approximation for state-dependent and nonlinear diffusions. Case studies on a single-area system and the IEEE 118-bus two-area system show close agreement with Monte Carlo benchmarks. The results demonstrate that the framework can uncover and quantify model risk hidden by closely matched input statistics, providing a tractable trajectory-level stress-testing tool beyond conventional UQ.


## 精读解读（中文）
### 一、研究动机
可再生能源高渗透下AGC性能受时间相关随机激励影响，评估不仅依赖边缘分布还依赖完整轨迹的时空依赖；传统UQ把给定随机输入模型视为精确，模型误设会扭曲可再生功率的偏置、持续性和依赖性，从而低估不利AGC结果，因此需要面向随机过程模型不确定性的路径级评估。

### 二、技术方案（Method）
以Itô SDE描述可再生注入并用闭环AGC方程构造联合状态SDE，在完整轨迹概率律上建立KL散度半径ρ的路径律模糊集；利用Girsanov定理将允许的概率律变化表示为因果漂移扰动并与KL能量关联，再通过KL对偶和Feynman-Kac公式把最坏期望性能、同最小有利律下方差及不利可再生漂移的优化转为确定性求解问题；对线性二次系统给出高效确定性解法，对状态依赖和非线性扩散采用等效协方差近似，并覆盖频率、联络线偏差、ACE、调节努力及CPS1/CPS2等路径泛函评估。

### 三、结果（Result）
在单区系统和IEEE 118节点两区系统上，所提框架与蒙特卡洛基准高度一致；多维高斯和非高斯过程测试表明其能准确评估模型误设导致的AGC性能退化，并能揭示输入统计量匹配良好时传统UQ难以发现的隐藏模型风险。

### 四、结论（Conclusion）
路径空间DR-UQ能够在随机过程模型不确定下量化AGC的最坏期望性能及其离散程度，识别不利可再生漂移，提供可处理的轨迹级压力测试工具，补充并超越将输入模型视为精确的传统UQ。

### 五、方法论与关键技术细节
输入为先验名义路径律P0及可再生SDE的漂移μ0和扩散σ、初始状态与AGC参数；性能由运行和终端函数ℓ、g定义，关键超参包括KL半径ρ及对偶变量η和s=1/η；线性二次情形用确定性矩阵/ODE求解，非线性扩散用等效协方差近似以控制复杂度并避免时间离散导致的高维随机向量；局限性在于KL半径选择影响保守性，等效协方差近似对强非线性或状态依赖扩散可能存在误差，且评估主要针对期望、方差和指定路径泛函而非所有风险度量。
