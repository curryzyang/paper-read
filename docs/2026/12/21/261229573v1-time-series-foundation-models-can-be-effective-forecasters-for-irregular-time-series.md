# Time Series Foundation Models Can Be Effective Forecasters for Irregular Time Series

- 区域：速读区
- 排名：12
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Chin-Chia Michael Yeh, Minghua Xu, Leo Arnal, Mukul Goyal, Jingze Sun, Yuhan Ellen Song, Surya Vamsi Kurella, Aravind Padmasanan, Udaya Prasad Vakalapudi, Abhinav Ayush, Praneet Pabolu, Kristal Curtis, Joseph Ross, Abhinav Mathur, Liang Gou
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29573v1) · [PDF](https://arxiv.org/pdf/2612.29573v1)

## TLDR
Frozen time series foundation models can effectively forecast sparse irregular time series by using an inference-time event-sequence interface that encodes each event’s value and inter-event interval, avoiding regular-grid imputation and improving next-event value and timing errors over grid-based interfaces and trained irregular baselines.

## Abstract
Time series foundation models (TSFMs) offer strong zero-shot forecasting across domains. Their ability to transfer without task-specific training makes them attractive for sparse irregular forecasting, yet they are typically applied to regularly sampled sequences. Inspired by temporal point process modeling, we study an inference-time event-sequence interface that represents each observed event by its value and inter-event interval, enabling frozen TSFMs to produce next-event value and timing forecasts without regular-grid imputation. On 85 Time-IMM series from nine dataset families, the event-sequence interface achieves lower normalized value MAE and MSE than regular-grid interfaces for each of the five evaluated TSFMs; both errors are also lower in 8 of 9 dataset families. Both interfaces use the same frozen TSFM checkpoint and are evaluated on the same held-out examples, providing evidence that the input interface can be an important performance bottleneck for frozen TSFMs on irregular time series. Compared with four trained irregular baselines, frozen TSFMs using the event-sequence interface achieve lower next-event value and timing errors. On seven EasyTPP datasets, frozen TSFMs using the event-sequence interface provide competitive next-event timing forecasts relative to TPP baselines trained on each dataset. Together, the results show that frozen TSFMs can effectively forecast sparse irregular time series through the event-sequence interface.
