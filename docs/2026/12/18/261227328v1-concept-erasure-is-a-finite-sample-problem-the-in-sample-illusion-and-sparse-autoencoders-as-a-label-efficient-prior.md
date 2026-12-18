# Concept Erasure Is a Finite-Sample Problem: The In-Sample Illusion, and Sparse Autoencoders as a Label-Efficient Prior

- 区域：速读区
- 排名：15
- 匹配度：3.1/10
- 来源：arxiv
- 作者：Arsalan Kaleem
- 机构：The Shaikh Ayaz University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27328v1) · [PDF](https://arxiv.org/pdf/2612.27328v1)

## TLDR
Concept erasure must be evaluated on held-out data, since in-sample fitting creates illusory below-chance leakage and true leakage follows a finite-sample curve, while sparse-autoencoder dictionaries serve better as a label-efficient prior for selecting subspaces to project out than as latents to trim.

## Abstract
Concept erasure is judged by leakage: how accurately a fresh probe recovers the erased attribute. We show that how this number is computed decides what it says. Fitting the eraser on the pool that the leakage probe is trained and tested on gives leakage below chance (0.37 to 0.40 for LEACE and mean-difference projection on Pythia-70M and Qwen2.5-0.5B). Fitted on separate data, linear erasure becomes a sample-size curve: leakage after LEACE falls from 0.94 at 50 examples to 0.63 at 1508 on Bias in Bios, and a plug-in formula from pool statistics predicts the curve without training a probe. The debiasing benefit arrives earlier than erasure: accuracy on balanced out-of-distribution data plateaus by about 1000 examples while leakage is still 0.66 to 0.71. Sparse autoencoder trimming, applied per token, does not improve with more labels and beats linear erasure only below 100 to 250 examples. Used as a prior instead, the dictionary cuts the labels erasure needs: projecting out the span of decoder atoms ranked with 50 labels matches LEACE fitted on about 740 on Pythia, holds at equal cost to the retained task, and adding LEACE on top beats LEACE alone at every sample size. On Bias in Bios an unlabelled ranking gets most of the way, because gender is salient in the dictionary. Linear guardedness can coexist with near-perfect nonlinear recovery: on the synthetic corpus an MLP probe reads the attribute at 0.97 after LEACE. Code and results: https://github.com/ArsalanKaleem/debiasability-curve.
