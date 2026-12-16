# Survival Meta-Learning for Time-to-Event Treatment Effect: A Theory-to-Practice Blueprint

- 区域：速读区
- 排名：7
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Marco Barbero-Mota, Audrey Poinsot
- 机构：Vanderbilt University Medical Center, Ekimetrics
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19235v1) · [PDF](https://arxiv.org/pdf/2612.19235v1)

## TLDR
This paper introduces a modular taxonomy and step-by-step blueprint for survival meta-learners that estimate heterogeneous time-to-event treatment effects, and argues theoretically and empirically for Survival Stacking as the default configuration because it enables off-the-shelf machine learning without bespoke survival adaptations.

## Abstract
Knowing how a treatment changes the timing of an event, such as relapse, death, or churn, is what practitioners need to decide whom to treat and when. Survival meta-learners, which combine survival data fitting procedures with causal meta-learning strategies, have become a natural way to answer these questions by estimating how the treatment effect on time-to-event outcomes varies across individuals. Yet the number of possible combinations of survival data adaptation, meta-learning, and machine learning algorithms constituting survival meta-learners grows rapidly while no common formalism exists.As a result, it is unclear which assumptions each choice brings, which component should be swapped to better fit the realistic assumptions of the studied use case, and which combinations remain unexplored. This work bridges this gap for the static treatment setting by introducing a modular taxonomy of survival meta-learners. From this taxonomy, we de rive a step-by-step blueprint to build new survival meta-learners together with their identification assumptions. Finally, we provide theoretical and empirical arguments for adopting Survival Stacking as the default configuration, since it enables practitioners to use state-of-the machine learning architectures without bespoke survival adaptations.
