# Value Estimation of a Pursuit-Evasion Differential Game

- 区域：精读区
- 排名：4
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Jamilu Adamu, Abbas Ja'afaru Badakaya, Mehdi Salimi
- 机构：Bayero University Kano, Federal University Gashua, Kwantlen Polytechnics University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15544v1) · [PDF](https://arxiv.org/pdf/2612.15544v1)

## TLDR
This paper analyzes an \(m\)-pursuer, one-evader differential game in \(\ell_2\) with geometric speed constraints on the pursuers and an integral energy constraint on the evader, deriving sufficient conditions for capture and evasion, constructing optimal-time strategies, and explicitly determining the value of the game.

## Abstract
In this paper, we analyze a pursuit-evasion scenario within the framework of differential games, where the movements of the autonomous agents are governed by a system of ordinary differential equations. The optimal-time admissible control functions for each agent are defined, and the interaction is formulated as a two-player zero-sum differential game. The value of the game is characterized through a payoff functional that reflects distance maximization or minimization. The game model considered in this paper arises naturally in several real-life systems in which one agent (the pursuer) must react quickly while the other agent (the evader) must manage limited resources over time. We provide sufficient conditions under which evasion is possible and under which pursuit is completed. Consequently, the optimal-time strategies of the agents are constructed, and the value of the game is determined explicitly.


## 精读解读（中文）
### 一、研究动机
追逃微分博弈在导弹制导、防空拦截和机器人对抗等场景中具有直接应用价值，其核心难点在于追捕者受瞬时机动能力限制而逃逸者受长期能量资源限制时，如何判定捕获/逃逸并显式给出博弈值。已有工作多分别研究几何约束或积分约束，缺少对追捕者几何速度约束与逃逸者积分能量约束混合情形下统一而可显式求解的分析，本文针对该缺口建立并求解相应追逃模型。

### 二、技术方案（Method）
在 l2 空间建立 m 个追捕者与单个逃逸者的简单运动 ODE：dp_j/dτ=a_j、de/dτ=b，其中追捕者满足逐点几何约束 ||a_j||≤α_j，逃逸者满足积分能量约束 ∫0^θ||b||²dτ≤β²；先利用积分估计与 Cauchy-Schwarz 不等式刻画可达域 H(p_j0,α_jθ) 和 H(e0,β√θ)，并定义集合 Q 以描述捕获可容许性。随后对单追捕者构造依赖逃逸控制积分 w(θ)=∫0^θ b(s)ds 的显式策略 a(τ)=(e0-p0)/θ+w(θ)/θ，证明当 e(θ)∈Q 时该策略满足 a∈A(α) 且使 p(θ)=e(θ)，再对称构造逃逸策略并据此求零和追逃博弈的值。

### 三、结果（Result）
核心结论是：在单追捕者情形，若初始间距 d=||e0-p0|| 与参数满足 d+β√θ≤αθ（即 d≤αθ−β√θ，或更一般地逃逸终端位置落入集合 Q），追捕者可用显式策略在 (0,θ] 内完成捕获；若该条件不满足，则追捕者无法保证在该时域内捕获，逃逸者可最大化终端距离。论文进一步给出捕获与逃逸的充分条件、最优时间策略，并显式确定博弈值；固定时域下终端距离的极小极大值可写成 max(0,d+β√θ−αθ) 的形式，若以最短捕获时间表述，则临界时间 T 满足 αT−β√T≥d。

### 四、结论（Conclusion）
该研究表明，混合几何/积分约束下的追逃博弈可通过可达域分析和显式策略构造得到完整求解，捕获阈值本质上由追捕者速度优势 αθ 与逃逸者能量可达位移 β√θ 的竞争决定。所得策略和值估计为带约束追逃微分博弈提供了可复用的理论框架，并可指导拦截器速度配置与逃逸器有限能量分配；但结论依赖简单运动与完美信息等理想化假设。

### 五、方法论与关键技术细节
本文为纯理论分析，无实测数据；状态、初值和控制均取 l2 空间，追捕者控制 Borel 可测且满足 ||a_j(τ)||≤α_j，逃逸者满足 ∫0^θ||b(τ)||²dτ≤β²。关键技巧是用 Cauchy-Schwarz 得到 ||∫b||²≤θ∫||b||²≤θβ²，从而将能量约束转化为位移半径 β√θ，并用集合 Q 的不等式证明追捕策略的可容许性；策略依赖逃逸者的完整控制函数 b(·) 或其积分 w(θ)，属于完美信息、确定性连续时间设定。主要局限是忽略加速度/转向约束、噪声与部分可观测性，未提供数值算例，实际部署需引入鲁棒化和离散化处理。
