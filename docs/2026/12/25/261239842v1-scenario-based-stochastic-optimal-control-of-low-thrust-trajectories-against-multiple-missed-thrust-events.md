# Scenario-Based Stochastic Optimal Control of Low-Thrust Trajectories Against Multiple Missed-Thrust Events

- 区域：精读区
- 排名：3
- 匹配度：4.9/10
- 来源：arxiv
- 作者：Masato Shibukawa, Shinsuke Koyama, Naoya Ozaki
- 机构：The Institute of Statistical Mathematics, Japan Aerospace Exploration Agency, The Graduate University for Advanced Studies, SOKENDAI
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39842v1) · [PDF](https://arxiv.org/pdf/2612.39842v1)

## TLDR
The paper proposes a scenario-based stochastic optimal control method that models safe-mode missed-thrust events as a two-state Markov jump process and uses arbitrary polynomial chaos resampling to handle multiple events without combinatorial explosion, yielding robust low-thrust trajectories with automatic robustness margins that outperform duty-cycle and forced-coast designs.

## Abstract
Missed-thrust events caused by spacecraft safe mode occur at random times and can degrade the trajectory or lead to mission failure. Conventional designs rely on the designer's experience to anticipate the missed thrust and tend to produce conservative margins. Existing optimal control methods avoid the combinatorial explosion of MTE scenarios only by considering a single MTE or by assuming linear dynamics and a Gaussian state distribution. This paper proposed new algorithms for stochastic optimal control of low-thrust trajectories with multiple missed-thrust events by modeling the safe mode as a two-state Markov jump process. The formulation embeds the resampling of representative states by arbitrary polynomial chaos into the dynamics. The method handles any number of missed thrust events and generates robust trajectories without designer-specified predictions. A double-integrator problem and a planar Earth-Mars transfer problem show that the method automatically introduces robustness margins. Monte Carlo simulations show that the method is more robust and optimal than the duty cycle and the forced coast.


## 精读解读（中文）
### 一、研究动机
低推力深空任务中由安全模式引起的漏推事件（MTE）在随机时刻发生，可能降低轨迹性能甚至导致任务失败；传统设计依赖设计者经验预设漏推并给出保守裕度，而现有随机最优控制方法只能处理单次MTE或依赖线性动力学/高斯状态分布，难以避免多次MTE场景的组合爆炸。

### 二、技术方案（Method）
将安全模式建模为两状态连续时间马尔可夫跳变过程，用指数分布描述标称模式与安全模式持续时间并传播各阶段模式概率；在离散时间有限时域随机最优控制中，以闭环控制律生成指令并由当前模式门控实际推力，目标是最小化阶段成本与终端成本的期望。每个阶段将代表点按模式分支传播，再用基于矩的任意多项式混沌（aPC）求积规则对分支状态重采样，保持代表点数量恒定并保留均值、方差及高阶原始矩，从而处理任意次MTE且无需设计者指定事件时刻与持续时间。

### 三、结果（Result）
双积分器算例和平面地球—火星转移算例表明，该方法会自动引入鲁棒裕度；蒙特卡洛仿真显示其相比占空比约束和强制滑行方案具有更好的鲁棒性与最优性。

### 四、结论（Conclusion）
所提方法能够在概率性多次MTE模型下求解低推力轨迹的随机最优控制问题，在不采用高斯状态分布近似、也不枚举组合场景的情况下生成鲁棒最优轨迹，可作为替代经验性占空比和强制滑行设计的系统化方法。

### 五、方法论与关键技术细节
关键实现包括：由Imken等安全模式数据最大似然估计得到安全模式持续时间率约0.43 day^-1、标称间隔率约1.48 year^-1，Δt=1天时转移矩阵约为[[0.996,0.004],[0.349,0.651]]；假设指数无记忆持续时间且每个阶段至多一次模式切换，并设置初始安全模式概率P_S,0。aPC重采样由原始矩构造Hankel矩阵，经正定化正则与Cholesky分解得到正交多项式求积的代表点和权重，以矩匹配近似非高斯分布；动力学要求C2连续、推力幅值受上界约束，MTE时刻被限制在离散阶段边界，且方法保留有限阶矩而非完整分布，指数安全模式模型和阶段内单次切换是主要建模近似。
