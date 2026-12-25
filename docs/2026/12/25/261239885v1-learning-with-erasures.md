# Learning with Erasures

- 区域：速读区
- 排名：12
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Yiwen Kou, Yimeng Wang, Raghu Meka
- 机构：University of California, Los Angeles
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39885v1) · [PDF](https://arxiv.org/pdf/2612.39885v1)

## TLDR
For margin-$\gamma$ halfspaces on the unit ball, learning from independently erased labeled samples requires $\exp(\Theta_q(\min\{d,1/\sqrt{\gamma}\}))$ samples even without computational constraints—matched by a proper polynomial-time learner using a low-degree convex polynomial loss—but adding clean unlabeled samples from the same distribution restores polynomial sample complexity of $O_q(1/\gamma^2)$.

## Abstract
We study learning with erasures, where each training sample reveals its label and a random subset of its input coordinates. Each coordinate is retained independently with probability $q$, and the goal is to predict on fully observed inputs. Which concept classes can be learned from polynomially many such samples, and which admit polynomial-time algorithms? We answer these questions for halfspaces with margin $γ$ on the unit ball in $\mathbb{R}^d$. For fixed $q\in(0,1)$ and constant accuracy and confidence, we show that the distribution-free sample complexity is $\exp(Θ_q(\min\{d,1/\sqrtγ\}))$. We give a proper learner with running time polynomial in the dimension and sample size, and prove a matching statistical lower bound against computationally unrestricted, possibly improper learners. The algorithm uses a low-degree convex polynomial loss with unbiased gradient estimates from erased samples. The lower bound combines moment matching with contraction of Hermite components under coordinate erasure. In contrast, we show that access to independent, fully observed unlabeled samples from the same input distribution removes this exponential cost. Our algorithm uses $O_q(1/γ^2)$ erased labeled samples and the same number of clean unlabeled samples.
