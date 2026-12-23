# Building Activity Representations with Pascal-Coded Signatures

- 区域：速读区
- 排名：6
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Erlend Aune, Fabian N. Harang
- 机构：BI Norwegian Business School, Norwegian University of Science and Technology (NTNU), Cognite, Simula Research Laboratories
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35675v1) · [PDF](https://arxiv.org/pdf/2612.35675v1)

## TLDR
The paper introduces a Pascal-coded polynomial lift of path-signature increments that, at depth two, exposes temporal and spectral spacing through index-separation-weighted signed areas, and shows theoretically and empirically that compact linear ridge models using these coded signatures can match deeper ordinary-signature controls on activity-recognition benchmarks.

## Abstract
Activity recordings combine static postures that persist across a window, transient movements distinguished by the ordering and spacing of displacements, and periodic motions concentrated in characteristic frequency bands. When such sequences are represented by path signatures for a linear readout, we ask what each discrete increment should represent and how to expose spacing across time steps or frequency bins without increasing truncation depth. We study a polynomial lift that weights copies of each increment by polynomials in its index before path accumulation, using a normalized Pascal basis. At depth two, the signed area between constant and linearly weighted copies sums products of increments over ordered pairs, weighted by their index separation, exposing movement spacing in time and recovering one quarter of the Gini mean difference on normalized power spectra. We develop the lift's basis and shift algebra, connecting binomial shift equivariance and twisted Chen concatenation to canonical QR orthogonalization and position-only Volterra signatures. We relate the lift to higher-depth ordinary signatures through a depth-three collision under simultaneous clock interpolation and an exact scalar staircase projection through depth $2P-1$ for $P$ polynomial copies. We also show why algebraic span alone does not determine regularized linear predictions. In exploratory experiments on the official subject-disjoint UCI HAR split, a 368-feature linear ridge model combining coded temporal and spectral logsignatures with scale and geometric summaries achieves 98.03% accuracy, essentially matching a 708-feature depth-four staircase control (98.00%). Additional studies on NATOPS gestures, eight-subject DSADS transfer, and single-thread CPU runtime examine how channel interactions, feature width, and regularization govern empirical behavior.
