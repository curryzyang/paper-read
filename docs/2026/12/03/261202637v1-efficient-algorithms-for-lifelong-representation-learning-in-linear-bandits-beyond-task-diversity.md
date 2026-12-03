# Efficient Algorithms for Lifelong Representation Learning in Linear Bandits Beyond Task Diversity

- 区域：速读区
- 排名：7
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Thang Duong, Zhi Wang, Chicheng Zhang
- 机构：University of Arizona, University of Wisconsin--Madison
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02637v1) · [PDF](https://arxiv.org/pdf/2612.02637v1)

## TLDR
The paper proposes **BRESS**, a computationally efficient lifelong linear-bandit algorithm that removes the task-diversity assumption by reducing shared representation learning to online subspace selection/PCA, achieving provably low cumulative regret.

## Abstract
We study lifelong learning in linear bandits, where a learner faces a sequence of tasks with a shared feature extractor. Many existing algorithms require diversity of tasks to establish meta-regret guarantees, while provable algorithms without requiring task diversity suffer from computational intractability. We establish a black-box reduction from the problem to \textit{online subspace selection}, also known as online principal component analysis: any online subspace selection algorithm with a low competitive ratio can be used as a subroutine of our proposed algorithm, \textit{BRESS}, to achieve low cumulative regret across tasks. As an example, we instantiate this reduction with the results from \cite{warmuth2008randomized} and show that \textit{BRESS} achieves a cumulative regret bound of $\tilde{O}\rbr{Nm \sqrtτ+ N^{\frac{2}{3}} τ^{\frac{2}{3}} d + Nd^2 +τm}$. We demonstrate the computational efficiency empirically on a synthetic dataset.
