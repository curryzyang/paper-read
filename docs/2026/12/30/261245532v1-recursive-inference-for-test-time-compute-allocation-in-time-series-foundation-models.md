# Recursive Inference for Test-Time Compute Allocation in Time-Series Foundation Models

- 区域：速读区
- 排名：2
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Hui Chen, Shen Xu, Vikas Singh
- 机构：Peking University, University of Wisconsin--Madison
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45532v1) · [PDF](https://arxiv.org/pdf/2612.45532v1)

## TLDR
Recursive inference uses a reasoning model to propose, evaluate, and revise task-specific compute programs that revisit selected frozen blocks and token representations in time-series foundation models, reducing test MSE by 4.02% on average across 56 tasks at only 1.28× the baseline encoder-block evaluations per forecast.

## Abstract
Pretrained time-series foundation models typically execute the same sequence of blocks once, independent of what the forecasting task is. But different tasks may benefit from spending additional computation, possibly at different locations within a frozen model. We investigate here how a limited inference budget can be allocated to improve forecasting without updating model parameters. We define compute programs that revisit selected consecutive blocks, control the number and size of repeated updates, and specify which token representations are modified. Their compute cost is known in advance, but their forecasting benefit must be measured. Recursive inference uses a reasoning model to propose programs, evaluate their effects on historical forecasting windows, and revise subsequent proposals using the measured results. Later held-out windows can determine whether a program should be deployed, after which it will remain fixed throughout testing. We find that this simple idea, across 56 tasks from 14 datasets, reduces test MSE by 4.02% on average, at only 1.28 times the baseline encoder-block evaluations per forecast.
