# Beyond Clean Data: Robust Test-Time Adaptation on Noisy Time-Series Streams

- 区域：速读区
- 排名：3
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Kaixin Wang, Jinping Wang, Zhiqiang Gao
- 机构：Wenzhou-Kean University
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35072v1) · [PDF](https://arxiv.org/pdf/2611.35072v1)

## TLDR
The paper introduces contaminated-stream evaluation protocols for time-series test-time adaptation and proposes GGPot, a pseudo-label-free, quality-weighted global gravitational potential loss that models batch samples as interacting particles to improve robustness under noisy and shifted streaming data.

## Abstract
Test-time adaptation for time-series classification aims to address domain shifts at inference time using only streaming unlabeled target data. Although many time-series TTA methods have shown promise, some remain unstable under contaminated streaming conditions. However, existing time-series TTA protocols do not explicitly evaluate robustness under such conditions. To illustrate this limitation, we report the performance of existing methods under five contaminated-stream protocols involving near- and far-distribution OOD samples, adversarial samples, noise samples, and perturbation samples during adaptation, with performance measured on benign target samples. To improve robustness under these conditions, we propose a quality-weighted Global Gravitational Potential Loss (GGPot) that does not use class-valued pseudo labels to define sample relations. It models batch samples as interacting particles and optimizes a quality-weighted global potential through attraction and collapse-preventing repulsion. Comparisons with representative TTA approaches on real-world time-series datasets under five contaminated-stream settings show that ACCUP with GGPot improves the average performance over the original ACCUP and achieves the highest average performance among the evaluated methods, demonstrating the effectiveness of GGPot for robust time-series TTA.
