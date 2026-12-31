# Iterative Outer Approximation Algorithms for Semidefinite Programming via Block Factor-Width-Two Matrices

- 区域：速读区
- 排名：7
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Youssef Essousy, Mohammed Khalil Ferradi
- 机构：Mohammed VI Polytechnic University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47404v1) · [PDF](https://arxiv.org/pdf/2612.47404v1)

## TLDR
This paper proposes two iterative outer-approximation algorithms for semidefinite programs using block factor-width-two matrices—one based on eigenvector-driven replacement of fixed-size PSD blocks and a hybrid variant that retains a controlled subset of initial blocks while adding linear inequalities—and shows experimentally that the hybrid method can achieve comparable objective bounds with substantially lower runtime and memory use.

## Abstract
This paper proposes two iterative outer-approximation algorithms for semidefinite programs (SDPs) based on block factor-width-two matrices. The first method uses small positive semidefinite (PSD) blocks and updates the approximation through eigenvector-based block replacement while keeping the number of PSD blocks fixed. Building on this framework, a hybrid method keeps a controlled subset of the initial blocks and adds linear inequalities to reduce subproblem cost. Experiments on sparse and dense SDPs show that the hybrid method often attains objective bounds comparable to those of the first method in considerably less time and can substantially reduce memory use during the hybrid iterations.
