# Self-Stiffening Continuum Robots through Environmental Contact using Contact-Implicit Trajectory Optimization with Elastostatic Models

- 区域：精读区
- 排名：9
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Tim-David Job, Martin Bensch, Thomas Seel, Moritz Schappler
- 机构：Leibniz University Hannover
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49235v1) · [PDF](https://arxiv.org/pdf/2612.49235v1)

## TLDR
This paper presents a contact-implicit trajectory optimization method that enables a continuum robot to stiffen itself without hardware changes by autonomously planning environmental contacts and loading them, achieving up to 34× higher stiffness on a real tendon-driven robot.

## Abstract
Continuum robots must be compliant enough not to damage their environment, yet stiff enough to apply process forces and to operate without excessive oscillation or deflection. This conflict is usually resolved in hardware through additional stiffening mechanisms or larger cross-sections, which is not an option whenever the accessible workspace dictates a slender design. This paper shows that the same robot can stiffen itself without any hardware modification, by actively exploiting contact with its environment. A contact-implicit trajectory optimization problem is formulated to determine, over an entire motion, at which time steps the robot establishes which contacts and how strongly it loads them. Neither the number nor the locations of the contacts are prescribed. Both follow from the solution of the optimization problem. The robot is described by a first-order dynamics model with tendon forces as inputs and contact by complementarity conditions and regularized Coulomb friction. The resulting problem is solved with a staged Gauss-Newton scheme, and the stiffness of the resulting poses is evaluated with strictly enforced contact conditions. For the static poses, the optimized tendon forces are then applied feedforward to a real six-segment robot driven by 18 tendons in a known environment. The measured stiffness increases by up to a factor of 34 in the primary direction of support.


## 精读解读（中文）
### 一、研究动机
连续体机器人需要在环境交互中保持足够柔顺以避免损伤，又要具备足够刚度来施加工艺力并抑制振荡和偏转；细长设计在受限工作空间中无法依赖增加截面或附加硬件增刚机构。本文旨在不改造硬件的前提下，让同一机器人通过主动利用环境接触实现自增刚。

### 二、技术方案（Method）
将任务建模为含逆动力学模型的接触隐式轨迹优化：机器人采用滚动圆盘堆叠的伪连续体刚体-弹性关节模型，以腱驱动力为输入，并把所有机器人本体-障碍物组合都枚举为候选接触，接触数量、位置和激活时刻均由优化决定。法向接触用位置级Signorini互补条件描述，切向摩擦用正则化Coulomb模型，目标在整个运动轨迹上优化刚度并联合求状态、控制与接触力。问题用分阶段Gauss-Newton求解，并通过延拓逐步施加物理约束，使局部求解器能够发现接触；所得位姿的刚度在严格施加接触条件后评估。对静态位姿，将优化得到的腱力前馈施加到真实六段、18腱机器人上进行验证。

### 三、结果（Result）
优化能够在整条参考轨迹上自主确定何时建立何类接触、加载多强以及何时脱离，而无需预设接触数量和位置。对静态位姿，方法可找到带两个接触点的S形支撑构型；在真实机器人上，支撑构型的实测刚度在主支撑方向相对无支撑参考最高提升34倍。

### 四、结论（Conclusion）
结果表明，连续体机器人无需额外增刚硬件，仅通过主动利用已知环境接触即可显著提高刚度，且接触隐式轨迹优化能够把接触发现、时序和加载强度纳入统一规划。该工作将接触隐式优化扩展到腱驱动伪连续体机器人，并把刚度本身作为轨迹优化目标，为受限空间中的细长机器人操作提供了可复用思路。

### 五、方法论与关键技术细节
模型采用慢速运动假设下的一阶动力学，关节侧q_j和tau_j为30维、腱侧q_t和tau_t为18维，包含重力、骨架回复kq_j、黏性阻尼d qdot_j及弹性腱力；每个模型关节以双倍圆盘厚度表示两个同轴滚动关节并交替轴向。接触采用位置级Signorini互补条件和带tanh正则化的Coulomb摩擦，不引入接触刚度；通过松弛互补条件并在延拓中逐步严格化来让求解器在接触建立前形成接触力并发现接触。刚度描述基于受载平衡状态及切线刚度分析，优化目标直接包含刚度，且所有本体-障碍物对均为候选接触。局限在于接触几何特定于圆盘结构，刚体-弹性关节近似和慢速一阶模型对连续体力学模型的迁移尚未充分验证，硬件实验目前只验证已知环境中的静态位姿前馈腱力而非完整动态轨迹。
