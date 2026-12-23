# Unbiased Covariance, Biased Spectrum: Sampling in Spectral Regularization

- 区域：速读区
- 排名：10
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Fariborz Taherkhani, Rohola Zandie, Farhan Khodaee
- 机构：Absentia Labs
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35753v1) · [PDF](https://arxiv.org/pdf/2612.35753v1)

## TLDR
The paper shows that even unbiased minibatch covariance estimates can produce biased spectral regularization slopes because eigendecomposition and log-rank fitting are nonlinear, and that separating uniform molecular-state sampling from activity-row sampling reduces spectral variability, though it does not establish a clear predictive benefit.

## Abstract
Spectral regularizers act on minibatches, but their intended target may be the covariance of an entire molecular library. Repeated activity measurements create unequal state inclusion probabilities, and even an unbiased covariance estimate can yield a biased spectral slope. We specialize finite-population covariance analysis to derive an exact sampling variance and sufficient bounds for log-rank slopes and losses, and construct populations with identical covariance but opposite slope biases. A local curvature expansion identifies the term canceled by two-size extrapolation; at one molecular checkpoint, this retrospective diagnostic reduces absolute slope discrepancy from 0.0300 to 0.0060. In a potency regressor with separate activity-row and uniform-state streams, five paired runs reduce the full-state exponent's standard deviation from 0.0668 to 0.0095, while primary scaffold-held-out RMSE changes from 0.9003 to 0.8953 (nominal paired 95% interval for the change: [-0.0116, 0.0016]) and all-row RMSE increases by 0.0018. These results support geometric control on one molecular split; they do not establish a predictive benefit or a training guarantee from the fixed-checkpoint theory.
