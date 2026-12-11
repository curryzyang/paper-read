# Async Attention

- 区域：速读区
- 排名：8
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Jonas Knupp, Sohir Maskey, Philipp Scholl, Kristian Kersting
- 机构：TU Darmstadt, DFKI, Lab1141, Hessian.AI, Aleph Alpha Research
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13771v1) · [PDF](https://arxiv.org/pdf/2612.13771v1)

## TLDR
Async Attention delays each attention output’s use to later tokens/layers, taking attention off the decode critical path so it can overlap with subsequent layers, batch KV-cache reads, or run as sparse CPU retrieval over offloaded KV caches—reducing long-context attention-decode latency by 1.9–124× while keeping GPU memory constant at the cost of a ~0.3 percentage-point average accuracy drop.

## Abstract
Long-context LLM decoding is slow and memory-intensive since layers wait for attention to read a growing KV cache that fills scarce GPU memory. We introduce asynchronous attention (async attention), which delays the use of attention outputs to later steps, taking attention off the critical path. During decode, async attention can run in parallel with subsequent layers, be batched across adjacent tokens to share KV-cache reads, or run as sparse attention/retrieval on CPU over an offloaded KV cache / vector database, hiding its latency while keeping GPU memory usage constant. Prefill and sequence-parallel training are not sped up. We run controlled ablations at a scale of ~12B-parameter MoEs and ~3.5T training tokens. Average accuracy drops by 0.3 percentage points. In exchange, across context lengths of 128k-10M, async attention reduces the attention decode latency by 1.9-4.9x (dense on GPU), 3.3-7.5x (sparse on GPU), and at least 52-124x (sparse on CPU).
