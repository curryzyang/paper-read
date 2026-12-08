# Bridging the Training-Inference Gap in Steady-State Solar Wind Neural Surrogates

- 区域：精读区
- 排名：1
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Reza Mansouri, Vignesh Kumar Pandian Sathia, Sukirti Bhattarai, Dustin Kempton, Pete Riley, Rafal Angryk
- 机构：Georgia State University, Predictive Science Inc.
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06461v1) · [PDF](https://arxiv.org/pdf/2612.06461v1)

## TLDR
Push-forward training of an autoregressive SFNO closes the training–inference gap and improves long-range steady-state solar wind prediction, reducing error and enhancing spatial agreement over teacher forcing and the HUX baseline.

## Abstract
Machine learning surrogates offer a computationally efficient alternative to physics-based solar wind simulations. However, autoregressive models can accumulate errors because their predictions become inputs to subsequent steps. In this work, we investigate push-forward training for an autoregressive Spherical Fourier Neural Operator (SFNO) that propagates steady-state solar wind radial velocity from $30\,R_{\odot}$ to $\approx 1$ AU. Unlike teacher forcing, which uses ground-truth inputs during training, push-forward training progressively exposes the model to its own predictions. Experiments using the Magnetohydrodynamics Algorithm outside a Sphere (MAS) model's simulation data show that push-forward training substantially reduces prediction error and improves spatial agreement compared with teacher forcing and the physics-reduced baseline model, Heliospheric Upwinding eXtrapolation (HUX). The results demonstrate that training with model-generated inputs can improve the stability of autoregressive neural surrogates for long-range solar wind propagation. The source code and additional visual results are available at https://github.com/rezmansouri/pf-sfno.


## 精读解读（中文）
### 一、研究动机
机器学习代理模型可高效替代基于物理的太阳风模拟，但自回归模型将自身预测作为后续输入，容易累积误差，形成训练与推理之间的输入分布差距。本文旨在针对稳态太阳风神经代理模型弥合这一训练-推理差距。

### 二、技术方案（Method）
使用MAS模拟数据，构建自回归球面傅里叶神经算子（SFNO），将稳态太阳风径向速度从30 R_sun传播至约1 AU；训练中采用push-forward策略，逐步让模型以自身预测作为后续输入，并与使用真实输入的teacher forcing以及物理简化基线HUX进行对比。

### 三、结果（Result）
实验表明，与teacher forcing和HUX相比，push-forward训练显著降低了预测误差，并提升了空间一致性。

### 四、结论（Conclusion）
采用模型生成输入进行训练能够提高自回归神经代理模型在长程太阳风传播中的稳定性，说明push-forward是弥合训练-推理差距的有效途径。

### 五、方法论与关键技术细节
关键实现包括基于MAS模拟的稳态太阳风径向速度数据、30 R_sun至约1 AU的传播任务、自回归SFNO建模、逐步暴露自身预测的push-forward训练策略，以及teacher forcing和HUX对照；代码与额外可视化结果已公开。摘要未提供具体损失函数、超参数和计算复杂度等细节。
