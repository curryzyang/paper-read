# Explainable Machine Learning for Non-Technical Loss Detection in Power Systems

- 区域：速读区
- 排名：11
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Nikolaos Pavlidis, Christos L. Athanasiadis, Vasileios Perifanis, Pavlos S. Efraimidis, Theofilos A. Papadopoulos
- 机构：Democritus University of Thrace, Aristotle University of Thessaloniki
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49254v1) · [PDF](https://arxiv.org/pdf/2612.49254v1)

## TLDR
This paper proposes an explainable machine learning framework for detecting non-technical losses in power distribution systems using real conventional-meter data from HEDNO, showing that ensemble models such as CatBoost achieve strong detection performance while SHAP and permutation importance provide interpretable insights and support competitive results with a reduced feature set.

## Abstract
Non-Technical Losses (NTLs), such as electricity theft or metering irregularities, remain a persistent challenge for power distribution systems, leading to substantial financial losses and operational inefficiencies. In this study, we extend previous work on NTL detection by incorporating explainable machine learning (ML) techniques and evaluating emerging model architectures. Using a real-world dataset from the Hellenic Electricity Distribution Network Operator (HEDNO), we perform an in-depth analysis of consumption data collected from traditional meters. Beyond conventional models, we evaluate the potential of modern transformer-based architectures in capturing complex sequential trends in consumption. A key novelty of this work lies in its focus on explainability: we integrate Shapley values and Permutation Importance to interpret model predictions, offering actionable insights to utility providers and domain experts. Our experimental results demonstrate that ensemble models, particularly CatBoost, achieve strong performance in detecting NTLs, with confirmed NTL cases accounting for over 60% of the highest-risk customers when the number of customers inspected equals 10% of the number of confirmed NTL cases. Furthermore, we show that comparable predictive performance can be maintained using a reduced set of carefully selected features, enhancing both efficiency and explainability.
