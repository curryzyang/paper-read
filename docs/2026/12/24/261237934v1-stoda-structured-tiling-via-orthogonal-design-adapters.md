# STODA: Structured Tiling via Orthogonal Design Adapters

- 区域：速读区
- 排名：4
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Harshavardhan Adepu, Vikas Singh
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37934v1) · [PDF](https://arxiv.org/pdf/2612.37934v1)

## TLDR
STODA is a Mixture-of-Experts framework that uses Orthogonal Design algebra — specifically Hurwitz-Radon view transforms in a lightweight view-core-unview expert architecture — to guarantee functional diversity among experts and prevent expert collapse, matching or outperforming state-of-the-art methods in parameter-efficient fine-tuning of diffusion models while using fewer active parameters.

## Abstract
Modern foundation models increasingly rely on functional decomposition, representing complex mappings as mixtures of simpler primitives. Sparse Mixture-of-Experts (MoE) architectures provide an efficient realization of this principle, but often suffer from expert collapse. Existing load-balancing heuristics encourage statistical uniformity, yet do not enforce functional diversity by construction. We propose STODA: Structured Tiling via Orthogonal Design Adapters, a framework that partitions the global mapping space using algebraic structures derived from Orthogonal Designs. Each expert follows a lightweight view-core-unview architecture: a fixed Hurwitz-Radon (HR) view transform, a learnable core module, and an inverse mapping. The anti-commutativity and skew-symmetry of the HR family provide a tractable algebraic mechanism for expert diversification: at the generator level they yield orthogonal token views and non-degenerate mixing, while for linearized cores they identify collapse conditions and balanced cross-term structure under routed mixtures. To validate the framework under strict resource constraints, we study STODA in the Parameter-Efficient Fine-Tuning (PEFT) setting for diffusion models. Empirically, STODA matches or surpasses state-of-the-art methods while requiring dynamic computation and fewer active parameters.
