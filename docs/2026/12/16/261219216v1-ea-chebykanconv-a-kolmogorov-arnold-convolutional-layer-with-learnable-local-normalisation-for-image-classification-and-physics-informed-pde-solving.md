# EA-ChebyKANConv: A Kolmogorov--Arnold Convolutional Layer with Learnable Local Normalisation for Image Classification and Physics-Informed PDE Solving

- 区域：精读区
- 排名：2
- 匹配度：4.6/10
- 来源：arxiv
- 作者：E. Simon Njitchoua, H. Donfack, P. Njionou Sadjang
- 机构：University of Douala, University of Bamenda
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19216v1) · [PDF](https://arxiv.org/pdf/2612.19216v1)

## TLDR
The paper proposes **EA-ChebyKANConv**, a local convolutional Kolmogorov–Arnold layer that represents neighborhood components via learnably normalized Chebyshev polynomial expansions and trainable aggregation, achieving improved image-classification performance with fewer parameters than dense ChebyKAN while also enabling a PICN-based variant for physics-informed PDE solving.

## Abstract
We present \texttt{EA-ChebyKANConv}, a local convolutional layer that improves \texttt{ChebyKAN} by representing the univariate transformations associated with the components of a neighbourhood by finite expansions in Chebyshev polynomials of the first kind. Each component is normalised by a learnable shift and scale, then projected onto the polynomial basis; the contributions are aggregated by means of trainable coefficients. We establish the tensor formulation of the layer and analyse its additive structure, its parameter cost and its main numerical properties, showing how this parameterisation improves image classification performance while reducing the parameter cost compared with the dense \texttt{ChebyKAN} baseline (see subsubsection~\ref{subsubsec:results}, \emph{Results and discussion}). The method is positioned with respect to Chebyshev-based KANs, convolutional KANs and existing physics-informed networks, from which it differs by its local convolutional parameterisation. Its evaluation is considered in two complementary but independent settings: image classification on Fashion-MNIST and EuroSAT, on the one hand, and the solution of partial differential equations, on the other. For this second setting, we define an experimental variant, \texttt{EA-ChebyKANConv-PICN}, which integrates \texttt{EA-ChebyKANConv} into the generator module of the Physics-Informed ConvNet while preserving the fixed differential operators and the interpolation mechanism of the reference PICN.


## 精读解读（中文）
### 一、研究动机
经典卷积在激活前仍是局部线性算子，而KAN通过可学习单变量函数提供非线性连接表达；现有KAN卷积多采用样条参数化，缺少将Chebyshev多项式基与局部卷积、可学习归一化结合的系统定义与评估。本文旨在构建一种Chebyshev基的Kolmogorov–Arnold型局部卷积层，在降低参数成本的同时提升图像分类表现，并探索其在物理信息PDE求解中的可集成性。

### 二、技术方案（Method）
EA-ChebyKANConv从输入中提取局部邻域并将其分量展开；每个邻域分量先经可学习的平移与缩放归一化，再用第一类Chebyshev多项式有限展开投影，并通过可训练系数聚合各分量贡献形成局部卷积输出。作者给出该层的张量形式，分析其加性结构、零次项系数、参数成本与计算代价；在PDE设置中定义EA-ChebyKANConv-PICN，仅将EA-ChebyKANConv替换进PICN的生成器模块，同时保留参考PICN的固定差分算子与双线性插值机制。

### 三、结果（Result）
摘要报告该参数化在Fashion-MNIST与EuroSAT图像分类上相较稠密ChebyKAN基线提升了分类性能，并降低了参数成本；但所给预览未包含具体准确率、参数量或消融数值，因此只能将上述结论视为论文摘要层面的定性结果。PDE侧的结果是定义了可集成的EA-ChebyKANConv-PICN变体，并保持PICN原有微分算子与插值流程不变。

### 四、结论（Conclusion）
EA-ChebyKANConv提供了一种以第一类Chebyshev多项式展开和逐分量可学习归一化为核心的局部KAN卷积参数化，能够在摘要层面实现优于稠密ChebyKAN基线的分类表现并减少参数成本。其PICN集成表明该层可嵌入物理信息卷积框架，但论文将该变体定位为实验性集成而非独立的第二项架构贡献。

### 五、方法论与关键技术细节
关键实现点包括：Chebyshev多项式可在[-1,1]上用三项递推稳定求值，基函数满足加权正交性且|T_k(x)|≤1，但导数上界随阶数增长，数值裁剪在饱和边界可能局部消除梯度。需注意正交性是加权内积性质，不意味着图像激活服从该测度或学习系数统计独立；层分析覆盖加性结构、零次项、参数与计算成本。实验比较需控制整体架构、数据划分、增强、随机种子、训练预算与硬件条件，Bodner等已发表结果仅作文献参照而非替代自有测量；EA-ChebyKANConv-PICN只修改PICN生成器，保留固定差分算子与双线性插值。
