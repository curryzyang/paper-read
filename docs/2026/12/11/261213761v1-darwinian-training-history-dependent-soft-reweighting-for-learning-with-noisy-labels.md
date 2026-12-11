# Darwinian Training: History-Dependent Soft Reweighting for Learning with Noisy Labels

- 区域：速读区
- 排名：1
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Mahmoud Keshavarzi
- 机构：University of Cambridge
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13761v1) · [PDF](https://arxiv.org/pdf/2612.13761v1)

## TLDR
Darwinian Training is a single-network method for learning with noisy labels that estimates each sample’s fitness from its EMA-smoothed training history—cross-entropy loss, observed-label confidence, and loss instability—and uses it to softly reweight all samples with strictly positive weights, avoiding clean validation data and a second network while outperforming several baselines on CIFAR-10, CIFAR-100, and Fashion-MNIST under symmetric label noise.

## Abstract
Deep neural networks can memorise corrupted training labels, compromising generalisation. Existing methods address label noise through sample selection, robust objectives, multi-network training, or meta-learning with clean validation data. We introduce Darwinian Training, a single-network method that estimates each sample's fitness from its training history and continuously adapts that sample's contribution to the loss. All samples remain in training with strictly positive weights, and the method requires neither clean validation data nor an additional network. We compare Darwinian Training with six baselines including standard training, an approximately mean-matched random-weight control, Co-teaching, Generalized Cross Entropy (GCE), Meta-Weight-Net (MW-Net), and tilted empirical risk minimisation (TERM). We evaluate these methods on CIFAR-10, CIFAR-100, and Fashion-MNIST under 20-60% symmetric label noise, using a common backbone, five random seeds per setting, and paired statistical tests. Darwinian Training achieves the best mean rank among the six single-network methods and the highest final-epoch accuracy among all seven methods at every tested noise level on CIFAR-100. Averaged across the nine dataset-noise settings, its accuracy is 0.31 percentage points below that of the two-network Co-teaching method. Across 45 paired comparisons with single-network baselines, Darwinian Training is significantly better in 35 and significantly worse in one after false-discovery-rate correction. The resulting adaptive weights distinguish clean from corrupted examples, with the mean weight for clean examples being 1.5-10 times that for corrupted examples, whereas the corresponding ratio remains close to one for the random control. Component ablations suggest that historical cross-entropy loss is the strongest contributor to weight separation under the evaluated conditions.
