# MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference

- 区域：速读区
- 排名：13
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Yuchen Lou, Xiaotian Wang, Minshuo Chen, Chang-Han Rhee
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39913v1) · [PDF](https://arxiv.org/pdf/2612.39913v1)

## TLDR
This paper introduces BReSC, a training-free MCMC-guided remasking sampler for masked diffusion models that mitigates drift and staleness biases in parallel token updates via an entropy-balanced detailed-balance remasking policy and interference-aware suppression of high-impact parallel updates, improving parallel generation quality on OpenWebText and LLaDA tasks.

## Abstract
Masked diffusion models (MDMs) offer a promising alternative to autoregressive language models by enabling parallel token generation. Recent self-correction techniques, such as remasking, can improve generation quality, but their behavior under parallel token updates still remains poorly understood. In particular, the induced transition kernels can deviate from the desired sampling dynamics, undermining the motivation of diffusion-based generation. In this work, we introduce BReSC (Balanced Remasking with Staleness Control), a training-free remasking sampler grounded in a principled Markov chain Monte Carlo (MCMC) viewpoint. We identify two fundamental biases in parallel remasking: drift bias caused by unbalanced transitions, and a staleness bias caused by simultaneously updating coupled tokens from stale contexts. BReSC addresses these biases through an entropy-balanced remasking policy satisfying coordinate-wise detailed balance, together with an online optimization routine that reduces a staleness proxy by suppressing high-interference parallel updates. We theoretically characterize both biases under idealized assumptions, guiding the design of our practical sampler. We benchmark BReSC on OpenWebText unconditional generation and downstream LLaDA tasks against existing baselines.
