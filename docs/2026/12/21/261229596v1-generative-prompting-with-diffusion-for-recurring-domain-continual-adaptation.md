# Generative Prompting with Diffusion for Recurring-Domain Continual Adaptation

- 区域：速读区
- 排名：3
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Ziqiang Wang, Li Gu, Zhixiang Chi, Zhi Liu, Konstantinos N Plataniotis, Yang Wang
- 机构：University of Toronto, Mila – Quebec Artificial Intelligence Institute, Shanghai University, Concordia University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29596v1) · [PDF](https://arxiv.org/pdf/2612.29596v1)

## TLDR
The paper introduces Recurring-Domain Continual Adaptation (RDCA) and proposes DiffPrompt, a conditional diffusion-based prompt generator that adapts a frozen vision foundation model to sequential, recurring in-distribution domains by generating domain-specific prompts from incoming data batches, enabling stable and efficient continual adaptation without online parameter updates.

## Abstract
Continual Test-time Adaptation (TTA) addresses sequential out-of-distribution scenarios with unlabeled data but overlooks long-term and recurring in-distribution aspects of the real world. Therefore, we introduce Lifelong Continual Adaptation, which enables models to efficiently retrieve domain-specific knowledge when encountering in-distribution data streams with sequential and recurring domains. We found that optimization-based Continual TTA methods underperform on the proposed problem due to two major pitfalls: 1) these methods exhibit instability when adapting to long-term recurring domains due to error accumulation from unsupervised parameter updates; 2) updating the model's parameters is expensive and impractical for resource-constrained devices. To address these challenges, we propose a diffusion-based prompt generation method (DiffPrompt). Specifically, instead of continually optimizing the foundation model, we generate domain-specific prompts to adapt its frozen knowledge towards that domain. We use a conditional diffusion model to learn a prompt-space distribution for various domains. During testing, the diffusion model generates prompts for the current domain conditioned on the incoming batch of data, facilitating the continual adaptation of the foundation model. Our experiments demonstrate that DiffPrompt enables stable and efficient deployment in practical scenarios involving sequential and recurring domains.
