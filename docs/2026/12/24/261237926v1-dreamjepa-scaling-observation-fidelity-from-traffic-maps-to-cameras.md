# DreamJEPA: Scaling Observation Fidelity from Traffic Maps to Cameras

- 区域：速读区
- 排名：1
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Mats Ole Kurz, Raphael Schwinger, Sven Tomforde
- 机构：Kiel University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37926v1) · [PDF](https://arxiv.org/pdf/2612.37926v1)

## TLDR
DreamJEPA, a DreamerV3 variant that replaces pixel reconstruction with JEPA next-embedding prediction, SIGReg, and a variance floor, outperforms DreamerV3 on camera-based driving tasks but trails it on privileged bird’s-eye-view maps while remaining competitive on Atari 100k.

## Abstract
Learning a sufficient representation is a key ingredient of successful world modelling. Such a representation encodes the information that downstream tasks need and can omit detail that these tasks do not need. Joint-embedding predictive architectures (JEPAs) are a promising approach to learning such representations. They predict the embeddings of future observations instead of reconstructing the observations, so their encoder does not need to keep detail that does not help this prediction. In this work, we investigate to what extent reconstruction-free representation learning focuses on the information relevant for world modelling when the observations change from privileged 2D map renderings to camera images of 3D driving scenes. For this comparison, we introduce DreamJEPA, a DreamerV3 agent that replaces the pixel decoder with a JEPA objective, a Sketched Isotropic Gaussian Regularization (SIGReg) term, and a floor on the spread of the encoder output to learn sufficient representations for world modelling, with one configuration for all benchmarks. On 15 CarDreamer driving tasks, DreamJEPA outperforms DreamerV3 on camera observations, with an interquartile mean success rate of 68.7% against 47.3%, while it falls behind on the simpler bird's-eye-view maps (77.3% against 88.5%). With the same configuration, DreamJEPA is competitive with DreamerV3 and R2-Dreamer on the 26 Atari 100k games (interquartile mean human-normalized score 0.41 against 0.34 and 0.47).
