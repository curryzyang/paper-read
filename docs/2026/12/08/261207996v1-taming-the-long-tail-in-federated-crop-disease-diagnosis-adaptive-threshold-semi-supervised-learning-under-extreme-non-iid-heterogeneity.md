# Taming the Long Tail in Federated Crop Disease Diagnosis: Adaptive-Threshold Semi-Supervised Learning Under Extreme Non-IID Heterogeneity

- 区域：速读区
- 排名：13
- 匹配度：3.0/10
- 来源：arxiv
- 作者：Shahriar Hossain Mahir
- 机构：National Institute of Textile Engineering and Research (NITER)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.07996v1) · [PDF](https://arxiv.org/pdf/2612.07996v1)

## TLDR
**TLDR:** The paper proposes **AgriSSFL**, a federated semi-supervised crop disease diagnosis framework that uses an adaptive class-prevalence pseudo-label threshold, dual-path consistency with ramp-up, and cosine-similarity-weighted aggregation to overcome fixed-threshold starvation under extreme non-IID, long-tailed, label-scarce farm data, improving macro-F1 by 19.79 points over RSCFed and recovering six previously failed disease classes at zero extra communication cost.

## Abstract
Federated learning (FL) offers a privacy-preserving pathway to collaborative crop disease diagnosis across geographically distributed farms, yet real agricultural deployments face a compounding trio of obstacles: severe class imbalance in disease prevalence, extreme non-IID data distributions arising from regional crop specialization, and acute scarcity of expert-annotated labels. We show that state-of-the-art federated semi-supervised learning (FSSL) methods relying on a fixed pseudo-labeling confidence threshold fail catastrophically under these joint conditions. On a 38-class crop disease benchmark partitioned pathologically across ten clients with only 5% labeled data and a 10:1 class-imbalance ratio, a representative fixed-threshold baseline (RSCFed) attains an F1-score of exactly zero on six disease classes.
  We introduce AgriSSFL, a federated semi-supervised framework built on three interlocking components: (i) an adaptive disease-prevalence threshold that scales each class's pseudo-label acceptance criterion inversely to its locally estimated confidence, requiring no extra communication; (ii) a dual-path consistency objective with a Gaussian ramp-up schedule that suppresses early-round pseudo-label noise; and (iii) a cosine-similarity-weighted aggregation rule that down-weights client updates diverging from the empirical consensus direction. AgriSSFL recovers all six previously failed classes, improves macro-F1 by +19.79 percentage points over RSCFed (0.8297 vs. 0.6318), and wins on 33 of 38 classes overall with zero additional communication cost.
