# Next-Generation ETA Prediction: Uncertainty-Aware Probabilistic Multi-Task Modeling for On-Demand Delivery

- 区域：速读区
- 排名：6
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Chi Zhang, Pierre Counathe, Jaydeep Thik, Jason Kim, Ziqi Jiang, Jie Qin, Wesley Cheung, Wen Ge, Bailey Kobuke, Lewis Warne, Michael Polino, Jianzhe Luo, Pradeep Varma, Sifeng Lin, Gayatri Iyengar
- 机构：DoorDash
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13759v1) · [PDF](https://arxiv.org/pdf/2612.13759v1)

## TLDR
DoorDash’s next-generation ETA system combines a FiLM-based probabilistic multi-task base model with an uncertainty-aware decision layer that optimizes delivery-time windows, improving MAE by 34.6%, on-time accuracy by 19.9%, and ETA consistency by 37.6% over its tree-based baseline in large-scale production A/B tests.

## Abstract
Accurate estimated time of arrival (ETA) prediction is central to on-demand delivery platforms, yet it must operate under rapid distribution shifts, heterogeneous geographies, merchant partners, and consumers, as well as long-tailed operational edge cases. At marketplace scale, ETAs represent a promise, where even small errors can compound into substantial impacts on consumer experience and operational efficiency.
  We present DoorDash's next-generation ETA system, built on four contributions. First, a Feature-wise Linear Modulation (FiLM) based Base Model supporting point and probabilistic output heads. Second, a multi-task architecture that jointly produces consistent ETAs across surfaces and geographies. Third, we cast consumer-facing ETA window generation as a constrained optimization problem and decompose it into a two-layer architecture that separates accuracy-focused modeling from business-aware policy. Fourth, we pair probabilistic Base Models with an uncertainty-aware Decision Layer policy.
  The system is deployed in production at DoorDash's global marketplace scale and validated through large-scale online A/B experiments. Against our historical tree-based baseline, the deployed Base Model iterations reduce prediction mean absolute error by 34.6%, improve on-time accuracy by 19.9%, and improve ETA consistency by 37.6%, accompanied by material annual improvements in Gross Order Value. Layering the uncertainty-aware Decision Layer policy on top raises the error reduction to 35.0% and the on-time-accuracy gain to 20.9% in shadow deployment; online A/B validation of that policy is the next step in its rollout.
