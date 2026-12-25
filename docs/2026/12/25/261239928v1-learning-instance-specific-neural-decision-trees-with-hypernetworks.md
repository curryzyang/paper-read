# Learning Instance-Specific Neural Decision Trees with Hypernetworks

- 区域：速读区
- 排名：11
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Simone Piaggesi, Francesco Spinnato, Martina Cinquini, Riccardo Guidotti
- 机构：ISTI-CNR Pisa, University of Pisa
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39928v1) · [PDF](https://arxiv.org/pdf/2612.39928v1)

## TLDR
The paper introduces HNDT, an end-to-end hypernetwork framework that generates instance-specific neural decision trees in the original feature space, providing intrinsic human-readable if–then explanations for each prediction while achieving predictive performance comparable to multilayer perceptrons and other strong tabular models.

## Abstract
Decision trees are widely used for their conceptual simplicity and inherently interpretable rule-based structure. However, their interpretability is typically achieved through a single global model, which can limit predictive performance on complex tabular tasks, compared with modern black-box methods. Moreover, many decision-support applications primarily require explanations of individual predictions, rather than global model understanding. Motivated by this, we introduce Hypernetwork-based Neural Decision Trees (HNDT), an end-to-end framework for learning instance-specific decision trees with hypernetworks. By combining the expressive power of deep neural networks with the interpretability of decision trees, HNDT derives its predictive capacity from a continuum of locally adapted trees rather than a single global tree. Each generated tree operates directly in the original feature space, providing human-readable if--then rules that explain its prediction. Unlike post-hoc explanation methods, HNDT produces intrinsic, rule-based explanations directly from its predictive mechanism, without relying on external approximations. Experiments on diverse tabular benchmarks show that HNDT outperforms linear models and conventional decision trees, while achieving predictive performance comparable to multilayer perceptrons, instance-specific linear predictors, and explainable boosting machines. These results demonstrate the potential of HNDT for accurate and intrinsically interpretable tabular learning.
