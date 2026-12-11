# Adaptive Zone Barrier Lyapunov for USV Motion Constraint with Uncertain Control Gain

- 区域：精读区
- 排名：1
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Xiaoling Liang, Xuanlin Chen, Dan Bao, Shuzhi Sam Ge
- 机构：Nanjing Tech University, Zhejiang University, National University of Singapore
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13734v1) · [PDF](https://arxiv.org/pdf/2612.13734v1)

## TLDR
This paper proposes an adaptive zone barrier Lyapunov control method that keeps unmanned surface vehicles within a predefined safe operational zone while online-compensating uncertain control gain/direction, with simulations showing improved stability, robustness, and constraint handling for station-keeping and trajectory tracking.

## Abstract
Uncertainty in vessel control direction poses significant challenges in maritime operations, particularly in dynamic positioning, towing, and offshore wind farm maintenance. Traditional control methods struggle to handle uncertainties in system states for maritime operations, unmodeled dynamics, and multi-body interactions. This study introduces an adaptive zone barrier Lyapunov control approach to address these challenges by ensuring vessel stability within a predefined operational zone while allowing adaptive parameter adjustments to compensate for uncertainties. The zone barrier Lyapunov function (zBLF) is employed to enforce safe operational constraints, preventing excessive deviations, while an adaptive control law dynamically estimates and adjusts system parameters. The proposed approach is validated through simulations of unmanned surface vehicle station-keeping and trajectory tracking. Results demonstrate that adaptive zone barrier Lyapunov control maintains vessel stability and maneuverability even when control direction is uncertain, outperforming conventional Lyapunov-based methods in handling constraint and robust effects. This study highlights the effectiveness of integrating zone barrier Lyapunov control with adaptive mechanisms for vessel motion control, offering a robust framework for enhancing maritime safety and operational efficiency in offshore environments.


## 精读解读（中文）
### 一、研究动机
USV在动力定位、拖曳和海上风电运维等任务中常出现控制方向不确定，来源包括传感器航向测量误差、风浪流扰动以及多体水动力耦合。传统Lyapunov控制通常假设确定性模型或全局稳定平衡点，难以同时处理状态约束、未建模动态和输入增益不确定性，因此需要一种能在预设安全作业区内保持稳定并自适应补偿不确定性的控制框架。

### 二、技术方案（Method）
论文将3自由度USV运动模型改写为严格反馈形式，把未知水动力项建模为线性参数化形式，并将控制增益不确定性刻画为具有已知下界的未知输入有效性。控制设计采用分区障碍Lyapunov函数，将跟踪误差空间划分为软约束区和约束处理区，结合反步法设计虚拟控制与自适应律在线估计系统参数和输入增益相关不确定性，并引入门控策略在软区内实现能量感知的间歇控制、在接近边界时强化约束保持。文中通过Lyapunov分析给出闭环信号有界性和约束集不变性定理，并用USV站位保持与轨迹跟踪仿真验证。

### 三、结果（Result）
仿真结果表明，自适应分区障碍Lyapunov控制即使在控制方向或输入增益不确定时仍能维持USV稳定性和操纵性，在约束满足与鲁棒性方面优于传统Lyapunov方法。与始终开启的BLF基线相比，所提分区门控策略显著降低了执行器占空比和能量消耗，同时保持可容许集合内的约束满足。

### 四、结论（Conclusion）
将分区障碍Lyapunov控制与自适应机制结合，可为存在未知控制方向和运动约束的USV提供闭式、无需在线优化的鲁棒控制方案，有助于提升动力定位、拖曳和海上风电运维等场景的安全性与作业效率。

### 五、方法论与关键技术细节
关键实现细节包括：控制增益满足未知但具有已知正下界的假设，参考轨迹及其导数有界；未知非线性项需可线性参数化，参数范数有界且回归量可测；zBLF采用对数障碍项，障碍边界由k_b=k_c-A0构造，软区阈值c需满足0<c<k_b；自适应律在线估计参数误差并补偿输入有效性变化；方法保留闭式实现、避免在线优化。局限性在于增益下界估计过保守会降低收敛和抗扰性能，估计过于乐观则可能破坏不变性和约束保证，且全文预览主要给出仿真验证而非完整实测指标。
