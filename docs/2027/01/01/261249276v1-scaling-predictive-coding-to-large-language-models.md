# Scaling Predictive Coding to Large Language Models

- 区域：精读区
- 排名：2
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Matteo Forasassi, Chang Qi, Tommaso Salvatori
- 机构：Relational Intelligence, Inc, TU Wien
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49276v1) · [PDF](https://arxiv.org/pdf/2612.49276v1)

## TLDR
This paper enables predictive coding to train large transformer models by rescaling per-layer error precisions and adding heavy-ball momentum for fast convergence, and by storing each layer's nudge response separately (TanPC and ΔPC) to avoid single-precision rounding, thereby pretraining a Qwen3-0.6B language model and a vision transformer to backpropagation-level performance while remaining robust to analog hardware non-idealities.

## Abstract
Predictive coding (PC) is a brain-inspired learning algorithm that approximates gradients by letting the activities of a neural network settle to a minimum of an energy, using only local computations. In deep models, however, this relaxation does not converge in practical time, making predictive coding-based transformers limited to two-layer toy models. We address this by noting that (i) the prediction error of every layer can be weighted by any positive factor without changing the update at convergence, allowing us to set these factors from how much the network amplifies the signal up to each layer, computed with local information; and (ii) heavy-ball momentum allows settling to converge with a number of steps that grows at most linearly with depth, making convergence feasible. However, in single precision, the small changes reaching early layers are still lost to rounding. To this end, we show that (iii) storing the response of each layer to the nudge separately from its activity avoids this, either by solving the linearized problem directly (TanPC) or online, without a frozen copy of the forward pass ($Δ$PC). Both allow the use of PC to pretrain a Qwen3-0.6B language model on 1B tokens to the perplexity of backpropagation, and to train a vision transformer on ImageNet to the same accuracy: by far the largest transformer models trained with PC to date. We also study the performance under hardware non-idealities, and show that this settling also tolerates asynchronous updates, device mismatch, saturation and 3-bit weights.


## 精读解读（中文）
### 一、研究动机
预测编码（PC）通过让网络活动松弛到能量最小来近似反向传播梯度，但其在深层模型中收敛过慢，导致基于PC的Transformer此前只能停留在两层玩具模型，无法扩展到大规模语言模型。本文旨在解决深层PC推理的收敛与单精度数值舍入问题，使PC能够实际训练大规模Transformer。

### 二、技术方案（Method）
方法包含三项关键改进：首先，利用平衡处权重更新不依赖各层精度的性质，按每层信号增益用局部信息设置预测误差权重，将条件数上界压到深度平方；其次，引入重球动量，使松弛步数至多随深度线性增长。针对单精度下早期层微小位移被舍入抹去的问题，提出分离存储每层对nudge响应与活动状态的TanPC和ΔPC：TanPC直接求解线性化问题并冻结前向，ΔPC在线更新状态、不保留冻结前向副本。训练时先以输入钳制得到自由平衡（前向传播），再经小nudge使输出靠近标签并松弛到nudged平衡，最后按能量梯度进行局部权重更新。

### 三、结果（Result）
在双精度下，6块Transformer用50步松弛即可达到反向传播的困惑度，更新与反向传播梯度的余弦保持在0.98以上；在单精度下TanPC和ΔPC显著优于其他PC变体。实验在FineWeb-Edu的1B token上预训练Qwen3-0.6B，困惑度为26.49和26.69，对比反向传播26.38；在ImageNet-1k上训练ViT-Ti/16达到与反向传播相同的top-1准确率。硬件非理想性测试显示，异步更新概率低至0.25时最终困惑度不变，模拟模拟芯片上结合设备失配、饱和和3比特权重时学习结果距理想芯片约16个困惑度点，而物理感知训练为62、反向传播部署为182。

### 四、结论（Conclusion）
本文首次将基于能量松弛的预测编码扩展到大规模Transformer，使PC在语言模型预训练和视觉Transformer训练上达到与反向传播相当的性能，同时保持局部计算和硬件友好性。结果表明，经过精度归一化、动量加速和位移分离存储后，PC推理可在单精度下稳定工作，并对异步更新、器件失配、饱和和低比特权重具有容忍度。

### 五、方法论与关键技术细节
关键分析表明，小nudge下推理近似为线性系统，条件数随层间增益及深度增长，直接导致松弛步数爆炸；精度不改变平衡处更新，因此可由局部增益重标定并以深度平方为界，重球动量进一步把步数降为线性深度。TanPC通过冻结前向状态并独立存储Δx获得精确梯度但破坏时间局部性，ΔPC在线计算导数、无冻结副本，代价是随nudge消失的微小偏差。实验覆盖12块ViT-Ti/16、Qwen3-0.6B、1B token FineWeb-Edu，并考察异步率0.25、设备失配、饱和与3比特权重等硬件约束；主要局限是单精度下仍需位移分离存储，且ΔPC存在小nudge偏差。
