# STELLAR-3D: A Structured Thermal- and Warpage-aware LLM-aided Floorplanning Framework for 3D ICs

- 区域：速读区
- 排名：14
- 匹配度：2.9/10
- 来源：arxiv
- 作者：Haotian Lu, Jincong Lu, Shanmukh Racha, Sheldon X. -D. Tan
- 机构：University of California, Riverside
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35558v1) · [PDF](https://arxiv.org/pdf/2612.35558v1)

## TLDR
STELLAR-3D is an LLM-aided closed-loop 3D IC floorplanning framework that uses an LLM agent and quantitative multi-physics evaluators to iteratively refine placements for reduced hotspot temperature and thermal warpage while maintaining competitive HPWL, achieving 3.8% and 3.6% reliability improvements with about 9% average HPWL overhead.

## Abstract
As technology nodes continue to scale, 3D ICs offer compelling advantages over conventional 2D ICs in power efficiency and performance. However, 3D integration introduces strong cross-tier coupling and complex multi-physics interactions, making reliability-aware floorplanning substantially more challenging than its 2D counterpart. In particular, reliability metrics such as hotspot temperature and thermal warpage often compete with conventional floorplanning objectives, necessitating careful trade-offs under expensive multi-physics evaluations. In this paper, we present STELLAR-3D, an LLM-aided closed-loop optimization framework for reliability-aware 3D IC floorplanning that considers coupled multi-physics effects, including hotspot temperature and thermal warpage. STELLAR-3D employs an LLM agent to intelligently generate candidate floorplan modifications and leverages efficient and accurate evaluators to provide quantitative feedback on both reliability and design objectives such as HPWL and legality, enabling iterative refinement toward improved reliability while maintaining competitive design quality. Numerical experiments on multiple benchmarks show that STELLAR-3D improves reliability metrics on small-to-moderate-scale circuits, reducing hotspot temperature and thermal warpageby 3.8% and 3.6%, respectively, while incurring an average HPWL overhead of 9%.
