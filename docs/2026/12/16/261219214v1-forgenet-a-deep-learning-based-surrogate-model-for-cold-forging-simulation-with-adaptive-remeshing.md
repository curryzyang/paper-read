# ForgeNet: A Deep Learning-Based Surrogate Model for Cold Forging Simulation With Adaptive Remeshing

- 区域：精读区
- 排名：8
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Sachin Saud, Tulsi Shrestha, Bipin Shrestha, Upendra Gautam, Rabin Kunwar, Susil Chhetri, Rachit Rijal, Brajesh Yadav, Saugat Kafley, Rujal Acharya, Shuvangi Adhikari, Romik Gosai, Ken Igeta, Akio Tanaka, Amit Regmi
- 机构：Accelerated Komputing Pvt. Ltd., godelblock Inc., University of Pittsburgh, Carnegie Mellon University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19214v1) · [PDF](https://arxiv.org/pdf/2612.19214v1)

## TLDR
ForgeNet projects adaptively remeshed cold forging FEM simulations onto a fixed 512×512 grid and trains separate Transolver models for metal/air boundary and von Mises stress prediction, achieving stable isolated rollouts but revealing coupled autoregressive instability as the key open problem.

## Abstract
Cold forging simulation relies on nonlinear FEM to capture large plastic deformations and high contact pressures, but adaptive remeshing breaks the node correspondence that standard sequence models require. We address this by projecting FEM output at every timestep onto a fixed 512 x 512 Eulerian grid via Delaunay triangulation with adaptive alpha-shape filtering and exact barycentric interpolation, converting each remeshed simulation into a temporally consistent spatial sequence.
  On this representation, we train two independent Transolver-based models on cold forging trajectories generated in ANSYS: a node-type model that predicts the binary metal/air activity mask, and a stress model that predicts the equivalent von Mises stress field. We present a framework that combines fixed-grid projection of an adaptively remeshed simulation with a two-model decomposition treating boundary evolution and stress evolution as separate prediction problems. For cold forging surrogates, this combination has not appeared in prior work to our knowledge.
  Prior to full model coupling, isolated autoregressive rollouts demonstrate that both models are highly stable: the node-type model sustains IoU above 0.99 across all 2000 simulation timesteps, and the stress model exhibits bounded MAE drift under 2% of peak observed stress with R^2 value of 0.924. When coupled in full cascade, this stability does not transfer, and the joint rollout degrades within the earlier time steps. We identify this coupled autoregressive instability as the central open problem from this work and outline directions for follow-up investigation.


## 精读解读（中文）
### 一、研究动机
冷锻过程伴随大塑性变形与高接触压力，需依赖非线性有限元模拟，但自适应重划分网格会反复重建拓扑，破坏节点身份在时间步间的一致性，使常规基于网格的序列模型难以直接进行逐步场预测。现有金属成形代理模型多输出标量或仅预测终态，或假设网格固定不变，回避了重划分带来的拓扑变化问题，因此亟需一种能在自适应重划分条件下保持时间一致性的全物理场代理建模框架。

### 二、技术方案（Method）
基于 ANSYS 2025 R2 生成 12 组 2D 轴对称冷锻瞬态模拟（AISI8620 材料、非线性各向同性幂律硬化、无摩擦接触、上模下行 138 mm、隐式求解 2000 个时间步，并通过 User Defined Results 导出各节点 X/Y 坐标、等效 von Mises 应力与总变形；坯料上缘设置 5–15 mm 圆角或 8–13 mm 倒角以覆盖不同几何与接触工况）。在每一时间步对活动节点做 Delaunay 三角化，采用全局一致的 alpha-shape 阈值滤除边界外的三角形以确定物理域边界，再用精确重心插值将节点场量投影到固定 512×512 欧拉网格，从而把重划分模拟转化为时间一致的空间序列。在该表征上独立训练两个 Transolver 神经算子模型：节点类型模型预测金属/空气二值活动掩膜，应力模型预测等效 von Mises 应力场；Transolver 通过物理注意力将节点分组为 S 个可学习切片，把复杂度由 O(N²) 降至 O(S²)。训练中按 Pfaff 等人的思路向应力输入注入标定高斯噪声以增强多步滚动稳定性，推理时采用自回归滚动，并可将掩膜模型与应力模型级联构成完整预测流程。

### 三、结果（Result）
在未级联的独立自回归滚动中，两个模型均表现出很高稳定性：节点类型模型在全部 2000 个时间步上保持 IoU 高于 0.99，应力模型的 MAE 漂移有界且低于观测峰值应力的 2%，R² 达到 0.924。但在完整级联联合滚动时这种稳定性并未传递，联合预测在较早时间步即出现明显退化，表明耦合自回归不稳定性是本工作的核心未解问题。

### 四、结论（Conclusion）
所提出的固定网格投影加双模型分解框架首次将自适应重划分冷锻模拟成功转化为时间一致的学习问题，证明边界演化与应力演化可分别由独立 Transolver 代理模型稳定学习，为冷锻全瞬态场代理建模提供了可行路径。但掩膜与应力模型级联后的误差累积与耦合失稳仍需后续研究，作者据此将其列为主要开放问题并给出后续调查方向。

### 五、方法论与关键技术细节
关键实现点包括：仅使用 12 组二维轴对称模拟、每组 2000 步，数据规模偏小且局限于 2D 轴对称与无摩擦理想化边界条件；固定 512×512 欧拉网格配合 Delaunay 三角化、全局一致的 alpha-shape 边界筛选和精确重心插值，避免 alpha 阈值随时间抖动；材料模型为 σf=σY+K εp^n（σY≈385 MPa、K=510 MPa、n=0.22，文中弹性模量记为 200 MPa，疑为笔误）；训练时对应力输入施加标定高斯噪声以模拟自身滚动误差、提升自回归鲁棒性；Transolver 以切片注意力控制复杂度；局限性在于尚未引入物理守恒约束、未验证跨几何外推能力，且级联耦合滚动在早期时间步失效。
