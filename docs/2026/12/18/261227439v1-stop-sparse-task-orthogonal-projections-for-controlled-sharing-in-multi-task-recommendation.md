# STOP: Sparse Task-Orthogonal Projections for Controlled Sharing in Multi-Task Recommendation

- 区域：速读区
- 排名：10
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Yiming Che, Rajdeep Arora, Omid Memarrast, Ali Yaqoob, Sinduja Subramaniam, Evren Korpeoglu
- 机构：Walmart Global Tech
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27439v1) · [PDF](https://arxiv.org/pdf/2612.27439v1)

## TLDR
STOP is a CGC-based multi-task recommendation method that controls cross-task interference using task-orthogonal shared/private subspaces, a stop-gradient limiting shared experts’ embedding updates, and sparsemax gates that let tasks opt out of shared experts—achieving better AUC than CGC at minimal extra parameter cost and matching STEM with far fewer parameters.

## Abstract
Multi-task recommenders share parameters so that sparse tasks can borrow strength from dense ones. Progressive Layered Extraction (PLE) and its single-level form, Customized Gate Control (CGC), are widely used in industrial recommenders but leave two routes of interference uncontrolled. Every task reads the embeddings through unconstrained maps, so task gradients can conflict anywhere on them. Softmax gates give every shared expert a strictly positive weight, so every task, including the dense ones with their large gradients, keeps training all shared experts. STEM controls the first route with per-task embedding tables, which multiply the parameters, and leaves the second open. We propose STOP (Sparse Task-Orthogonal Projections), a variant of CGC that controls both routes with one embedding table and 0.1-0.7% more parameters. A single learned orthonormal basis splits each task input into a shared and a private subspace, and a stop-gradient lets the shared experts write only to the shared subspace, so per-sample gradients on the embeddings can conflict only within this subspace of tunable rank. We show that, through the task branches, this holds for all gradients the tasks send back if and only if their views are orthogonal outside the shared subspace. Sparsemax gates let a task opt out of the shared experts exactly. On KuaiRand-1K, STOP improves the mean AUC of CGC by 0.89 points, mostly on the two rarest tasks, whereas a second PLE level gains 0.55 points with 18% more parameters. There, sparse gating lets the dense tasks leave the shared experts to the sparse ones and raises the AUC of the three rarest tasks by 0.40-1.78 points. STOP also improves on CGC on QK-Video, where a second level does not help, matches it on an industrial dataset, and matches or exceeds STEM in mean AUC on all three datasets with 15-34% of its parameters.
