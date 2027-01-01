# Stochastic Convex Optimization with One-Point Feedback Breaking the Cubic Barrier on Every Convex Body

- 区域：速读区
- 排名：8
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Mark Obozov, Darina Dvinskikh, Alexander Gasnikov
- 机构：HSE University, Innopolis AI Center
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49284v1) · [PDF](https://arxiv.org/pdf/2612.49284v1)

## TLDR
The paper proves that stochastic convex optimization with one-point noisy feedback can break the cubic-dimensional barrier on every convex body, achieving an \(\widetilde{O}(d^{2+1/\sqrt2}/\varepsilon^2)\) query upper bound and an \(O(d^2/\varepsilon^4)\) bound alongside nearly matching lower bounds.

## Abstract
How many noisy function values are needed to minimize a convex function of $d$ variables? In the one-point model each query returns a single value with fresh randomness, and only the final recommendation is judged. For unit second moment, Bubeck et al.~(2016) conjectured a complexity of order $d^3/\varepsilon^2$. Recent work refutes this for the Euclidean ball. We show that $\widetilde{O}(d^{2+1/\sqrt{2}}/\varepsilon^2)$ queries suffice on every convex body. We also prove a log-free $O(d^2/\varepsilon^4)$ bound and extend the lower bound $Ω(\min\{d^{5/2}/\varepsilon^2,d^2/\varepsilon^4\})$ of Rajaraman and Han~(2026) from the ball to each prescribed body. The bounds agree up to constants for $d^{-1/4}\lesssim\varepsilon\leq c$. For smaller errors the gap is at most $d^{1/\sqrt{2}-1/2}$ up to logarithms.
  Our algorithm works at two scales. It first learns a coarse Gaussian map of the region where the function is small. It reuses that map in every step of a long accelerated pass at high accuracy. A sampler turns one noisy number into a direction by using it to choose the sign of a random kick. A recursive prediction rule controls how the resulting noise affects the search. We also study smoothness, quadratic growth, structured level sets, heavy tails and additional adversarial errors.
