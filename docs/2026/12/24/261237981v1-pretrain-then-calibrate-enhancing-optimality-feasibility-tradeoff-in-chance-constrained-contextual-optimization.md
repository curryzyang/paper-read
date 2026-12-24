# Pretrain-Then-Calibrate: Enhancing Optimality-Feasibility Tradeoff in Chance-Constrained Contextual Optimization

- 区域：速读区
- 排名：2
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Haixiang Lan, Tianyu Wang, Henry Lam
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37981v1) · [PDF](https://arxiv.org/pdf/2612.37981v1)

## TLDR
This paper proposes a model-agnostic “pretrain-then-calibrate” framework that converts heuristic decision rules into statistically feasible chance-constrained contextual optimization policies via interpolation with a safe reference rule, substantially improving the optimality–feasibility tradeoff and lowering operational costs in inventory control and portfolio optimization.

## Abstract
Contextual optimization, or decision-focused learning, aims to learn context-based decision rules for downstream decision-making tasks. In addition to maintaining statistical efficiency like in conventional supervised learning, this problem entails delicate interplays with optimization tractability and the effectiveness of data-optimization integration. In this paper, we consider \emph{chance-constrained} contextual optimization where, in addition to an optimality criterion, the decision rule also satisfies a high-probability-enforced risk criterion. Natural attempts to integrate chance-constraint methods with established contextual optimization pipelines suffer from a high price of optimality in exchange for an adequate feasibility guarantee. This motivates us to propose a \emph{pretrain-then-calibrate} framework to significantly enhance the optimality-feasibility tradeoff. Specifically, our framework translates any heuristic decision rules into rigorous statistically feasible rules via what we call a \emph{feasibility calibrator}, constructed from a careful interpolation against a safe reference rule to possess certifiable joint feasibility-optimality guarantees. At a high level, our approach exploits the low-dimensional interpolation from readily obtainable good heuristics, and is advantageously model-agnostic, modular and consequently implementation-friendly. Furthermore, our pretrain-then-calibrate framework yields solutions that achieve good objective performance and moderate feasibility guarantees in practice, leading to improved optimality-feasibility tradeoffs across a variety of empirical studies. In synthetic and real-data experiments on inventory control and portfolio optimization, our solutions lead to significantly lower operational costs than a range of benchmarks, including conformal and (distributionally) robust optimization methods, without sacrificing feasibility.
