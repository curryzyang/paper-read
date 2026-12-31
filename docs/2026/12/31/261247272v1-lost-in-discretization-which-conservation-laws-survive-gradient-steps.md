# Lost in Discretization: Which Conservation Laws Survive Gradient Steps?

- 区域：精读区
- 排名：3
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Jinran Yi, Lei You
- 机构：Technical University of Denmark, University of Southern Denmark, The University of Tokyo
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47272v1) · [PDF](https://arxiv.org/pdf/2612.47272v1)

## TLDR
This paper completely classifies the local conservation laws of deep linear and related networks, showing that gradient flow preserves all balance-determined quantities while finite gradient steps, momentum, weight decay, and ReLU/transformer structure retain only restricted subsets—often only constants—depending on layer widths and rank conditions.

## Abstract
Gradient flow on a deep linear network preserves the Gram differences between adjacent layers, called balances. We prove that the balances determine every continuous local conservation law common to all smooth losses on the product wherever the balance map has maximal differential rank. This holds at arbitrary depth when all hidden widths are at least two and the input and output are not both scalar. For the same widths, only layers wider than their two neighbors combined can contribute laws shared by all sufficiently small gradient steps. At equal widths every such law is locally constant. Momentum changes which laws survive. A heavy ball step with any learning rate multiplies certain skew-symmetric combinations of the weights and the momentum by a constant factor, while Nesterov momentum keeps nothing at equal widths of at least two. For general networks, two rank conditions at a single point yield complete lists for all these rules. At generic weights we obtain these lists for transformers of any depth with multi-head attention, residual connections and RMS normalization with or without trained gains, under mild assumptions on widths and activation, and Lean 4 verifies them. For ReLU networks of any depth, we determine the laws of flow and steps under conditions that hold with probability tending to one in random networks as their common hidden width grows. For linear networks with all widths at least two and squared loss, both classifications also follow from invariance under every adjacent exchange in one epoch of a large generic dataset, for all nearby starts along a common sequence of vanishing durations. In two passes over handwritten digits with a 3-7-3-3 network, redistributing a fixed time per image moves the endpoint in 18 independent directions under flow and 45 under steps. With m equal steps per presentation, the 27 extra singular values decay as 1/m.


## 精读解读（中文）
### 一、研究动机
梯度流分析常假设深度线性网络相邻层保持平衡（相邻层 Gram 差守恒），但实际训练采用有限步，离散化后哪些守恒律存活尚不清楚；此前完整性结果只覆盖两个因子的情形，更深网络中是否存在跨多层的额外守恒律以及动量如何改变守恒律仍待回答。

### 二、技术方案（Method）
论文把守恒律定义为对所有光滑损失都成立的局部连续不变量，将流动写为权重速度场 Y_H = DF(W)^* H（H 为任意控制矩阵），并用所有迭代李括号在切空间中的秩来判定可达方向；对于同步梯度步，研究 T_H(W) = W + Y_H(W)，利用二阶漂移公式 C(T_{tH}(W)) = C(W) + t^2 Q_H(W) 以及平衡映射 C 的微分秩和平面坐标 S_i = im M_i 的秩条件给出完整列表；随后按激活单元链归约到任意深度 ReLU 网络，用解析网络在单点满足的两个秩条件推广到含多头注意力、残差连接与 RMS 归一化的 Transformer，并用 Lean 4 形式化验证相关定理；最后在 3-7-3-3 网络的双遍手写数字实验中比较流与步的终点奇异方向。

### 三、结果（Result）
在隐藏宽度至少为 2 且输入输出不同时为标量的线性网络中，流的独立局部守恒律数为 R = Σ_i [b(n_i) − b(h_i)]，步的独立守恒律数为 R_step = Σ_i k_i h_i，其中 k_i = n_{i−1} + n_{i+1}、h_i = (n_i − k_i)_+、b(n) = n(n+1)/2，丢失的约束为 R − R_step = Σ_i b(min(n_i, k_i))；等宽网络在有限步下不留任何非恒定局部律。重球动量保留平衡量的斜对称对应物，并在每一步乘以恒定因子，而 Nesterov 动量在等宽至少为 2 时不保留任何律；Transformer 在泛型权重下流只保留单个头的平衡，重球保留每个查询—键与值—输出对的斜矩阵外加一个跨层残差矩阵，梯度步与 Nesterov 则不留任何律。3-7-3-3 手写数字两遍实验中，固定每张图像总时间并重新分配时终点在流下沿 18 个独立方向移动、在步下沿 45 个方向移动，固定预测器时分别为 9 与 36，且每张图像 m 个等步时 27 个额外奇异值按 1/m 衰减。

### 四、结论（Conclusion）
论文给出了深度线性网络守恒律的完整刻画：在任意深度下，只要平衡映射达到最大微分秩，平衡量就决定了所有连续局部守恒律；有限步离散化会严格减少守恒律，只有宽度大于两个邻居之和的隐藏层才能贡献非平凡步守恒律，等宽网络的全部平衡律消失。动量改变存活律的集合，Transformer 与 ReLU 网络也有相应完整列表，并部分由 Lean 4 验证；这为理解实际优化器与网络结构的隐式偏好提供了可检验的分类。

### 五、方法论与关键技术细节
关键设定是平衡量 C_i = W_i W_i^T − W_{i+1}^T W_{i+1}、M_i = [W_i, W_{i+1}^T] 与 S_i = im M_i，以及两个秩条件（DC 的最大秩与 M_i 满列秩）在单点成立即可给出泛型完整列表；测试单个有限步需对单例平方损失取 H = η(y − F(W)x)x^T 以覆盖任意秩一控制，而流动律只需梯度张成；Transformer 证明依赖对权重的解析性和宽度上的温和假设，ReLU 结论依赖随机网络宽度增大时条件以概率趋于 1 成立。局限性包括宽度为 1 的边界情形（两个标量端或标量隐藏层）尚未解决、Transformer 与 ReLU 结果的正则性或概率性前提，以及样本序不变性推导需要平方损失、足够多泛型样本和持续时间趋于零的序列；复杂度与计数参数为 N = Σ_i n_i n_{i−1}、D = N − R，步分类最多保留 Σ_i k_i h_i 个平面坐标。
