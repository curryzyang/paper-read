# Tensor Geometry of Shared Representations: Information, Realizability, and Learning

- 区域：速读区
- 排名：13
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Zhongpai Gao
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37997v1) · [PDF](https://arxiv.org/pdf/2612.37997v1)

## TLDR
This paper quantifies the cost of forcing tasks to share a representation, showing for Gaussian product-table tasks a sharp threshold at \((\max\{\alpha-1,0\})^2+\omega^2=1\): below it, the best shared error approaches half the zero-prediction error and is already achieved by solving one task while ignoring the other, whereas on or above it exact prediction is possible—alongside bounds under observation, memory, and training limits and examples of how finite Gaussian-feature tests can miss sharing costs and how joint errors can vary across compatible linear systems.

## Abstract
How much accuracy do tasks lose when they must use the same representation? We measure this cost by comparing the best joint prediction with what each task can achieve on its own. Consider two lists of $d$ independent standard normal variables. One task asks for the table of all products between the lists and the other for its transpose. Either task alone needs one factor per row and one per column. Together they must agree on how to arrange the cells, but each fits its own coefficients. We allow each task to add up to $d^{α+o(1)}$ weighted output patterns and $d^{ω+o(1)}$ tables of row and column products. If $(\max\{α-1,0\})^2+ω^2<1$, the smallest average squared error approaches half the error of predicting zero. Solving one task and ignoring the other already achieves this limit. On or above the boundary, exact prediction is possible within these exponents. Both results hold for real coefficients and for integer coefficients with modular corrections. We derive error bounds under limits on observations, memory and training. A separate example shows how a finite test for Gaussian features can miss a cost of sharing. Finally, for systems of linear equations, we give sharp bounds on how far the joint error can vary when smaller experiments agree and how much a decision based on those experiments can cost.
