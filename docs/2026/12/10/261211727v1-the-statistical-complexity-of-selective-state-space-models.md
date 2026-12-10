# The Statistical Complexity of Selective State-Space Models

- 区域：速读区
- 排名：5
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Akmal Xodarev
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11727v1) · [PDF](https://arxiv.org/pdf/2612.11727v1)

## TLDR
This paper develops a sharp statistical theory for selective state-space models such as Mamba-style recurrences, showing that their certified effective dimension and factorial signature-energy decay yield distribution-dependent near-parametric minimax rates, a provable \(\log N/\log\log N\) optimal depth, and a formal risk advantage over non-selective recurrences, supported by small-scale and GPU empirical tests.

## Abstract
Selective state-space models (SSMs) such as Mamba-style recurrences are a default long-sequence backbone, yet their statistical behaviour is poorly understood. The depth-$M$ recurrence is a feature map of known per-level rank $2^M$; a risk bound also needs a certified singular-value gap, which we prove, at Hurst $H=1/2$ the ceiling $1/(2M-1)!$ for every $M$ and equality certified for $3\le M\le14$, plus a factorial decay of the fractional-Brownian signature shell energy, two-sided for $H \ge 1/2$, with exact constant at $H=1/2$, $e_k \sim \sqrt{e/π}\,2^kk^{-1/2}/k!$ (C1). That decay gives a distribution-dependent minimax characterization (C2): near-parametric $N^{-1+o(1)}$ on the feature-matched class, bounds matching in exponent over one certified class, and logarithmic in $N$ on the worst-case Sobolev ellipsoid. At fixed state size a non-selective linear recurrence keeps a positive excess-risk floor on Levy-area targets that a selective one drives to zero (C3). Random read-outs of width $N^{o(1)}$ reach that rate, leverage regularity proved rather than assumed (C4), and for feature-saturating targets the risk-optimal depth is $M^*(N) \sim \log N / \log\log N$ (C5). A PASS/FAIL harness on exact fractional-Brownian oracles passes at small scale (C6): training reproduces the separation and selected depth tracks the schedule, but the models match neither the oracle rate nor the signature spectrum. A GPU scale-up keeps the separation, aligns the spectrum at scale, and narrows the rate gap without closing it, on suggestive, seed-noisy evidence
