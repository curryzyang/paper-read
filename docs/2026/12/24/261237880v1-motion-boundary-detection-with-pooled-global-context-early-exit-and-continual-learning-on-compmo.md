# Motion Boundary Detection with Pooled Global Context: Early Exit and Continual Learning on CompMo

- 区域：速读区
- 排名：11
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Andreas Hirnsperger, Bertram Taetz
- 机构：Wiener Neustadt University of Applied Sciences, IU International University of Applied Sciences
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37880v1) · [PDF](https://arxiv.org/pdf/2612.37880v1)

## TLDR
This paper evaluates TA-HRM, a fast–slow architecture with pooled global attention for 3D motion boundary detection on CompMo, finding that a fixed one-cycle exit is fastest and nearly best, learned or confidence-based exits do not clearly improve F1@5, overlapping attention windows modestly improve a local Transformer at higher latency, and the window midpoint alone provides a notable positional prior in continual evaluation.

## Abstract
We study TA-HRM, a fast-slow architecture with pooled global attention for detecting semantic boundaries in 3D motion. On CompMo, a fixed one-cycle exit was fastest on the same multidepth-supervised backbone and nearly matched the best deployable test F1@5 in both full-sequence and final-stage continual evaluation. Neither the learned halt-continue head nor a confidence rule showed a clear F1 gain over one cycle in paired test-sequence resampling. With frozen weights and the same decoder, overlapping attention windows improved the local Transformer from 0.8096 to 0.8162 IID F1@5 and raised recall near the original window edges, at about 31% higher forward latency. In shared-output domain-incremental evaluation, the window midpoint alone achieved 0.400 macro-F1@5, highlighting a positional prior in the annotation-defined task.
