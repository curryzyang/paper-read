# A Linear Reparameterization of PROMETHEE I and II Methods, with Applications to Achievable Flow Scores and Robust Ordinal Regression

- 区域：速读区
- 排名：13
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Alexandre Flachs, Yves De Smet
- 机构：Université libre de Bruxelles
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27252v1) · [PDF](https://arxiv.org/pdf/2612.27252v1)

## TLDR
The paper introduces a linear reparameterization of PROMETHEE I/II preference parameters for a fixed performance table, enabling geometric characterization of achievable flow scores and rankings and yielding substantially more compact, faster Robust Ordinal Regression optimization formulations.

## Abstract
PROMETHEE I and II are widely used Multiple Criteria Decision Aiding (MCDA) outranking methods. They allow a decision maker to build a partial and a complete ranking of a finite set of alternatives based on provided preference parameters. In this paper, we propose a reformulation of traditional preference parameters, provided that the performance table is known and fixed. This formulation is equivalent to traditional one in terms of ranking possibilities, but it provides novel perspectives on these methods. First, we use this formulation to characterize the set of flow scores which can be obtained given the right instance of parameters. This characterization highlights the already well known important role of the set of alternatives in constructing rankings with PROMETHEE methods and reveals some structural properties. In particular, we provide a case where a Pareto-efficient alternative cannot be uniquely ranked first under PROMETHEE II, for any instance of preference parameters. Second, this parameterization is used to reformulate approaches of Robust Ordinal Regression (ROR) for PROMETHEE as more compact linear and mixed integer optimization problems. The proposed models always require fewer variables and much fewer constraints than the existing PROMETHEE-GKS formulations. Computational experiments confirm the validity of the new parameterization and that the reformulation of ROR reduces substantially computation time (especially for performance tables with repeated evaluations). Overall, the proposed approach provides both geometric insight into achievable rankings and a compact optimization framework.
