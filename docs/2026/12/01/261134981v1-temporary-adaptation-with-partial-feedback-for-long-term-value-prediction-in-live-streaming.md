# Temporary Adaptation with Partial Feedback for Long-Term Value Prediction in Live Streaming

- 区域：速读区
- 排名：2
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Chen Zhang, Weihao Liu, Xiaopeng Ye, Haiyuan Zhao, Xiao Zhang, Jun Xu
- 机构：Renmin University of China, Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34981v1) · [PDF](https://arxiv.org/pdf/2611.34981v1)

## TLDR
The paper proposes DELTA, a live-streaming LTV prediction framework that uses partial feedback from recent immature samples to pseudo-label and temporarily adapt a deployed model copy, while persistently training a base model only on mature true labels to reduce supervision lag without accumulating pseudo-label errors.

## Abstract
In live-streaming recommendation, users repeatedly interact with the same authors, making user-author long-term value (LTV) prediction important for sustained engagement. However, LTV labels become mature only after a fixed observation window. Models trained only on mature labels face a supervision lag: they serve current requests using supervision from older interactions, limiting their ability to adapt to recent distribution shifts. Recent immature samples provide partial feedback that can help reduce this lag. Existing methods either jointly model partial feedback and LTV targets or generate pseudo LTV labels for training. However, joint modeling may introduce conflicting gradients between objectives, while retaining pseudo-label updates can cause estimation errors to accumulate. We propose DELTA, a framework that uses partial feedback to generate pseudo LTV labels for adaptation on recent samples and decouples this temporary adaptation from persistent learning on mature true labels. Specifically, we train a privileged pseudo-labeler (PPL) that uses partial feedback as privileged information to generate pseudo LTV labels for recent samples, providing supervision for adaptation. DELTA maintains a base model trained only on mature true labels. Before each serving period, DELTA updates the base model on newly matured samples, then creates a copy of the base model and adapts the copy on recent pseudo-labeled samples. The adapted copy is deployed and discarded after serving, while the base model is retained for subsequent training. This separation prevents pseudo-label errors from accumulating in the base model and removes the need to correct these updates later. Experiments on real-world datasets demonstrate that DELTA consistently improves LTV prediction performance and support separating temporary adaptation from persistent learning.
