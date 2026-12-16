# Surya 2.0: Beyond 3 Million Tokens - A Multimodal Foundation Model for Full Resolution Heliophysics

- 区域：精读区
- 排名：7
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Sujit Roy, Johannes Schmude, Ata Akbari Asanjan, Thorsten Kurth, Rohit Lal, Kshitiz Mandal, Vishal Gaur, Harris Abdul Majid, Nikolaos Dionelis, Berkay Aydin, Himanshu Patil, Andrés Muñoz-Jaramillo, Campbell Watson, Juan Bernabe-Moreno, Manil Maskey, Rahul Ramachandran
- 机构：IBM Research, Southwest Research Institute, Georgia State University, University of Alabama in Huntsville, Universities Space Research Association, NVIDIA Corporation, University of Edinburgh, NASA MSFC
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19091v1) · [PDF](https://arxiv.org/pdf/2612.19091v1)

## TLDR
Surya 2.0 is the first full-resolution heliophysics vision foundation model, trained on ~15 years (257 TB) of native 4K SDO multimodal solar data with 13 independent channels and a Random-Fourier-Projection-enhanced MultiMAE objective, scaling context beyond 3 million tokens and achieving strong label-efficient zero-shot and downstream performance.

## Abstract
Context length remains a fundamental bottleneck for vision foundation models operating on high-resolution imagery. Current architectures rarely exceed 1M tokens, forcing practitioners to downsample inputs at the cost of fine-grained spatial information. This limitation is particularly acute in heliophysics, where satellite instruments record full-disk solar observations at native $4096 \times 4096$ resolution across $13$ channels, and downsampling discards the small-scale magnetic structures and localized dynamics critical to understanding solar phenomena. In this work, we present the first vision foundation model for heliophysics trained at native 4K resolution on approximately $15$ years of multimodal solar data ($257$ TB) spanning eight extreme ultraviolet channels and five magnetic field and velocity products from the Solar Dynamics Observatory (SDO). We adapt MultiMAE with a dual-view formulation: $25\%$ of tokens are observed directly, while the remaining $75\%$ are replaced with fixed Gaussian random Fourier projections that act as structured non-invertible frequency views of the masked content. Using two-way parallelism with FP8 mixed precision, we scale the attended sequence to $>3$ million tokens at $8 \times 8$ patch size, a $3\times$ advance over prior work, and demonstrate strong scaling efficiency up to $1024$ GPUs across five hardware configurations (pretraining itself uses $128$ GPUs), with an architecture capable of processing sequences exceeding $10$M tokens. The learned representations achieve strong zero-shot reconstruction across masking ratios up to $90\%$ and full missing-modality scenarios. On four SuryaBench downstream tasks (active region segmentation, flare forecasting, EVE irradiance, and solar wind) with a frozen encoder, one input channel and $10\%$ of the labels, we achieve the best mean on every metric against existing baselines.


## 精读解读（中文）
### 一、研究动机
高分辨率视觉基础模型受上下文长度瓶颈限制，现有架构通常不超过100万token，被迫下采样并丢失细粒度空间信息；在太阳物理中，SDO全盘观测原生为4096×4096、13通道，下采样会抹去驱动耀斑和日冕物质抛射的小尺度磁场结构与局地动力学。已有太阳基础模型多采用降采样、粗patch或将13通道堆叠为单一张量，难以保留跨模态瞬时物理依赖并支持灵活的逐通道分析，因此需要原生4K、多模态、超长上下文的太阳物理基础模型。

### 二、技术方案（Method）
方法以约15年、257 TB的SDO多模态数据为输入，将8个AIA极紫外通道与5个HMI磁场/速度产品视为13个独立模态，每个模态以8×8 patch独立分块并经通道适配器送入共享ViT，输入为13×4096×4096、12分钟cadence的共配准快照。训练采用改进MultiMAE的双视图重构：每个patch以ρ=0.25概率使用可学习线性可见嵌入，以0.75概率替换为固定高斯随机傅里叶投影RFP，即对原始patch向量z计算u=zB后取sin/cos(2πu)，B初始化后固定、σ=10，并加入共享二维傅里叶位置编码；解码器在混合视图token序列上以MSE重建原图，迫使编码器整合跨模态与空间上下文而非逐token反演。为支撑超过300万token的注意力序列，使用特征并行与序列并行相结合的两路模型并行及FP8混合精度，预训练在128块GPU上完成，并验证可扩展到1024块GPU和五种硬件配置。

### 三、结果（Result）
模型在8×8 patch、原生4096×4096输入下将受关注序列扩展到超过300万token，较先前工作提升3倍，架构可处理超过1000万token的序列，并展示到1024块GPU的良好扩展效率。学习到的表示在最高90%掩码比例及完整模态缺失场景下仍具强零样本重建能力，可高保真恢复噪声较大的HMI磁图；RFP消融在全部13个模态上相对标准MultiMAE预训练均有一致增益。在SuryaBench的四项下游任务（活动区分割、耀斑预报、EVE辐照度、太阳风）中，冻结编码器、仅用1个输入通道和10%标签时，所有指标均值均优于现有基线。

### 四、结论（Conclusion）
Surya 2.0是首个在原生4K分辨率、超过300万token上下文下训练的太阳物理视觉基础模型，通过逐通道独立模态、RFP双视图重构和两路模型并行，在不牺牲全盘高分辨率细节的前提下实现跨模态表示学习与大规模扩展。结果表明，该方法可在极少标签和单通道输入下取得优于基线的下游迁移性能，并能稳健应对高掩码与传感器缺失，为太阳活动精细结构建模和空间天气应用提供了可复用的基础模型范式。

### 五、方法论与关键技术细节
数据为SDO AIA 8通道与HMI 5通道的13×4096×4096共配准快照，原生约0.6角秒/像素、12分钟cadence，总量约257 TB、覆盖约15年；patch尺寸8×8使序列长度超过3M，patch从16×16缩小到8×8会使序列长约增至4倍，带来显著显存与计算压力。RFP中随机矩阵B按N(0,σ²I)初始化后固定，m=D/2，σ=10使映射处于强非可逆区间，无额外可学习参数，并与可学习可见嵌入共享二维傅里叶位置编码；训练目标为MSE重建，可见/ RFP视图选择按patch独立随机采样且ρ=0.25。实现上采用特征并行和序列并行、FP8混合精度与通道独立适配器，预训练用128 GPU并测试至1024 GPU；局限包括RFP为固定随机且非可逆的压缩视图、无法逐token精确恢复、模型聚焦单帧瞬时表示而非自回归时序建模，超长序列仍依赖大规模分布式训练资源。
