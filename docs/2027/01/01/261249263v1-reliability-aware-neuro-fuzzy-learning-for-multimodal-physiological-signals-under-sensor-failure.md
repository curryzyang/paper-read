# Reliability-Aware Neuro-Fuzzy Learning for Multimodal Physiological Signals Under Sensor Failure

- 区域：速读区
- 排名：13
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Ubaida Fatima
- 机构：NED University of Engineering & Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49263v1) · [PDF](https://arxiv.org/pdf/2612.49263v1)

## TLDR
This study’s reliability-aware neuro-fuzzy gate for multimodal physiological affect prediction under sensor failure changed only a minority of decisions and did not consistently outperform equal fusion, revealing limited benefit from learned reliability weighting.

## Abstract
How often can fuzzy machine learning change an affect prediction when wearable sensors fail? We analyzed 1,060 windows from 15 WESAD participants using electrocardiography, electrodermal activity, respiration and electromyography. A conditional gate combined two representations of these four signals. One branch encoded 20 physiological descriptors as 100 adaptive Gaussian memberships. The other learned 64 convolutional features from wavelet scalograms. We trained it on participant-level out-of-fold predictions using 105 inner training sets and evaluated intact, missing-sensor and noisy recordings. A margin bound identified 8,019 of 9,540 window-condition cases (84.06%) in which no permissible gate setting could change the equal-fusion decision. The fitted gate changed 210 decisions, correcting 97 errors and introducing 81. Mean participant macro-F1 was 0.63319 versus 0.63241 for equal fusion (difference 0.00078, paired 95% bootstrap interval [-0.00401, 0.00570], two-sided p = 0.765). A separate binary ECG-EDA adaptation attained 55.32% balanced accuracy in 47 paired participants from QoL_Stress. The results identify two limits on reliability weighting. Most decisions were insensitive to the permissible weights, and among the remaining cases the learned rule did not consistently favor the more accurate representation.
