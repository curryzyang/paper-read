# Asymmetric 2D Transform-Coding Autoencoders for Low-Compute LLM Weight Compression

- 区域：精读区
- 排名：7
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Harsh Kumar
- 机构：Indian Institute of Science
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23087v1) · [PDF](https://arxiv.org/pdf/2612.23087v1)

## TLDR
The paper proposes 2D-TCAE, an asymmetric, single shared 2D transform-coding autoencoder for LLM weight compression that preserves all 64 transformed dimensions per 8×8 tile and uses a tiny 4,784-parameter codec with an 8.0-MAC/weight online decoder, bridging the gap between learned neural weight codecs and hardware-friendly INT8/INT4 quantization.

## Abstract
Compressing the weights of Large Language Models (LLMs) with learned autoencoders promises a single tiny shared codec instead of per-layer codebooks or heavy matrix factorizations. However, we identify two barriers that limit naive weight autoencoders: (1) continuous dimensionality-reducing bottlenecks (2x latent reduction in FP16) hit an information-theoretic approx 3.01 dB Signal-to-Noise Ratio (SNR) ceiling because trained LLM weight tiles are locally near-white rather than low-pass like natural images; and (2) standard Conv2d/ConvTranspose2d codecs require hundreds of multiply-accumulate operations (MACs) per reconstructed weight, making dequantization far costlier than microscaling formats such as MXFP6.
  We propose 2D-TCAE (2D Transform-Coding Autoencoder), an asymmetric single-codec architecture shared across all target linear layers of an LLM. Offline, a depthwise-separable 2D Conv encoder (98.5 MACs/weight) predicts residual outlier-smoothing corrections around an orthogonal 4x4 Walsh--Hadamard backbone over 8x8 weight tiles (64 dimensions preserved), trained under Straight-Through Estimator (STE) quantization and variance-normalized NMSE loss. Online, a lightweight split-matrix nonlinear decoder combines grouped 1x1 convolutions, SiLU activation, a zero-MAC cross-group transpose shuffle, and the inverse 4x4 Hadamard transform in only 8.0 MACs/weight (of which 4.0 are multiply-free additions) using fewer than 5K codec parameters (4,784 trainable parameters) for the entire model. Across INT8 (8.25 BPW) and packed INT4 (4.25 BPW) regimes, 2D-TCAE bridges the gap between neural weight codecs and fast hardware-friendly quantization.


## 精读解读（中文）
### 一、研究动机
现有学习式LLM权重自编码器面临两个瓶颈：连续降维瓶颈在FP16下2倍潜变量压缩会因LLM权重块局部近白而撞上约3.01 dB的SNR信息论上限；标准Conv2d/ConvTranspose2d解码器需数百MACs/权重，反量化成本高于MXFP6等微缩放格式，因此需要一种共享、低计算且高保真的权重编解码方案。

### 二、技术方案（Method）
提出2D-TCAE，一种跨LLM所有目标线性层共享的非对称单编解码器：将权重填充并划分为8×8块（每块64权重），编码前用固定α=25.0条件化；离线编码器由深度可分离2D卷积（3×3 stride 2、深度3×3、1×1、SiLU）和E_head投影组成，并叠加正交4×4 Walsh-Hadamard骨干，保留64维潜在表示；每块用FP16尺度进行int8/int4量化，训练时采用STE和按层方差归一化的NMSE损失，以AdamW训练15个epoch；在线解码器由分组1×1卷积（16组4×4）、SiLU、零MAC跨组转置shuffle和逆4×4 Hadamard组成，仅8.0 MACs/权重（其中4.0为无乘法±1加法），整个共享编解码器仅4784个可训练参数。

### 三、结果（Result）
在Qwen2.5-0.5B的q_proj/k_proj部分层验证中，2D-TCAE-INT8（8.26 BPW）达到43.96 dB重建SNR、WikiText-2困惑度仅增加0.0023、Top-1贪心一致率98.55%；全模型7个线性模块上，INT8（8.25 BPW）在0.5B/1.5B取得43.94/44.15 dB SNR和98.22%/98.55% Top-1，困惑度与FP16几乎持平；INT4（4.25 BPW）SNR约18.81/19.02 dB，困惑度略高于GroupRTN-INT4和Hadamard-INT4（如0.5B Wiki2 PPL 15.945 vs 15.435/14.872），但解码计算仅8.0 MACs/权重、编码98.5 MACs/权重、参数4784。

### 四、结论（Conclusion）
2D-TCAE通过变换编码替代维度删除、正交Hadamard骨干加非对称轻量解码器，在低于5K共享参数和8.0 MACs/权重解码成本下，使INT8压缩几乎无损并在INT4提供有竞争力的神经权重编解码基线，从而桥接学习式权重编解码器与快速硬件友好量化；但INT4困惑度尚未优于强Hadamard-INT4基线，作者计划引入激活加权误差并融合解码内核。

### 五、方法论与关键技术细节
关键实现包括：8×8分块、α=25.0输入条件化、每块FP16尺度与对称量化（int8 qmax=127，int4 qmax=7）、STE舍入、按层方差归一化的NMSE损失、AdamW lr=1e-3余弦退火15epoch及随机层顺序；编码器离线98.5 MACs/权重，解码器8.0 MACs/权重且含零MAC转置shuffle，INT8/INT4有效BPW分别为8.25和4.25；局限性是训练目标为权重空间NMSE而非校准激活加权误差，且当前懒解码为纯PyTorch实现，存在内核启动开销，尚未融合为Metal/CUDA/Triton内核。
