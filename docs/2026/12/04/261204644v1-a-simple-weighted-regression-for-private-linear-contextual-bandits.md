# A Simple Weighted Regression for Private Linear Contextual Bandits

- 区域：速读区
- 排名：7
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Xingyu Zhou
- 机构：Wayne State University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04644v1) · [PDF](https://arxiv.org/pdf/2612.04644v1)

## TLDR
This paper proposes a simple weighted LinUCB algorithm with uncertainty-dependent weighting and private rare updates that achieves high-probability regret \(\widetilde O(d\sqrt{T}+d^{5/2}\sqrt{\log(2/\delta)}/\varepsilon)\) under joint differential privacy for linear contextual bandits with adversarial contexts, making privacy only an additive cost that grows polylogarithmically with \(T\).

## Abstract
We study linear contextual bandits with adversarial contexts under joint differential privacy (JDP), where both contexts and rewards are sensitive. We develop a simple weighted variant of LinUCB that achieves high-probability regret $\widetilde O(d\sqrt{T}+d^{5/2}\sqrt{\log(2/δ)}/\varepsilon)$ under $(\varepsilon,δ)$-JDP, where $d$ is the feature dimension and $T$ is the horizon. Thus, privacy incurs an additive cost that grows only polylogarithmically with $T$. Inspired by corruption-robust linear bandits, our key idea is to use uncertainty-dependent weights to control the sensitivity of regression statistics in the geometry relevant to prediction error. This allows us to keep the confidence radius at its nonprivate statistical scale and absorb the privacy cost through the regret associated with downweighting. We further develop a private rare-update mechanism that releases noisy regression increments over adaptively chosen disjoint blocks, avoiding tree-based continual release. The resulting algorithm maintains a single weighted ridge regression state, requires $O(d^2)$ storage beyond the current action set, and performs only $\widetilde O(d)$ regression updates with high probability.
