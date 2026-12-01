# The Dynamics of Spectral Bias in Operator Learning

- 区域：精读区
- 排名：2
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Conrad Ainslie, Ching-Yao Lai, Ashesh Chattopadhyay
- 机构：Stanford University, University of California, Santa Cruz
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34988v1) · [PDF](https://arxiv.org/pdf/2611.34988v1)

## TLDR
Spectral bias in operator learning is governed by the eigenstructure of the kernel driving the training update—where small eigenvalues determine how much error remains and eigenvectors determine where that error appears in wavenumber—rather than by high-wavenumber modes being intrinsically learned more slowly.

## Abstract
Spectral bias is the phenomenon where neural networks learn the low-wavenumber content of a target before its high-wavenumber content. We analyze the training dynamics of neural operators on the discrete Poisson problem and find that the bias is a property of the eigenbasis of the kernel that governs the training update, not of the wavenumber basis in which it is usually reported. A model that does not learn the operator retains its error in the eigendirections of this kernel with small eigenvalues, the rates at which training contracts the error. Under smooth forcing, which places little variance at high wavenumbers, every model, linear or nonlinear, has small eigenvalues along eigenvectors with high-wavenumber content. Under white forcing the linear models learn the operator, while the nonlinear models retain error in slow directions that depend on the coupling between training samples in the kernel and, for the GELU dense network, vanish when that coupling is removed. A representation that omits a set of modes has a zero eigenvalue for each of them. How the retained error appears in wavenumber then depends on how these eigendirections project onto the sine modes. When they are the sine modes, as for a spectral operator or a linear Fourier neural operator under smooth forcing, each wavenumber has its own rate and the error concentrates at high wavenumbers. When they are delocalized, as for dense networks under both forcings, the error has the same magnitude at every wavenumber. The spectrum of the true solution falls with wavenumber, so the relative error grows once the true solution drops below the error, and spectral bias appears without any mode being learned more slowly than another. The eigenvalues decide how much error remains and the eigenvectors decide where it appears in wavenumber. The high-wavenumber bias usually reported is this retained error seen in the sine basis.


## 精读解读（中文）
### 一、研究动机
光谱偏置常被理解为网络先学低波数、后学高波数，但在算子学习中，这种按波数描述的学习顺序是否成立仍不清楚。作者希望厘清训练更新所对应核算子的本征基与通常报告的正弦基之间的关系，并区分目标算子本身的低通性质与学习动力学产生的波数依赖。

### 二、技术方案（Method）
在一维离散Poisson问题 u=A^{-1}f 上，用平滑 forcing（σ_k^2=k^{-4}）和 white forcing（σ_k^2=1）生成独立模态系数的训练数据，并比较五个模型：保留32个模态的理想对角谱算子、线性FNO、带GELU的非线性FNO、GELU dense MLP、以及无偏置无激活的deep linear dense MLP。所有模型用Adam最小化新鲜采样批次上的MSE；分析时把线性情形归结为数据协方差驱动的误差演化，把非线性情形归结为Adam迭代的堆叠训练核，并保留小批量平均产生的样本交叉项，在训练末段计算核统计，将误差按核本征方向展开，再把慢本征向量投影到正弦基以解释模态误差谱，同时定义绝对模态误差E_k、相对模态误差ε_k和gap mode k_gap。

### 三、结果（Result）
核心发现是误差保留在训练更新核算子的小本征值本征方向上：平滑 forcing 下任何线性或非线性模型在高波数内容本征向量上都有小本征值；white forcing 下线性模型能学到算子，而非线性模型因训练样本耦合而保留慢方向，GELU dense网络在移除该耦合后这些慢方向消失；表示中缺失的模态对应零本征值。误差在波数上的形状由慢本征向量如何投影到正弦基决定：谱算子和平滑 forcing 下的线性FNO接近逐正弦模态，误差集中于高波数；dense网络的本征方向离域，E_k近于平坦，相对误差ε_k随真实解谱衰减而增大，在k_gap后目标低于误差底，且训练只降低平底幅度而不改变其形状。

### 四、结论（Conclusion）
论文表明算子学习中的谱偏置并非每个波数按不同速率学习，而是训练更新核算子的本征值决定剩余误差有多大、本征向量决定误差出现在哪些波数。通常报告的高波数偏置是保留误差在正弦基中的表现，不能简单归因于高波数模态学习更慢；分析时必须把目标算子的低通性质与训练动力学的谱性质分开。

### 五、方法论与关键技术细节
数据由零均值独立正弦模态系数生成，forcing协方差在正弦基对角，训练使用Adam和MSE并持续采样新批次；模型层级从低参数谱算子到FNO和dense MLP，关键超参包括理想谱算子保留K_ret=32个模态。分析不做无限宽或常数核假设，而在训练末段计算实际更新核，并在线性情形保留数据协方差、在非线性情形保留Adam对角预条件和小批量样本耦合。误差按e(t)=Σ exp(-λt)aφ展开，λ小导致误差保留，φ决定其在正弦基中的分布，k_gap定义为最小满足E_k≥U_k的波数；局限在于结论建立在一维离散Poisson问题和特定模型层级上，属于训练末段核本征分析的实证解释。
