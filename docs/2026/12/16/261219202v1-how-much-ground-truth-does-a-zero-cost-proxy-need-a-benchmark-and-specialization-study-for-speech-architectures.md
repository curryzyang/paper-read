# How much ground truth does a zero-cost proxy need? A benchmark and specialization study for speech architectures

- 区域：速读区
- 排名：5
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Naeem Shahabi Sani, Ferial Najiantabriz, Shayan Shafaei, Dean F. Hougen
- 机构：University of Oklahoma
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19202v1) · [PDF](https://arxiv.org/pdf/2612.19202v1)

## TLDR
The paper introduces SC-ZCP-Bench for speech architectures and finds that automatic zero-cost proxy specialization requires only about 50 in-domain models for most of its gain, but evolved proxies still do not surpass the best fixed rankers like FLOPs or nwot.

## Abstract
Zero-cost proxies rank untrained networks from a single forward/backward pass. But automatic proxy design has been studied primarily in vision. We introduce SC-ZCP-Bench, a keyword-spotting proxy-evaluation benchmark with 1{,}000 trained DS-CNN- and TC-ResNet-style architectures and three seeds per evaluation architecture. We report what is, to our knowledge, the first test-retest noise ceiling for a speech NAS resource ($ρ=0.953$ \ci{0.922}{0.972} on the TC-ResNet-style family). We ask how much in-domain ground truth is needed for automatic proxy specialization. Proxies evolved on vision only with genetic programming transfer weakly to the TC-ResNet-style family ($ρ=0.46\pm0.19$), while specialization with 50 speech models increases this to $0.70\pm0.06$. Specialization does not surpass current rankers: \texttt{nwot} reaches $0.864$, while FLOPs has the highest point estimate, $0.879$ \ci{0.837}{0.910} (CI overlapping \texttt{nwot}'s), and lies $0.07$ \ci{0.04}{0.11} below the ceiling. The protocol and success criteria were pre-registered, and the major results are reproduced on 550 additional architectures trained after the claims were fixed.
