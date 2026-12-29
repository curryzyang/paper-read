# Zonotope Trees: Robust Motion Planning via Backward Reachability

- 区域：精读区
- 排名：7
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Mohamed Serry, Jun Liu
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41560v1) · [PDF](https://arxiv.org/pdf/2612.41560v1)

## TLDR
The paper proposes Zonotope Trees (Z-Trees), a backward-reachability motion-planning method that grows a tree from the target using certified zonotope sequences and jointly optimizes their generator lengths and control maps to guarantee robust steering of nonlinear discrete-time systems under bounded additive disturbances.

## Abstract
We present zonotope trees (Z-Trees) for discrete-time nonlinear systems with bounded additive disturbances. The planner grows a tree backward from the target, with each edge associated with a sequence of zonotopes along a synthesized nominal trajectory. These sets certify that, from every state in each zonotope, an admissible control input exists that steers the system into the next zonotope for all admissible disturbances. Instead of computing backward reachable sets through set propagation, we adopt linear conditions, coupled to a bound on the linearization error, which certify that scaled zonotopes are subsets of the actual backward reachable sets. We initialize the sets through forward reachability under affine feedback, refine their generator lengths using sequential quadratic programming, and subsequently optimize the generator lengths and control maps jointly to enlarge the certified backward reachable sets. We establish the soundness of the resulting tree. Numerical examples illustrate the proposed approach using three perturbed systems relevant to autonomous vehicle applications, namely a four-state kinematic bicycle, a six-state planar quadrotor, and a nine-state reduced-order three-dimensional quadrotor.


## 精读解读（中文）
### 一、研究动机
针对带界加性扰动的离散时间非线性系统，鲁棒运动规划既需要处理非线性动力学，又需要对全过程安全性与可达性给出严格认证。直接通过集合传播计算后向可达集通常计算代价高且保守，因此需要一种可扩展的树搜索表示，使每个搜索节点都携带可认证的鲁棒后向可达集合。

### 二、技术方案（Method）
提出Zonotope Trees（Z-Trees），从目标状态反向生长搜索树，每条边对应一条标称轨迹及其上的一组zonotope序列，并认证从每个zonotope内任意状态出发，都存在满足约束的控制输入，使系统在所有允许扰动下进入下一个zonotope。为避免直接集合传播，方法采用线性条件并耦合线性化误差上界，证明缩放后的zonotope是真实后向可达集的子集；先通过仿射反馈下的前向可达性初始化集合，再用序贯二次规划细化zonotope生成元长度，随后联合优化生成元长度与控制映射以扩大认证后向可达集，并证明所得树的可靠性。

### 三、结果（Result）
核心结果是建立了Z-Tree的可靠性，即树中每个zonotope和边上的认证条件能够保证带扰动的鲁棒可达性；数值示例覆盖四状态运动学自行车、六状态平面四旋翼和九状态降阶三维四旋翼三个受扰系统，说明该方法可在自动驾驶相关非线性模型上构造认证后向可达树。摘要与预览未报告具体定量指标或基线对比，因此可复现结论主要是理论可靠性与三类系统上的可行性验证。

### 四、结论（Conclusion）
Z-Tree为带扰动非线性离散系统的鲁棒运动规划提供了一种反向可达树框架，用zonotope加线性化误差证书替代直接集合传播，在保留严格认证的同时提升可扩展性，并适用于多种自动驾驶相关动力学模型。其实际效果取决于线性化误差界、zonotope保守性以及SQP联合优化的质量，当前工作稿尚未给出充分的定量对比与复杂度分析。

### 五、方法论与关键技术细节
关键实现细节包括离散时间非线性模型与有界加性扰动假设、缩放zonotope表示、线性条件加线性化误差上界构成的包含性证书、仿射反馈前向可达初始化，以及先优化生成元长度再联合优化生成元长度与控制映射的两阶段SQP流程。可靠性证明是方法的核心理论保障；数值对象为4、6、9状态三个受扰系统。局限在于证书依赖线性化误差界，可能带来保守性与计算开销，且预览未提供超参数、损失函数、复杂度或定量对比信息。
