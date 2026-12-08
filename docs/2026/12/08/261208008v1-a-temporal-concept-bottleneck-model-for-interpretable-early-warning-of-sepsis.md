# A Temporal Concept Bottleneck Model for Interpretable Early Warning of Sepsis

- 区域：速读区
- 排名：10
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Hassan Farooq
- 机构：Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08008v1) · [PDF](https://arxiv.org/pdf/2612.08008v1)

## TLDR
The paper proposes a temporal, self-supervised concept bottleneck model for sepsis early warning that uses a causal GRU to estimate 15 closed-form clinical concepts (SIRS/qSOFA/SOFA sub-scores and shock index) hour-by-hour and predicts sepsis solely from those concepts, yielding interpretable, concept-editable alerts that significantly outperform a static concept-only baseline but remain less accurate than a black-box XGBoost model.

## Abstract
Most sepsis early-warning models on the PhysioNet/CinC 2019 benchmark are black boxes, and the ones that carry an explanation use post-hoc methods (SHAP, attention) on an already-trained model, which cannot be audited or corrected at the level of clinical concepts. We propose a temporal concept bottleneck model: a causal GRU concept encoder updates an estimate of each clinical concept hour-by-hour, and a task head predicts sepsis from the concept vector alone, so every prediction is a function of named concepts and supports concept-level intervention. The concepts are the standard SIRS/qSOFA/SOFA sub-scores and shock index, computed from closed-form clinical formulas, so the encoder is trained by self-supervision with no manual labels and no LLM. On the full dataset (40,336 ICU stays, 1.55M patient-hours), scored with the official utility metric over 10 seeds with paired significance testing, the model reaches a mean utility of 0.292, against 0.201 for a static concept-only baseline and 0.399 for a black-box XGBoost model. The improvement over the static baseline is +0.091 (95% bootstrap CI [+0.078, +0.105], Wilcoxon p=0.002) and survives a full 2x2 ablation; the model stays significantly behind the black box on every metric, the expected cost of an interpretable-by-design architecture. A systematic concept-intervention test on 150 septic patients (4,500 interventions, binomial-tested against chance) finds that 10 of the 15 concepts move the prediction in the clinically correct direction significantly more often than chance, 2 are indistinguishable from chance, and 3 are significantly backwards, which we report as an open limitation. A temporal, self-supervised concept bottleneck recovers a real, statistically significant part of the accuracy gap between a naive concept-only model and a black box while keeping the reasoning inspectable and editable concept-by-concept.
