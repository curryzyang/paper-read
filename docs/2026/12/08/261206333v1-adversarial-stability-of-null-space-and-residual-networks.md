# Adversarial stability of null-space and residual networks

- 区域：速读区
- 排名：4
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Noah Keltsch, Johannes Schwab, Benjamin Walder, Simon Göppel, Jürgen Frikel, Markus Haltmeier
- 机构：University of Innsbruck, OTH Regensburg, Hochschule Kufstein Tirol
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06333v1) · [PDF](https://arxiv.org/pdf/2612.06333v1)

## TLDR
This paper shows that under adversarial perturbations a null-space network’s error splits into a pseudoinverse-controlled range component and a null-space component identical to that of a residual network with the same weights and bounded by a local cross-calmness constant, revealing that data consistency does not ensure null-space robustness and that accurate null-space completion forces high sensitivity, as illustrated in limited-angle CT.

## Abstract
Null-space networks add a learned correction to a regularized reconstruction only in the null space of the forward operator, so their output is consistent with the data. We show that, under adversarial perturbations, the reconstruction error splits exactly into a range and a null-space component. The range component equals that of the pseudoinverse, and its worst case is computable for given noise; the null-space component is identical for a null-space network and a residual network when their inner networks have the same weights, and is bounded by a local cross-calmness constant of this network. Accurate null-space completion forces this constant to be large for images that differ mainly in the null space. Experiments in limited-angle CT illustrate these results: data consistency controls the range but not the null space; attacks on the total error mainly measure the pseudoinverse, and the network is only tested by attacks on the null-space error.
