# Trajectory-Adaptive UAV GPS Spoofing Detection via Unsupervised Domain Adaptation with a Learnable Alignment Matrix

- 区域：速读区
- 排名：5
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Sajan Bhujel, Fuhao Li, Jielun Zhang, Musabbir Al Momit, Yutian Pang, Jueming Hu
- 机构：The University of Texas at Austin, University of North Dakota, La Sierra University, University of Oklahoma
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41504v1) · [PDF](https://arxiv.org/pdf/2612.41504v1)

## TLDR
The paper proposes TA-UAV, a trajectory-adaptive UAV GPS spoofing detector that formulates cross-trajectory detection as unsupervised domain adaptation, combining a GRU feature extractor and DANN with a learnable alignment matrix to transfer knowledge from labeled source trajectories to unlabeled target trajectories and improve detection under random, replay, and stealth attacks.

## Abstract
Uncrewed Aerial Vehicles (UAVs) rely heavily on Global Positioning System (GPS) measurements for safe navigation, making them vulnerable to spoofing attacks. Most existing spoofing detectors are trained for specific flight tasks and may degrade on trajectories with different flight dynamics due to trajectory-induced domain shift. To address this limitation, this paper proposes TA-UAV, a deep learning-based trajectory-adaptive GPS spoofing detector that formulates cross-trajectory spoofing detection as an unsupervised Domain Adaptation (DA) problem. TA-UAV integrates a Gated Recurrent Unit (GRU) feature extractor and Domain-Adversarial Neural Network (DANN) objectives to facilitate knowledge transfer from labeled source-domain trajectories to unlabeled target-domain trajectories. In addition, TA-UAV introduces a learnable alignment matrix that rotates, rescales, and mixes the coordinates of each target-domain GPS window to facilitate domain alignment. TA-UAV is evaluated under random, replay, and stealth attacks and achieves the highest F1-score across all source-target trajectory-domain pairs under each attack. Compared with DANN alone, it improves the F1-score by 7.4, 33.6, and 20.9 percentage points. TA-UAV also maintains high F1-scores under persistent attacks and is further evaluated across different training and testing attack rates. Moreover, it reduces the average source-target Wasserstein distance by approximately 64.6% compared with the source-only GRU. Our results further show that the TA-UAV framework can be readily extended to other DA methods, such as Correlation Alignment (CORAL), Maximum Mean Discrepancy (MMD), and Joint Adaptation Network (JAN), improving their F1-scores under all three attacks.
