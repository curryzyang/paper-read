# Quantifying Identity Leakage in Repeated-Measurement Machine Learning

- 区域：速读区
- 排名：13
- 匹配度：2.8/10
- 来源：arxiv
- 作者：Mihir Parashar, Aarya Bajaj
- 机构：University of Wisconsin--Madison, Illinois Mathematics and Science Academy
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19212v1) · [PDF](https://arxiv.org/pdf/2612.19212v1)

## TLDR
The paper presents a pre-training audit that quantifies identity leakage in record-wise repeated-measurement machine learning, showing that a trivial identity-recognition classifier can achieve accuracy at least ρ̃κ and often matches or exceeds task models, while subject-disjoint evaluation exposes large performance drops.

## Abstract
In repeated-measurement data, each subject contributes many trials or windows, so a model evaluated with a record-wise split can score well by recognizing the subject instead of solving the task. Subject-disjoint evaluation avoids this, but it cannot say whether an existing record-wise result is evidence. We show that a record-wise protocol admits a classifier of accuracy at least $\tildeρκ$, where $\tildeρ$ is subject re-identifiability and $κ$ is the share of records whose label equals their subject's modal training label. Both factors are estimated from the data before the target model is trained, and the classifier that attains the bound is identity prediction followed by a training-label lookup. On two gait datasets, this identity-only classifier reaches 99.3% and 96.1% window-level accuracy, matching or exceeding every model trained on the diagnosis, while the best window-level subject-disjoint accuracies are 75.7% and 63.7%. When we vary $κ$ by relabeling gaitndd, a random forest's leakage gap tracks it ($r=0.98$), and on EEG, the audit predicted a large effect before any task model was trained (identity-only accuracy 94.6%). On EEG, the restricted permutation test passes a random forest whose record-wise score the audit flags, because the two answer different questions. We also measure a model-selection channel that subject-disjoint splitting does not close, and show that folds formed over walk files rather than subjects account for part of a published gaitpdb result.
