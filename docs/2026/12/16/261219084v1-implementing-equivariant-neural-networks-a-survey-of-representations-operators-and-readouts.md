# Implementing Equivariant Neural Networks: A Survey of Representations, Operators, and Readouts

- 区域：精读区
- 排名：1
- 匹配度：5.1/10
- 来源：arxiv
- 作者：Mingzhe Xuan
- 机构：University of Science and Technology of China
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19084v1) · [PDF](https://arxiv.org/pdf/2612.19084v1)

## TLDR
This survey provides a unified mathematical account of equivariant neural networks by organizing them into feature representations, admissible equivariant operators, readout maps, and numerical realizations, clarifying which implementation differences are merely coordinate choices versus genuine restrictions and how to compare expressivity, recoverable outputs, and computational cost.

## Abstract
Equivariant neural networks encode how predictions must change when an input is transformed. Their implementations nevertheless differ in a more consequential respect: which geometric information they store, which interactions they permit, and which outputs they can recover. This survey develops a mathematical account of these choices, emphasizing three-dimensional geometry while connecting Euclidean point clouds to group signals and fields on manifolds. We organize the subject around feature representations, equivariant operators, and readout maps, and use this organization to relate invariant and scalar--vector networks, irreducible and Cartesian tensor networks, group convolutions, local frames, geometric algebras, and implicit directional fields. Throughout, we distinguish equivalent coordinate realizations from restricted operator families, exact continuous constructions from their discretizations, and equivariant outputs from additional physical properties such as conservativity. Low-order decompositions and symmetric configurations expose differences that architectural names can obscure. A common account of angular bandwidth, multiplicity, body order, output size, and numerical error then supplies conditions for meaningful comparisons of expressivity and computational cost. Elementary defect bounds and a reproducible quadrature study illustrate how finite implementations depart from continuous equivariance. The aim is to make the mathematics sufficiently explicit to guide implementation without identifying equivariance alone with information preservation, universality, or efficiency.


## 精读解读（中文）
### 一、研究动机
等变神经网络虽统一刻画了输入变换下预测应如何变化，但不同实现在存储何种几何信息、允许何种相互作用以及能恢复何种输出上差异显著，且常被架构名称掩盖。论文因此需要建立面向三维几何的显式数学框架，区分等价坐标实现与受限算子族、连续构造与离散实现、输出等变性与保守性等额外物理性质，从而支撑可复现的实现与比较。

### 二、技术方案（Method）
论文围绕特征表示、等变算子、读出映射和数值实现四个层次组织综述，覆盖点云、图、群上的信号及流形场，并将不变/scalar--vector网络、不可约与笛卡尔张量网络、群卷积、局部标架、几何代数和隐式方向场放在统一表示论记号下比较。作者把方法拆分为架构、算子族与计算策略三个层级，明确每类的输入对称群、特征载体、核心更新、等变论证、输出接口和局限，并以角带宽、重数、体阶、输出尺寸和数值误差建立表达力与计算成本的共同比较口径。文中还用四面体邻域示例、初等缺陷界和可复现求积实验，说明有限实现如何偏离连续等变性。

### 三、结果（Result）
综述揭示低阶分解和对称构型会暴露架构名称下的关键差异：四面体邻域的一阶向量和为零，但三阶方向矩给出非零三次调和响应，说明向量和造成信息损失而中心向量为零可能是对称性所迫。相同不可约表示可在允许相互作用、输出空间和计算策略上不同，笛卡尔矩阵可不引入新几何表示而编码不可约系数，方向相关标量可含高频但未必能独立控制每个系数，等变向量头也可能不是任何能量的梯度。受控求积实验进一步表明离散采样会引入等变性数值误差，且该实验只隔离数值等变误差而非训练架构基准。

### 四、结论（Conclusion）
等变性本身不等同于信息保持、通用性、物理保守性或计算效率；一个实现必须同时交代特征载体、允许的等变算子、读出映射及其数值离散方式。对表达力与计算成本的比较应在输出空间、算子族和误差容限等前提一致时进行，否则运行时间差异只是不同模型族之间的权衡，而不是算法改进。

### 五、方法论与关键技术细节
关键实现细节包括对SO(3)与O(3)、极向量与轴向量及宇称/手性的选择，实与复球谐及系数列和求值列的约定转换，以及耦合张量需随基变换同步转换；切割半径、近邻排序、碰撞和周期性边界条件也会在神经层之前破坏等变性。比较参数应统一角带宽L、重数、体阶、每通道输出维数和目标误差，并注意带限流形信号与旋转群信号在维度上的不同增长。论文属于主题式结构化叙事综述而非穷尽数据库检索或基准荟萃分析；求积实验不涉及训练模型，且文献截止日期为2026年11月4日，这些构成其证据边界。
