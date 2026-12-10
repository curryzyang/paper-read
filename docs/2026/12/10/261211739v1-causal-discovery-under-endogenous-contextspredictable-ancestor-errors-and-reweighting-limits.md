# Causal Discovery under Endogenous Contexts:Predictable Ancestor Errors and Reweighting Limits

- 区域：速读区
- 排名：11
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Yangming Lee
- 机构：Rochester Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11739v1) · [PDF](https://arxiv.org/pdf/2612.11739v1)

## TLDR
When context variables are endogenous—chosen in response to system variables—multi-context causal discovery errors concentrate predictably in the ancestors of the selection-driving variable; the paper derives a sharp finite-variance boundary for inverse-probability reweighting and proposes a Pearson–Aitken candidate-pool correction plus diagnostics for cases where reweighting fails.

## Abstract
Multi-context causal discovery methods typically assume that the context variable indexing regimes is exogenous to the observed system. In selective breeding, clinical care, and closed-loop control, this assumption routinely fails because regimes are chosen in response to system variables. We show that relaxing context exogeneity breaks standard structure learning in three distinct forms: conditioning on a selected subpopulation (F1), inheriting selection-induced linkage disequilibrium across generations (F2), and treating state-dependent actions as exogenous inputs in time series (F3). Rather than degrading the graph uniformly, these errors concentrate at predictable locations---the ancestors of the variable driving context selection---either as spurious adjacencies in single-regime analyses, between-regime dependencies when data are pooled, or false intervention targets in unknown-target methods such as UT-IGSP. We extend ignorable-selection conditions from quantitative genetics to causal structure learning and establish a sharp boundary for inverse-probability weighting (IPW): under probit selection, the weights have finite variance if and only if the selection noise exceeds the selected trait's standard deviation (s > 1, or s = 1 with selection proportion p > 1/2). Where reweighting is impossible or has infinite variance, a Pearson--Aitken candidate-pool correction, which extrapolates the selected covariance from the selection variable recorded for all candidates, removes the bias under linear Gaussian dependence, including under hard truncation. We introduce paired diagnostics that localize the errors and evaluate all of this on synthetic benchmarks and on a reproducible semi-synthetic benchmark seeded with real autotetraploid alfalfa genotypes; on the public alfalfa selection panel itself, selection-induced linkage disequilibrium cannot be separated from drift.
