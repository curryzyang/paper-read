# Settling the query complexity of diffusion model sampling

- 区域：速读区
- 排名：7
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Fan Chen, Sitan Chen, Sinho Chewi, Jianfeng Lu, Liye Wang, Matthew S. Zhang
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31494v1) · [PDF](https://arxiv.org/pdf/2612.31494v1)

## TLDR
This paper settles the query complexity of diffusion model sampling for arbitrary distributions by giving a sampler that uses only \(\widetilde{O}(\sqrt{d})\) score queries—matching the known \(\widetilde{\Omega}(\sqrt{d})\) lower bound and achieving an optimal, provably tight trade-off between query complexity and robustness to score error.

## Abstract
A long line of work has established that diffusion models can efficiently sample from arbitrary distributions $π$ with bounded second moment, given approximate access to the scores $\nabla \ln π_t$ along a diffusion. Prior works showed that it suffices for the number of score queries to scale linearly in the dimension $d$ of the distribution. A recent lower bound showed there exist distributions for which at least $\widetilde Ω(\sqrt{d})$ queries are necessary, leaving a quadratic gap.
  In this work, we present a diffusion sampler that uses $\widetilde{O}(\sqrt{d})$ queries, closing this gap. This is the first result to achieve provable acceleration over the linear rate for arbitrary distributions.
  More generally, our algorithm achieves an optimal trade-off between query complexity and robustness to score error. Specifically, given $ε_{\rm sc}$-accurate scores and a trade-off parameter $η\in[1/\sqrt{d},1]$, our algorithm uses $\widetilde{O}(ηd)$ queries to produce a sample with statistical error $\widetilde{O}(ε_{\rm sc}/\sqrtη)$, and we also prove that this trade-off is tight.
