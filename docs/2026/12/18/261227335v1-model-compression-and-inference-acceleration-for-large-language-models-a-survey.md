# Model Compression and Inference Acceleration for Large Language Models: A Survey

- 区域：速读区
- 排名：3
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Weizhong Huang, Yuexiao Ma, Xiawu Zheng, Liujuan Cao, Rongrong Ji
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27335v1) · [PDF](https://arxiv.org/pdf/2612.27335v1)

## TLDR
This survey unifies model compression and inference acceleration for LLMs from an end-to-end deployment perspective, offering a request-level latency/memory framework across nine method families, guidance on preserving key capabilities, an interaction matrix for combining methods, and a four-step deployment workflow across serving scenarios.

## Abstract
As large language models (LLMs) scale, multimodal contexts and reasoning chains grow longer. Shared weights dominate static costs, while sequential decoding and growing key-value (KV) caches drive per-request costs. To lower these costs, model compression reduces weight storage or computation offline, while inference acceleration cuts computation and memory traffic at runtime. Most surveys treat the two paradigms separately. Even those covering both offer limited guidance on three questions. When should practitioners choose model compression or inference acceleration? How can they preserve key capabilities? How can they combine methods to improve end-to-end efficiency? To answer these questions, we survey both paradigms from a unified deployment perspective. First, we develop a request-level latency and memory framework linking serving systems to nine method families: quantization, pruning, distillation, low-rank decomposition, efficient architectures, prompt and visual-token compression, KV-cache optimization, speculative decoding, and adaptive computation. Drawing on text and multimodal benchmarks, we show how architecture, batch size, context length, and modality shift bottlenecks and affect end-to-end gains. Second, we explain why stable averages can mask sharp declines in multi-step reasoning, long-range recall, and visual perception. We review safeguards including sensitive-unit protection, nonuniform budget allocation at six levels, error repair, exact verification, and fine-grained testing. Third, we synthesize reported results and mechanism-based assessments in an interaction matrix showing when combinations may amplify speedups, restore accuracy, yield diminishing returns, compound errors, or cause system conflicts. Finally, we derive a four-step deployment workflow for five serving scenarios and outline four open research directions.
