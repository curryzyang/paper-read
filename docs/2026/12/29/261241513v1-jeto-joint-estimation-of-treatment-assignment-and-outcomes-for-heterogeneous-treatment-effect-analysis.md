# JETO: Joint Estimation of Treatment Assignment and Outcomes for Heterogeneous Treatment Effect Analysis

- 区域：速读区
- 排名：11
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Stanislav R. Kirpichenko, Andrei V. Konstantinov, Lev V. Utkin
- 机构：Peter the Great St. Petersburg Polytechnic University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41513v1) · [PDF](https://arxiv.org/pdf/2612.41513v1)

## TLDR
JETO is a conditional Flow Matching model that jointly learns the treatment–outcome distribution \(p(Y,W\mid X)\) to provide CATE estimates, treatment-specific outcome densities, and propensity scores from a single model, achieving the lowest mean relative PEHE on four of six synthetic and semi-synthetic benchmarks.

## Abstract
Heterogeneous treatment effect estimation seeks to characterize how the effect of a treatment varies across individuals with different covariates, despite only one potential outcome being observed for each unit. Classical methods primarily target the conditional average treatment effect, providing a point estimate of treatment benefit. Generative modeling of p(Y | X,W) extends this view to treatment- specific outcome distributions, but leaves the treatment assignment mechanism outside the generative target and does not explicitly capture structure shared between propensity and outcomes. We propose JETO, which learns the joint conditional distribution p(Y,W | X) with conditional Flow Matching, providing a treatment effect estimate, treatment-specific means, propensity scores, and conditional outcome densities from a single model. Across six synthetic and semi-synthetic benchmarks, JETO achieves the lowest mean relative PEHE on four datasets. Controlled experiments show that joint modeling exploits covariate-dependent structure shared by treatment assignment and outcomes, while density experiments demonstrate accurate multimodal outcome recovery and propensity estimation.
