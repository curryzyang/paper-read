# Overlap-Aware Soft-InfoNCE for Fine-Grained Emotion Classification

- 区域：速读区
- 排名：13
- 匹配度：2.9/10
- 来源：arxiv
- 作者：Jing Meng, Xinyu Hu
- 机构：University of Southampton, McGill University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11754v1) · [PDF](https://arxiv.org/pdf/2612.11754v1)

## TLDR
The paper proposes Overlap-Aware Soft-InfoNCE (OASI), a supervised contrastive loss for fine-grained emotion classification that uses raw multi-annotator label distributions to softly weight positive pairs and label-set Jaccard overlap to suppress false-negative signals, achieving state-of-the-art performance on GoEmotions.

## Abstract
Fine-grained emotion classification (FEC), the task of distinguishing subtle distinctions among emotion categories, poses a challenging problem. Previous studies have introduced various supervised contrastive learning (SCL) methods, which can be classified into three main approaches: reweighting, cluster-guided pairs, and hard-pair set mining to optimise ambiguous boundaries. In this paper, we propose Overlap-Aware Soft-Information Noise-Contrastive Estimation, a contrastive loss that incorporates the annotation distribution to softly weight positive pairs and leverages the overlap of the raw label-set Jaccard to suppress false-negative signals in the contrastive denominator. SCL treats samples with ambiguous annotations in the GoEmotions dataset as hard negatives, while such pairs introduce potential false-negative signals and impair representation quality. Our approach mitigates this issue by utilising the dataset's raw annotation statistics as auxiliary supervisory signals, and therefore complementing extra column information to the native dataset. Finally, we evaluate our method on GoEmotions, achieving state-of-the-art (SOTA) performance.
