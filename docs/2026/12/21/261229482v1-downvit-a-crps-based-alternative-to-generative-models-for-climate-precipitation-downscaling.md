# DownViT: A CRPS-Based Alternative to Generative Models for Climate Precipitation Downscaling

- 区域：速读区
- 排名：2
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Carlota García-Fernández, Jose González-Abad, Jorge Baño-Medina, José Manuel Gutiérrez
- 机构：Instituto de Física de Cantabria (IFCA)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29482v1) · [PDF](https://arxiv.org/pdf/2612.29482v1)

## TLDR
DownViT is a computationally efficient CRPS-based ensemble Vision Transformer that injects stochasticity via layer-wise noise concatenation and uses an augmented spectral CRPS loss to produce probabilistic precipitation downscaling comparable to complex generative models while better preserving extremes and spatial coherence at lower inference cost.

## Abstract
Generative deep learning methods have recently shown promising results in precipitation downscaling, particularly in their ability to reproduce extremes and fine-scale spatial structures. However, these methods typically require extensive hyperparameter optimization and substantial computational resources. We propose DownViT, a simple CRPS-based ensemble extension of a Vision Transformer that injects stochasticity by concatenating noise across different layers of the architecture, thereby transforming a deterministic downscaling architecture into an ensemble generator. Ensemble members are obtained from independent forward passes, avoiding the iterative inference required by methods such as diffusion models. To enhance spatial consistency, we adopt an augmented CRPS loss function combining grid-box and spectral terms through a weighting factor. Comparisons with state-of-the-art downscaling models from the CORDEX-ML-Bench show that DownViT reliably reproduces precipitation extremes, preserves spatial coherence across precipitation regimes, and achieves performance comparable to that of more complex generative approaches. Furthermore, the architecture scales naturally with model size and supports multivariable extensions, providing a computationally efficient and extensible framework for probabilistic precipitation downscaling.
