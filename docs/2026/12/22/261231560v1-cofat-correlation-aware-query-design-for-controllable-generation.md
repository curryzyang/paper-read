# COFAT: Correlation-Aware Query Design for Controllable Generation

- 区域：速读区
- 排名：10
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Mohammed Kamran, Maria Bernathova, Raoul Varga, Zsuzsanna Bago-Horvath, Yen Y. Tan, Georg Langs, Philipp Seeböck
- 机构：Medical University of Vienna, Privatklinik Döbling
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31560v1) · [PDF](https://arxiv.org/pdf/2612.31560v1)

## TLDR
COFAT introduces correlation-aware query design that sets non-swept attributes from their conditional distribution, revealing that atypical queries from OFAT-μ—not the generator—can bottleneck controllability and substantially improving obedience, validity, and novelty while maintaining realism across generative tasks.

## Abstract
Conditional generative models should not only produce realistic samples but also reliably follow the requests they are given. Evaluating this requires checking four things: whether the requested attribute combination is feasible, whether the generated sample is obedient to it, and whether it remains realistic and novel. Existing controllability evaluations score obedience, realism or novelty largely in isolation, and take feasibility for granted. The dominant query design, One-Factor-At-a-Time with non-swept attributes fixed at their marginal means (OFAT-$μ$), ignores dependence between attributes. On correlated attribute spaces it therefore issues requests that rarely or never occur in the data. Generators may then ignore the requested change, undermining the purpose of conditional generation. We introduce a closed-form measure of query atypicality and COFAT, a family of correlation-aware query designs that set non-swept attributes from their conditional rather than marginal distribution, within a framework that scores feasibility, obedience, realism and novelty jointly. For a synthetic generator that is perfectly obedient on feasible requests, switching from OFAT-$μ$ to COFAT raises measured obedience from 0.15 to 0.99: the query, not the generator, can be the bottleneck. Across three tasks (lesion inpainting, lesion insertion, molecule generation) and against seven baseline designs, COFAT raises obedience (e.g., 0.19 to 0.61 for lesion intensity) and molecule validity (0% to 59%), reduces copying of training samples, and keeps realism comparable. As the target range of the swept attribute is unchanged, these gains come from removing atypical combinations, not from easing the target. The gap between OFAT-$μ$ and COFAT grows with the correlation between attributes and disappears for independent ones, so it stems from the query, not the model.
