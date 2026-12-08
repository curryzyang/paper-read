# Robust Interpretable Learning via a Single Optimal Classification Tree Trained Across Bagged Samples

- 区域：速读区
- 排名：14
- 匹配度：3.0/10
- 来源：arxiv
- 作者：Nolan Alexander, Henning Mortveit
- 机构：University of Virginia
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.07988v1) · [PDF](https://arxiv.org/pdf/2612.07988v1)

## TLDR
The paper proposes OCT-B, a mixed-integer optimization formulation that trains a single interpretable optimal classification tree by minimizing average misclassification loss across bootstrap samples, improving robustness and out-of-sample loss approximation while retaining global optimization and interpretability, with Benders decomposition for scalability.

## Abstract
Decision trees are among the most interpretable classifiers, offering transparent reasoning that practitioners can explain. Classical methods such as CART construct trees by greedily selecting splits one node at a time without considering how each split affects further splits down the tree. Optimal Classification Trees (OCT) address this by formulating tree construction as a mixed-integer optimization (MIO) problem that jointly optimizes all splits simultaneously. Despite achieving global optimality over the training sample, OCT is trained on a single realization of the data and minimizes loss on that sample alone, which may not reflect the loss on out-of-sample data. This paper introduces the Optimal Classification Tree with Bagging (OCT-B), a MIO formulation that incorporates bootstrap aggregation directly into the training objective of a single, interpretable decision tree. Rather than minimizing misclassification on one training sample, OCT-B's training objective averages a single tree's normalized misclassification loss over $B$ bootstrap samples, yielding a Monte Carlo approximation to the bootstrap expected deployed loss. This paper shows that the OCT is a feasible point of OCT-B, so the OCT-B optimum achieves an OCT-B objective value no worse than that of the OCT optimum. This paper further argues that the OCT-B objective is a closer approximation to the population expected loss than the OCT objective, and shows that the loss term of the OCT-B objective converges to the bootstrap expected deployed loss as~$B \to \infty$. To keep OCT-B tractable as $B$ grows, this paper provides a Benders decomposition that removes the per-bag routing variables from the master problem and evaluates the per-bag losses analytically in a subproblem. Empirical results are forthcoming.
