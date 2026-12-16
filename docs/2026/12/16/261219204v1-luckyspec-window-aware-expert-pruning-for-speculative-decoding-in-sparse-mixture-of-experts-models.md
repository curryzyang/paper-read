# LuckySpec: Window-Aware Expert Pruning for Speculative Decoding in Sparse Mixture-of-Experts Models

- 区域：速读区
- 排名：11
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Liangrui Li
- 机构：Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19204v1) · [PDF](https://arxiv.org/pdf/2612.19204v1)

## TLDR
LuckySpec is a training-free speculative-decoding verification framework for sparse MoE models that mitigates expert-union memory traffic by retaining and reusing each token’s core experts while selecting residual experts via normalized routing utility (CoPrune), optionally paired with protected-vocabulary, bounded-ledger acceptance relaxation (DriftGuard), improving decode throughput while preserving accuracy.

## Abstract
Speculative verification in sparse mixture-of-experts (MoE) language models activates an expanding union of distinct experts as the verification window grows, inflating device memory traffic. We introduce LuckySpec, a training-free verification framework with two modular components. First, CoPrune retains each token's top-$k_{\min}$ routed core experts, reuses window core experts at zero marginal expert-weight fetch cost, and selects residual experts by aggregate normalized routing utility with weight-sum-preserving renormalization. Second, DriftGuard optionally relaxes draft acceptance using a bidirectional protected-vocabulary mask and an $O(1)$-memory bounded leaky-integrator ledger of clipped log-probability deficits. On a single RTX PRO 6000 Blackwell GPU running Qwen3.8-125B (Qwen3.8-Flash-Next, 512 experts, top-10), pruning alone (LuckySpec-Prune) increases decode throughput by 18.7-20.1% over unpruned speculative decoding across Full GSM8K, HumanEval, and MATH-500 (488.9 -> 583.4, 549.4 -> 659.6, and 493.4 -> 585.7 tok/s) while matching aggregate accuracy (1,138/1,319, 154/164, and 369/500 vs. 1,137/1,319, 152/164, and 368/500), and LuckySpec-Full reaches 619-712 tok/s under workload-dependent accuracy trade-offs. On a 24 GiB NVIDIA L4 running Qwen4-35B-A3B in Strata, LuckySpec-Prune adds 5.9-12.3% decode throughput over a distilled 32K-vocab MTP drafter with near-baseline accuracy, and our zero-training CoPrune+/DriftGuard+ extensions lift standalone L4 decode gains to 20.8-33.0%, cut PCIe misses by 86.2% within-run (80.0% vs. unpruned) under a restricted 5,120-slot expert cache at 96% GSM8K, and turn $B=8$ concurrent speculative serving from a 10.9% slowdown into a 7.1% gain over batch autoregressive decoding.
