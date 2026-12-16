# Checkpoint-selection strategies can strongly impact generalization and hyperparameter selection in molecular machine learning

- 区域：速读区
- 排名：6
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Amin Alibakhshi, Giovanni Bussi, Daniel Heinlein, Alessandro Laio
- 机构：Queen Mary University of London, Independent Researcher, International School for Advanced Studies (SISSA)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19174v1) · [PDF](https://arxiv.org/pdf/2612.19174v1)

## TLDR
Analyzing 107,078 molecular machine-learning training trajectories, this study shows that checkpoint-selection strategies strongly affect generalization and hyperparameter selection, with post-hoc validation-best selection yielding the best generalization in most cases even though patience-based early stopping is more commonly reported.

## Abstract
While molecular machine-learning research has devoted substantial attention to representations, architectures, and hyperparameter optimization, the impact of checkpoint selection is frequently underreported and has received limited direct study for molecular-modeling applications. In the present study, by analyzing 107,078 completed training trajectories for two low-data molecular machine learning case studies, we investigate, in several machine-learning models, the impact of checkpoint selection on generalization and hyperparameter selection. In the present study we demonstrate that i) checkpoint-selection strategies can strongly impact molecular machine-learning outcomes such as generalization and sensitivity to hyperparameter choices, and ii) although patience-based early stopping was reported more frequently than post-hoc validation-best or final-checkpoint selection in extensive corpora of recent publications in the molecular machine-learning literature examined here, post-hoc validation-best selection yields the best generalization among the evaluated strategies in a large majority of our case studies.
