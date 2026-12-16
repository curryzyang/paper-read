# Fast and Reliable TCAD Surrogate Modeling for Design-Technology Co-Optimization with Uncertainty-Guided Recovery

- 区域：速读区
- 排名：1
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Lyu Lyu, Guangxi Fan, Leyi Han, Zhenghua Wang, Xin Hong, Leilai Shao, Xiaolei Zhu, Linyang Li
- 机构：Zhejiang University, Shanghai AI Laboratory, Shanghai Jiao Tong University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19223v1) · [PDF](https://arxiv.org/pdf/2612.19223v1)

## TLDR
This paper proposes a reliability-aware DTCO framework for 2 nm GAAFETs that combines a GNN-based TCAD surrogate, conformal prediction–based uncertainty assessment (CGER), and uncertainty-guided sparse-data recovery, achieving ~3,300× surrogate speedup and 58.2× end-to-end speedup with circuit-level errors below 2%.

## Abstract
Surrogate models have emerged as a promising approach to improve the computational efficiency in design-technology co-optimization (DTCO). However, the reliability of surrogate models and the impact of unavoidable surrogate errors on cross-level optimizations haven't been well addressed. To tackle these challenges, this paper proposes a unified DTCO framework for 2 nm GAAFETs, integrating a GNN-based TCAD surrogate model, conformal prediction (CP), and sparse-data-based recovery. The proposed surrogate model predicts I-V/C-V characteristics and electrostatic potential distributions, achieving an approximately 3,300x speedup over conventional TCAD simulations. A tailored CP method, termed Conformal Generalized Emulation Regression (CGER), provides narrower prediction intervals while maintaining the desired coverage, enabling reliability assessment and uncertainty-guided TCAD sampling for unreliable devices. Experiments on real DTCO trajectories show an error below 2% on representative standard cells and ring oscillators and an overall 58.2x speedup compared with TCAD simulation.
