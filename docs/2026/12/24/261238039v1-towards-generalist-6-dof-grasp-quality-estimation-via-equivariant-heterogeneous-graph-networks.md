# Towards Generalist 6-DoF Grasp Quality Estimation via Equivariant Heterogeneous Graph Networks

- 区域：速读区
- 排名：9
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Jibao Yuan, Zixiang Zhao, Wensong Xu, Shaofei Chen
- 机构：National University of Defense Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.38039v1) · [PDF](https://arxiv.org/pdf/2612.38039v1)

## TLDR
The paper introduces GENRE, a multi-detector training and benchmarking framework, together with GE-HGN, a lightweight plug-and-play equivariant heterogeneous graph network that generalizes 6-DoF grasp quality estimation across detectors, improving re-ranking AP and zero-shot transfer to unseen detectors and real-world grasping.

## Abstract
6-DoF grasping in clutter requires both pose generation and quality estimation. Modern detectors achieve strong pose generation, yet inaccurate quality estimation remains the primary bottleneck to reliable execution. While post-hoc re-ranking alleviates this bottleneck, existing methods rely on detector-specific pose distributions, which limits generalization. We develop GENRE, an efficient, scalable multi-detector training and benchmarking framework. Within GENRE, we propose GE-HGN, a lightweight, plug-and-play generalist estimator that models gripper-surface geometry with an equivariant heterogeneous graph network. On GraspNet-1Billion, it beats 18 baselines and raises average precision (AP) by +13.7/+11.1 on RealSense/Kinect. On EconomicGrasp, it adds +11.3/+11.0 to 63.3/56.2. In zero-shot transfer, it gains +14.8/+10.7 on unseen detectors, +4.6/+4.4 on GraspClutter6D, and +14.3% in real-world success.
