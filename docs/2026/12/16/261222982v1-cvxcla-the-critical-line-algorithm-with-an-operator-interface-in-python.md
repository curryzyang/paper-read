# cvxcla: The Critical Line Algorithm with an Operator Interface in Python

- 区域：速读区
- 排名：13
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Thomas Schmelzer
- 机构：Jebel Quant Research
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.22982v1) · [PDF](https://arxiv.org/pdf/2612.22982v1)

## TLDR
`cvxcla` is an open-source Python implementation of Markowitz’s Critical Line Algorithm that computes the exact mean–variance efficient frontier through an operator interface, allowing interchangeable dense, factor, data-matrix, or custom covariance backends, supports broader linear and gross-exposure constraints, and provides faster factor-model computation with termination guarantees and KKT-certified traces.

## Abstract
cvxcla is an open-source Python implementation of Markowitz's Critical Line Algorithm (CLA), which returns the entire mean--variance efficient frontier as a finite list of turning points, with no discretisation error. The turning points are Markowitz's; the package adds an interface to the covariance and a wider range of constraints. The algorithm reaches the covariance only through a small operator protocol, so a dense matrix, a diagonal-plus-low-rank risk model, a data matrix, or a user-written backend can be exchanged without touching the loop. With $2560$ assets and ten factors the factor backend traces the same frontier about $40$ times faster than the dense one. Box bounds, linear equalities and inequalities, and a cap on gross exposure are supported. The walk provably terminates under standard nondegeneracy assumptions, every trace is checked by an independent Karush--Kuhn--Tucker certificate, and inputs outside the supported domain stop with an error that names the cause.
