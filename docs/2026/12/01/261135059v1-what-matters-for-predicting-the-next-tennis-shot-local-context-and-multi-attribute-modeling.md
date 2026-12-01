# What Matters for Predicting the Next Tennis Shot? Local Context and Multi-Attribute Modeling

- 区域：速读区
- 排名：13
- 匹配度：2.7/10
- 来源：arxiv
- 作者：Qizhe Li, Junbiao Lu
- 机构：The Chinese University of Hong Kong, Shenzhen, City University of Hong Kong, Shenzhen Research Institute of Big Data
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35059v1) · [PDF](https://arxiv.org/pdf/2611.35059v1)

## TLDR
The paper finds that a short window of recent shot interactions provides most of the predictive value for next-shot prediction in tennis and introduces HITinnes, a history-informed, phase-dependent probabilistic multi-attribute model with partial-label learning and exact marginal inference that outperforms baselines, including independent prediction heads by 2.96% Macro-NLL.

## Abstract
Understanding how tennis players select their next shot is fundamental to characterizing their behavior during competitive matches. Each shot emerges from an evolving sequence of interactions, yet predicting a player's response from recorded match events remains challenging: the predictive value of preceding exchanges is not well understood, while shot attributes exhibit dependencies that vary across serving, returning, and rallying. In this work, we investigate how local interaction history informs multi-attribute next-shot prediction and how such dependencies can be modeled probabilistically. Through analysis of contextual information, we find that recent interactions provide substantial predictive value beyond the current playing state, with more benefits concentrated within a short history window. Building on this finding, we propose HITinnes, a history-informed predictor that integrates interaction-aware event representations with phase-dependent conditional modeling. The framework further accommodates incomplete annotations through factor-wise supervision and produces target-level distributions via exact marginal inference. Experiments on professional men's-singles match records demonstrate that HITinnes outperforms statistical, neural, and alternative multi-attribute predictors, reducing Macro-NLL by 2.96% relative to independent prediction heads while improving Macro-F1. Further analyses reveal the contributions of interaction representation, partial-label learning, and probabilistic inference, offering empirical insights into how temporal context and attribute dependencies shape the predictability of tennis shot behavior.
