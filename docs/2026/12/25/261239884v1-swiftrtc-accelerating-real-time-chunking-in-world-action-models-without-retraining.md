# SwiftRTC: Accelerating Real-Time Chunking in World Action Models Without Retraining

- 区域：速读区
- 排名：8
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Jiaming Tan, Guodong Lv, Yixing Zhang, Xiangrui Wang, Daquan Zhou, Yuchao Yang, Yuqi Su
- 机构：Peking University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39884v1) · [PDF](https://arxiv.org/pdf/2612.39884v1)

## TLDR
SwiftRTC accelerates inference-time real-time chunking in world action models without retraining by identifying action-independent context (AutoAct), restricting attention backpropagation to action queries (FC-VJP), and overlapping the next video step with the current action update (XSO), achieving 1.71–2.40× speedups with bitwise-equivalent output and an 86.7% conveyor-grasping success rate on a dual-arm robot.

## Abstract
Training-time real-time chunking (RTC) incurs computational and time overhead, while inference-time RTC adds guidance latency. SwiftRTC preserves the original RTC update on existing world action models (WAMs) without retraining. AutoAct identifies action-independent context, frozen-context VJP (FC-VJP) restricts attention backpropagation to action queries, and cross-step overlap (XSO) executes the next video step concurrently with the current action update. Across OpenWAM, Phoenix-MWA, Flex-$π$ and EWAM, SwiftRTC accelerates CUDA-graph-optimized RTC by 1.71$\times$ to 2.40$\times$ on RTX PRO 6000 and H800 GPUs, with bitwise agreement in deterministic FP32 reference tests. On a dual-arm AgileX PiPER robot at 30 Hz, SwiftRTC achieved a conveyor grasping success rate of 86.7% on the same Phoenix-MWA checkpoint, versus 53.3% for naive async and 13.3% for inference-time RTC.
