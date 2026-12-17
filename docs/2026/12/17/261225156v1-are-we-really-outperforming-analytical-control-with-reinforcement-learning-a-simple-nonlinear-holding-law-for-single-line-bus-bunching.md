# Are We Really Outperforming Analytical Control with Reinforcement Learning? A Simple Nonlinear Holding Law for Single-Line Bus Bunching

- 区域：精读区
- 排名：6
- 匹配度：4.9/10
- 来源：arxiv
- 作者：Minyu Shen, Yuxin Tian, Li Zhen, Le Zhang, Weihua Gu, Feng Xiao
- 机构：The Hong Kong Polytechnic University, Southwestern University of Finance and Economics, Sichuan University, Nanjing University of Science and Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25156v1) · [PDF](https://arxiv.org/pdf/2612.25156v1)

## TLDR
This paper proposes a simple nonlinear ready-to-depart-based bus holding law under a realistic M/G/1 boarding model, proves its finite-horizon probabilistic stability, and shows it outperforms both conventional linear adaptive control and tuned reinforcement learning agents while revealing that schedule-based holding can be Pareto efficient for schedule adherence.

## Abstract
This paper revisits the linear adaptive bus holding control framework with three modifications. First, we replace its deterministic dwell-time model with a more realistic M/G/1 boarding process in which passengers who arrive during dwelling can also board. Second, we shift control decisions from bus arrival times to ready-to-depart (RTD) times, the moment boarding is complete, so the control law uses the realized dwell time instead of predicting it. Third, we apply a nonlinear ramp function that keeps the computed holding time nonnegative, so the slack no longer has to be large to guarantee nonnegativity and instead becomes a free tuning parameter. The resulting control subsumes the classical adaptive controls in the literature as special cases. We prove finite-horizon probabilistic stability of the nonlinear RTD-based Simple Control under the coupled M/G/1 boarding model. We derive an explicit slack condition for this stability guarantee. We test these modifications in simulation on both an idealized homogeneous route and a route calibrated to bus line No. 8 in Chengdu, China. Our proposed nonlinear RTD control outperforms both the conventional linear arrival-based control and carefully tuned reinforcement learning agents, the latter even on the headway objective they are trained for. Within our nonlinear RTD framework, traditional schedule-based holding is generally Pareto efficient for schedule adherence despite using no real-time headway information. This contradicts the long-standing view that it is inferior to adaptive control. Therefore, we argue that the proposed nonlinear RTD-based holding controls, despite their simplicity, suffice for effective single-line bunching mitigation.


## 精读解读（中文）
### 一、研究动机
既有线性自适应公交停站控制存在三方面不足：将停站时间视为到达头距的确定性函数，忽略随机乘客到达、随机上车时间及停站期间到达乘客；基于车辆到达时刻决策，未利用上车完成后的已实现停站时间；线性控制律需设置较大松弛量才能保证停站时间为非负，推高控制成本。强化学习虽被广泛报告优于传统控制，但缺乏解析稳定性保证、对奖励塑形和训练配置敏感，且其优势可能源于与较弱线性基线的比较。

### 二、技术方案（Method）
在Daganzo和Xuan等自适应控制框架上做三项修改：用M/G/1上车过程替代确定性停站时间，乘客按泊松过程到达、逐人上车时间随机，且停站期间到达乘客也可上车，使停站时间服从忙期分布并与前车状态耦合；将控制决策时刻从到达时刻移至准备出发时刻，直接使用已实现的停站时间而非预测值；用斜坡函数截断线性控制律以保证停站时间非负，使松弛量成为自由调参并保留FHC、BHC、TWHC和SC为特例。随后推导耦合M/G/1模型下非线性RTD控制的有限时域概率稳定性，给出显式松弛量下界，并在理想同质路线及成都8路校准仿真器中与线性到达控制、三种精心调参强化学习智能体对比。

### 三、结果（Result）
所提非线性RTD控制在头距规律性和时刻表遵循性上均优于传统线性到达控制及精心训练的最先进强化学习智能体，甚至在强化学习所训练的头距目标上也不落后，且在同一停站预算下获得更好可靠性。非线性RTD框架内，传统时刻表停站控制虽不使用实时头距信息，却在时刻表遵循性上通常呈帕累托有效，挑战其天然劣于自适应控制的长期观点。就头距规律性而言，TWHC通常最强，但当行程时间变异性低且停站预算较大时SC会反超；两参数控制嵌套二者并进一步改善帕累托前沿。

### 四、结论（Conclusion）
单线公交串车缓解并不必然需要复杂强化学习或大松弛量线性控制；简单的非线性RTD停站律在现实随机上车条件下即可取得优于线性自适应控制和精心调参强化学习的可靠性，并具备有限时域概率稳定性保证。传统时刻表停站控制在时刻表遵循性上的帕累托效率表明，应重新审视其相对于自适应控制的理论定位。所提框架统一并包含经典自适应控制，为单线串车治理提供了简单、可解释且可扩展的解析方案。

### 五、方法论与关键技术细节
稳定性分析沿用固定发车间隔、无限容量、时不变需求与行程时间、可在任意站停站、停站期间到达乘客不能上该车等标准假设；M/G/1忙期耦合通过β_s=λ_sτ_s及有效交通强度βhat_s=β_s/(1-β_s)刻画，所需松弛量闭式下界仅随停站数S的√ln S增长，利于长线路扩展。案例研究用成都8路GPS和客流计数数据校准仿真器，并放松若干标准假设；强化学习对比在同一停站预算下评估头距规律性和时刻表遵循性。关键约束是解析稳定性依赖上述简化假设，且研究聚焦单线走廊；容量限制、多线协同、实时需求波动和在线部署风险仍需后续验证。
