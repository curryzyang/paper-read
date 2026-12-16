# One-Shot Collaborative Learning via Generative Data Synthesis

- 区域：精读区
- 排名：6
- 匹配度：4.2/10
- 来源：arxiv
- 作者：William Weijia Zheng, Hang Liu, Ying-Jun Angela Zhang
- 机构：The Chinese University of Hong Kong, University of Macau
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23079v1) · [PDF](https://arxiv.org/pdf/2612.23079v1)

## TLDR
The paper proposes a communication-efficient one-shot collaborative learning method in which each client uploads a locally trained generative model, and the server selectively synthesizes and mixes training samples by minimizing feature-domain Fréchet Distance to match the true data distribution for downstream centralized training, outperforming existing baselines especially under heterogeneous data.

## Abstract
Deep learning requires large volumes of training data, which are often distributively acquired across edge devices, IoT sensors, and other data-generating or collecting clients. To alleviate the substantial communication overhead associated with repeated data or model uploading, one-shot collaborative learning (CL) has emerged as a promising paradigm. Existing one-shot CL methods typically upload either locally trained models or local predictors for server-side aggregation, which may suffer from insufficient representation of local data or high sensitivity to data heterogeneity. In this work, we argue that representations of local data distributions can provide sufficient information for the server to synthesize training samples and perform downstream learning. Motivated by this, we propose a communication-efficient one-shot CL approach in which each client uploads a locally trained parametric generator, and the server selectively synthesizes a training dataset for downstream centralized training. We show that the downstream learning performance is governed by the Wasserstein distance between the true and synthetic data distributions, and we develop a data-mixing algorithm to optimize the mixing proportions of samples synthesized by individual generators by minimizing the feature-domain Fréchet Distance (FD), which serves as a tractable surrogate for distribution matching. Experiments on real-world image-classification datasets demonstrate that the proposed approach outperforms existing baselines, particularly under heterogeneous data distributions.


## 精读解读（中文）
### 一、研究动机
深度学习数据常分散在边缘设备和传感器等客户端，而联邦学习等迭代式协作学习需要反复上传模型更新，通信开销大且对数据异构敏感。现有一次性协作学习多上传局部模型或预测器，这些对象只是任务相关的间接替代，难以充分表达本地数据分布，尤其在非独立同分布数据下容易失真。作者因此主张客户端应上传可复用的本地数据分布表示，使服务器能够合成训练样本并集中训练下游模型。

### 二、技术方案（Method）
每个客户端在本地私有数据上独立训练一个参数化生成器，并在唯一一次通信中上传该生成器及紧凑特征摘要；服务器将客户端—类别生成单元作为候选数据源，选择性合成全局训练集并集中训练一个紧凑下游模型。核心模块是数据混合算法：服务器以各生成单元的混合比例为决策变量，最小化真实数据与合成数据在固定特征空间中的 Fréchet Distance，作为分布匹配的可处理代理。离线算法在已有足够准确的各生成单元特征统计时求解凸的 FD 最小化问题并达到全局最优；在线算法则交错执行样本生成、特征统计估计和 FD 最小化，以减少对全部生成单元进行昂贵预采样的需求。理论分析针对一般 Lipschitz 下游训练损失建立泛化风险界，说明合成数据训练模型与理想集中数据模型的最优性差距受真实分布与合成分布之间的 Wasserstein 距离控制。

### 三、结果（Result）
在真实世界图像分类数据集上的实验表明，所提方法优于现有一站式协作学习基线，并在数据分布异构更严重时表现出更明显的优势，同时保持了较好的稳定性。论文报告的核心可复现结论是：通过 FD 优化各生成单元的混合比例，可以比简单按本地数据量比例采样更有效地逼近全局分布；离线与在线合成算法分别提供统计最优性和可扩展性之间的权衡。摘要与预览未给出具体准确率数值或通信量数值，因此不能据此复述具体指标。

### 四、结论（Conclusion）
该工作将一次性协作学习的通信对象从局部模型或预测器转变为本地生成器，把问题从模型融合转化为服务器端的选择性数据合成与分布匹配。其结论是：在上传一次生成器和紧凑特征摘要后，服务器可通过 FD 引导的混合优化合成训练集，使下游集中训练性能接近集中式学习，并在异构数据下优于现有一次性基线。该方法在不共享原始数据、不需要公共数据且部署模型规模为 O(1) 的意义上具有通信效率和架构灵活性。

### 五、方法论与关键技术细节
关键实现点是客户端独立训练生成模型并一次上传，服务器以客户端—类别生成单元为混合对象，在固定特征空间中用一阶和二阶矩拟合高斯分布来计算 FD，并优化混合比例；离线问题为凸问题，在线算法通过自适应估计局部特征统计并动态控制采样，保持渐近最优性。理论先验是下游泛化差距由真实与合成分布的 Wasserstein 距离控制，FD 仅作为可处理的替代指标。约束与局限性包括：客户端需具备训练生成模型的计算资源；生成器质量、本地数据偏斜和噪声会直接影响合成分布；FD 匹配的是特征域前两阶矩而非精确分布；在线算法是渐近最优且需要采样估计；论文摘要未给出具体超参数、特征网络结构和实验数值指标。
