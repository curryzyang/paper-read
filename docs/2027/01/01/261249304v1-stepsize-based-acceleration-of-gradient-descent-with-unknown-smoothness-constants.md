# Stepsize-Based Acceleration of Gradient Descent with Unknown Smoothness Constants

- 区域：速读区
- 排名：9
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Maxim Divilkovskiy, Alexander Gasnikov, Nazarii Tupitsa
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49304v1) · [PDF](https://arxiv.org/pdf/2612.49304v1)

## TLDR
This paper develops deterministic and randomized stepsize rules for gradient descent that require no prior knowledge of smoothness constants, initial distance, or iteration horizon, achieving accelerated convergence rates under Lipschitz gradient, Hessian, and third-derivative assumptions and establishing optimality limits for deterministic scalar stepsize rules.

## Abstract
We study gradient descent with exact gradients for convex optimization under different smoothness assumptions. Our stepsize rules require no prior knowledge of the smoothness constants, the initial distance to a minimizer or the iteration horizon.
  One deterministic rule adapts to the smoothness order. At every iteration $N$, it guarantees an objective gap of $O(N^{-1})$ for a Lipschitz gradient, $O(N^{-4/3})$ for a Lipschitz Hessian and $O(N^{-1.5})$ for a Lipschitz third derivative. Given the order, a second rule improves the last two rates to $O(N^{-1.4461})$ and $O(N^{-1.6})$, respectively. For a third derivative with known Hölder exponent $α\in(0,1)$, we obtain $O(N^{-2+2/(3+α)})$, which gives $O(N^{-10/7})$ for $α=1/2$.
  For a Lipschitz third derivative, $1.6$ is the optimal exponent among deterministic scalar stepsize rules with dimension-independent bounds at every iterate. It drops to $1.5$ if the same rule must also guarantee $O(N^{-1})$ for a Lipschitz gradient.
  Two randomized rules adapt to all three Lipschitz classes. For a Lipschitz gradient, Hessian or third derivative, the first gives expected gaps of $O(N^{-1.3608})$, $O(N^{-1.509})$ and $O(N^{-1.643})$, respectively, at the iterate with the smallest gradient norm. The second gives $O(N^{-1.306})$, $O(N^{-1.369})$ and $O(N^{-1.5})$ in expectation at the current iterate.
