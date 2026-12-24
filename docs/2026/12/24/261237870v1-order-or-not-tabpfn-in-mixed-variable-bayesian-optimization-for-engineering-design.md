# Order or Not: TabPFN in Mixed-Variable Bayesian Optimization for Engineering Design

- 区域：速读区
- 排名：10
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Christophe Hatterer, Rosen Ting-Ying Yu, Faez Ahmed
- 机构：ETH Zürich, Massachusetts Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37870v1) · [PDF](https://arxiv.org/pdf/2612.37870v1)

## TLDR
This paper benchmarks frozen TabPFN against Gaussian process surrogates for mixed-variable Bayesian optimization across ordinal and categorical engineering design problems and shows that TabPFN can improve ordinal-problem target attainment, especially under certain search configurations, while its advantage on categorical problems remains unresolved and depends on the surrounding search method.

## Abstract
Bayesian optimization (BO) uses surrogate models to reduce the number of expensive evaluations in engineering design. These problems combine continuous geometry with ordered catalog levels or unordered material and component choices, but the benefit of pretrained tabular surrogates in these mixed spaces remains unclear. We compare frozen TabPFN and Gaussian process (GP) surrogates across 13 configurations on 33 analytical benchmarks: 8 ordinal engineering, 4 new categorical engineering and 21 synthetic problems. The categorical engineering constructions add material, cross-section or head-type choices to established design formulations. Each configuration is evaluated with 10 seeds and 200 sequential evaluations after initialization, using plain, trust-region or HEBO search. We assess the recorded benchmark penalty responses through shared empirical targets, paired final responses and problem-level uncertainty. Under plain search, TabPFN reaches the ordinal engineering target in 43 of 80 runs, compared with 25 for GP, and finishes with a lower response in 50 paired runs, versus 6 GP wins and 24 ties. Within HEBO, the corresponding target counts are 62 and 50, although the advantage depends on target construction and problem composition. On categorical engineering, each HEBO configuration improves the final response over its plain counterpart in 38 of 40 runs, while the surrogate preference remains unresolved. These results identify where TabPFN helps on the tested suite and show why surrogate choice must be assessed together with the search configuration. The benchmark constructions and evaluation protocol support further mixed-variable engineering comparisons.
