# Stability Analysis of Nonlinear Spiking Control Systems

- 区域：精读区
- 排名：1
- 匹配度：5.5/10
- 来源：arxiv
- 作者：Luke Eilers, Jean-Pascal Pfister
- 机构：University of Bern
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27257v1) · [PDF](https://arxiv.org/pdf/2612.27257v1)

## TLDR
This paper extends emulation-based stability analysis to nonlinear spiking control systems under Lipschitz assumptions—establishing practical global stability from input-to-state stability and bounding emulation error under incremental ISS—and introduces modified analogue reference dynamics to formalize advantages of spiking control, illustrated by plants with bounded displacement and static friction.

## Abstract
This work investigates the stability of spiking control systems characterized by impulsive, event-based dynamics. While recent stability results for linear spiking control systems view them as emulating analogue reference systems, this emulation perspective potentially overlooks the inherent advantages of spiking control that motivate its analysis. Our contribution is twofold. First, we extend existing stability and emulation results to nonlinear spiking control systems under Lipschitz continuity assumptions. Specifically, we establish practical global stability if the analogue control system is input-to-state stable (ISS) with respect to additive inputs, and we provide a bound for the emulation error if the analogue control system is incrementally ISS. Second, relaxing the assumptions of the naive emulation perspective, we analyse spiking control systems using analogue reference systems with modified uncontrolled dynamics informed by the interaction between plant dynamics and spikes. Motivated by impulsive control for nonlinear systems with static friction, we demonstrate this novel approach through the analysis of plant dynamics with bounded displacement, formalising the advantages of spiking control for this case.


## 精读解读（中文）
### 一、研究动机
脉冲控制/脉冲尖峰控制系统（SCS）具有事件驱动、脉冲式和生物启发的动力学，但其稳定性分析困难，且既有线性结果主要把SCS视为对模拟参考系统（ACS）的逼近，可能忽略脉冲控制相对于模拟控制的固有优势。论文旨在把基于模拟参考系统的稳定性与逼近误差结果推广到非线性SCS，并发展一种不依赖“朴素模拟”假设、能够形式化脉冲控制优势的分析框架。

### 二、技术方案（Method）
论文考虑控制仿射对象与非泄漏积分发放型神经元群体耦合的SCS：对象为ẋ=f(x)+Bs，尖峰由z_i达到阈值θ_i触发并重置，神经元变量满足ż=−Λz+g(x)−Θs。分析分三步：构造一个稳定ACS作为参考，将SCS或辅助模拟变量与参考系统之间的差异视为扰动，利用ACS的GAS/ISS性质及Lipschitz条件推出SCS的实际全局渐近稳定（pGAS）；进一步用增量ISS（δ-ISS）给出模拟误差界。为超越朴素模拟，论文允许参考ACS采用由对象动力学与尖峰相互作用修正后的“非受控动力学”，并以带静摩擦的非线性系统脉冲控制为动机，用有界位移对象动力学的案例验证该扩展框架。

### 三、结果（Result）
在Lipschitz连续性假设下，若相应ACS对加性输入是ISS，则非线性SCS可建立实际全局稳定性，其最终界由尖峰幅度/输入矩阵B的范数等决定；若ACS是δ-ISS，则可得到SCS与参考ACS之间的模拟误差上界。案例研究表明，在带静摩擦或有界位移的非线性对象上，朴素模拟分析可能因模拟控制难以稳定对象而失效，而引入经尖峰相互作用修正的参考动力学后可以证明脉冲控制下系统的实际稳定性，从而形式化脉冲控制在该类对象上的优势。

### 四、结论（Conclusion）
论文将脉冲控制系统的稳定性与模拟误差分析从线性推广到非线性，给出了ISS/δ-ISS条件下的充分性结论和可依赖尖峰尺度的最终界，并提出通过修改参考ACS的非受控动力学来刻画尖峰与对象交互的新分析路径。该路径说明，SCS的优势不应仅被理解为对模拟控制器的逼近，而可通过合适的修正参考系统在理论上得到解释。

### 五、方法论与关键技术细节
关键方法细节包括：假设f、g等满足Lipschitz连续性，参考ACS需无扰动时GAS，ISS给出pGAS最终界，δ-ISS给出两个轨迹对初始条件和输入差异的增量界；尖峰被建模为Dirac脉冲，状态在事件时刻按B的列跳变，神经元变量限制在[0,θ_i]并带泄漏Λ与重置Θ。该工作为理论分析，不涉及数据集、损失函数或训练超参数；结论主要是充分条件，最终界依赖尖峰大小和矩阵范数，且对更一般非线性、非Lipschitz或复杂混合动力学的适用性仍受假设与参考系统构造限制。
