# $f$-Differential Privacy Auditing without Distributional Assumptions

- 区域：速读区
- 排名：10
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Antti Koskela
- 机构：Nokia Bell Labs
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15603v1) · [PDF](https://arxiv.org/pdf/2612.15603v1)

## TLDR
The paper proposes a high-confidence $f$-differential privacy auditing method that avoids monotonicity, smoothness, and parametric trade-off assumptions, yielding tighter valid privacy lower bounds than threshold-based and non-guaranteed baselines, especially when likelihood ratios are non-monotone.

## Abstract
Empirical auditing of differential privacy guarantees is commonly carried out by reducing a mechanism's output to a one-dimensional score and sweeping a threshold to infer whether a sample was used in training. Such a sweep is able to recover the full trade-off curve only if the score distributions have a monotone likelihood ratio. Notably, this is a property of the chosen score and not of the mechanism, and arbitrary post-processing does not generally preserve this property. Moreover, fitting a parametric trade-off curve to test points can produce invalid privacy lower bounds. Due to these reasons, most of the existing auditing methods may either lead to pessimistic lower bounds or give false lower bounds. We propose an auditing method that assumes neither monotonicity nor smoothness nor a parametric trade-off family, is able to accurately approximate the trade-off function and comes with high-confidence guarantees. On toy problems with non-monotone likelihood ratios and in black-box auditing of DP-SGD, it gives considerably tighter high-confidence bounds than threshold-based audits, whereas baselines without confidence guarantees can overstate the privacy loss.
