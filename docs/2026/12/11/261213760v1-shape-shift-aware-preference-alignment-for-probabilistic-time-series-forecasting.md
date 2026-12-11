# SHAPE: Shift-Aware Preference Alignment for Probabilistic Time Series Forecasting

- 区域：速读区
- 排名：2
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Xiaoyang Li, Wei Zhang, Guodong Long, Hua Wang, Quan Z. Sheng
- 机构：Beijing Normal-Hong Kong Baptist University, Victoria University, University of Technology Sydney, Adelaide University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13760v1) · [PDF](https://arxiv.org/pdf/2612.13760v1)

## TLDR
SHAPE is a shift-aware preference-alignment framework that post-trains a pretrained conditional diffusion forecaster with patch-wise, reference-anchored preferences between ground-truth futures and distribution-shifted alternatives, improving probabilistic time series forecasting under distribution shift without extra test-time candidate generation.

## Abstract
Probabilistic time series forecasting (PTSF) is critical for risk-sensitive applications, as it aims to provide accurate predictions with reliable uncertainty estimates. However, real-world PTSF often faces distribution shift, where future temporal dynamics deviate from historical observations, making it difficult for predictive distributions to remain both accurate and calibrated. Recent conditional diffusion models address distribution shift by adapting conditioning mechanisms, denoising priors, or terminal distributions. Yet their standard supervised denoising objectives primarily specify what the model should fit and provide limited guidance on which shifted predictive modes to discourage. To address this issue, we rethink distribution shift in PTSF from a preference alignment perspective and propose SHAPE, a novel SHift-Aware PrEference alignment framework. By learning preference signals between ground-truth future time series and distribution-shifted alternatives, the framework optimizes a reference-anchored preference objective derived from direct preference optimization. It further decomposes the preference signal into patch-wise objectives to provide fine-grained guidance for mitigating temporally localized shifts. SHAPE requires only a pretrained conditional diffusion forecaster and introduces no additional candidate generation or pair construction at test time. Our extensive experiments on nine real-world multivariate forecasting benchmarks show that SHAPE achieves the best CRPS (continuous ranked probability score) on seven datasets, with particularly consistent gains under high-shift regimes.
