# Scaling Parallel Spiking Language Models on WikiText-2: Benchmarking StateLeaky and Two Higher-Order Extensions

- 区域：精读区
- 排名：8
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Glenn Grant Richards, Aidan Pinero, Jose Antonio Alvarez
- 机构：UC Santa Cruz
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06446v1) · [PDF](https://arxiv.org/pdf/2612.06446v1)

## TLDR
This paper benchmarks StateLeaky, a parallelizable reset-free spiking LIF layer, and two higher-order variants against parameter-matched Transformer and GRU baselines on WikiText-2, finding that StateLeaky is competitive at small scale and much more robust to longer contexts than the Transformer but is not improved by the proposed extensions and remains a fixed-budget rather than converged comparison.

## Abstract
Spiking neural networks (SNNs) promise sparse, event-driven computation, but training them on language has been limited by sequential backpropagation through time. StateLeaky, a reset-free leaky integrate-and-fire layer that trains as a parallel convolution, removes this bottleneck. We benchmark it on WikiText-2 against parameter-matched Transformer and GRU baselines, and we add two parallelizable extensions: ComplexStateLeaky, which uses oscillatory complex eigenvalues, and SecondOrderStateLeaky, which cascades two leaky filters and reads out both states. A grid of 109 runs covers three model sizes (1.9M to 17.5M parameters), five context lengths (128 to 2048), and two ablations under an identical 40M-token budget. At the small scale, StateLeaky trails the GRU by 49 test perplexity points and the Transformer by about 2 points at context 512, but it degrades by 7% from context 128 to 2048 while the Transformer degrades by 50%. Neither extension improved on StateLeaky. The dual-state readout was the best second-order design, and zero-frequency initialization restored StateLeaky-level quality for the complex model. Estimated energy per token is 13% to 18% below the Transformer, mostly because the sequence mixer is cheaper, not because of spike sparsity. Models were still improving when the budget ended, so all findings are fixed-budget comparisons rather than converged results.


## 精读解读（中文）
### 一、研究动机
脉冲神经网络在语言建模上受限于LIF神经元的复位与阈值耦合，训练需逐步沿时间反向传播，成本随序列长度线性增长。StateLeaky通过训练时去掉复位项，把膜电位更新变成可并行的线性时不变卷积，从而消除该瓶颈，但此前只在TinyStories上验证。本文要在WikiText-2上将其与参数量匹配的Transformer和GRU系统对比，并检验两种仍可并行训练的高阶时序扩展能否提升质量。

### 二、技术方案（Method）
作者用PyTorch以FFT因果卷积实现StateLeaky、ComplexStateLeaky和SecondOrderStateLeaky，并与逐步递归形式核对。StateLeaky的卷积核为β^k；ComplexStateLeaky将实衰减替换为复特征值β_c e^{iω_c}，实部对应β_c^k cos(ω_c k)的阻尼振荡核；SecondOrderStateLeaky级联两层漏积分滤波器，卷积核为Σα^mβ^{k-m}，并比较dual、single和cascade三种读出。所有模型共享Pre-LayerNorm残差骨架，每块为序列混合器加两层GELU前馈网络，嵌入与输出头绑定，通过调整前馈宽度做参数匹配。数据为WikiText-2 raw和8192词表byte-level BPE，统一40M token预算、AdamW峰值学习率1e-3、权重衰减0.01、dropout 0.1、梯度裁剪1.0；网格共109次运行，覆盖1.9M至17.5M参数、上下文128至2048及两组消融。

### 三、结果（Result）
Small规模T=512时，StateLeaky测试困惑度为137.07，略高于Transformer的134.83，但远差于GRU的88.17；Tiny规模下StateLeaky为175.76，优于Transformer的186.29，而Medium规模为121.43，落后Transformer的114.11，说明Transformer随规模改善更快。上下文从128增至2048时，StateLeaky仅从134.3恶化到144.0，约7%，而Transformer约恶化50%，表现出更平缓的长上下文退化。两种扩展均未超过StateLeaky：ComplexSL log初始化为155.59，SecondOrderSL dual读出为144.61；但零频率初始化使ComplexSL恢复到135.97，dual是二阶设计中最佳，仍比StateLeaky差7.5点。估计每token能耗比Transformer低13%至18%，主要来自更便宜的序列混合器而非脉冲稀疏性。

### 四、结论（Conclusion）
在固定40M token预算下，StateLeaky在中等上下文可与参数匹配的Transformer竞争，并随上下文增长表现出更稳健的退化趋势，但Transformer的缩放斜率更优，且GRU在所有规模上困惑度最低。复特征值振荡和二阶滤波两种扩展没有带来整体质量提升，其中零频率初始化可消除复模型的初始性能损失，dual读出是二阶模型的最佳设计。由于所有模型在预算结束时仍在改善，这些排序应视为固定预算比较而非收敛结论；后续需更长训练、固定目标位置的滑动窗口评测、隔离硬件计时与能耗，并测试带复位的推理动力学。

### 五、方法论与关键技术细节
实现上用FFT因果卷积并零填充到至少2T−1，训练复杂度约O(TC log T)，推理递归形式每token约O(C)；阈值梯度采用fast-sigmoid替代梯度，θ=1、k=25。每通道衰减经sigmoid参数化，时间常数按对数间隔从2步到min(T,512)步初始化；复模型频率采用log、uniform或zero初始化，二阶模型α时间常数从1.5到16步初始化。能耗为45 nm工艺下的操作计数估计，E_AC=0.9 pJ、E_MAC=4.6 pJ，并非实测GPU能耗；脉冲模型测试集发放率约0.369至0.404。局限包括Tiny和Medium仅单种子、缩放斜率只用三个规模、上下文评测改变评分目标集合、吞吐量在共享GPU并发任务下测得，以及未逐模型调参且未测试带复位推理。
