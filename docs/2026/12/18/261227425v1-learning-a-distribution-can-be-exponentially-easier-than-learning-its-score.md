# Learning a Distribution Can Be Exponentially Easier Than Learning Its Score

- 区域：速读区
- 排名：1
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Kundan Baliga
- 机构：University of Illinois Urbana-Champaign
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27425v1) · [PDF](https://arxiv.org/pdf/2612.27425v1)

## TLDR
For smooth distributions with bounded curvature and well-behaved Gaussian-noised posteriors, learning the law is exponentially easier than learning its score at matched accuracy—requiring \(d^{\Theta(\sqrt d)}\) rather than \(e^{\Theta(d)}\) samples at constant error—while the integrated small-noise score error governing diffusion sampling costs only as much as learning the law.

## Abstract
Diffusion models learn a distribution through scores. We compare the samples needed to learn a law $p$ on $\mathbb{R}^d$ and its score $\nabla \log p$, the gradient of the log-density of the data law itself. For laws whose log-density has bounded curvature and whose posterior given a Gaussian-noised sample has bounded covariance, and for every large degree $m$, the score to total squared error $d/m$, the law to squared total variation (TV) $d/m^2$ below a small constant, and, for $m \leq d$, the law to squared Wasserstein error $d/m^3$ each cost $\binom{d+m}{m}^{Θ(1)}$ samples. The score of a law in the class with squared error $δ^2$ certifies a KL error $O(δ^2)$; at this matched accuracy and constant $δ$, the score costs $e^{Θ(d)}$ samples, the law in TV $d^{Θ(\sqrt{d})}$. Nearly Gaussian, strongly log-concave laws attain the lower bounds. The exponential cost lies at small noise: the integrated score error that controls a diffusion sampler costs $d^{Θ(\sqrt{d})}$ samples, as much as the law.
