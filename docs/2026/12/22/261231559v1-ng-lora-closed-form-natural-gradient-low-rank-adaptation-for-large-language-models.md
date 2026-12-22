# NG-LoRA: Closed-Form Natural-Gradient Low-Rank Adaptation for Large Language Models

- 区域：速读区
- 排名：1
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Yan Wen, Zhaolu Kang, Siheng Wang, Shenghao Fu, Guang Yang, Chenhao Wei, Lingyu Jiang, Zhengtao Yao
- 机构：Peking University, Stevens Institute of Technology, Westlake University, University of Pennsylvania, University of Southern California
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31559v1) · [PDF](https://arxiv.org/pdf/2612.31559v1)

## TLDR
NG-LoRA constructs LoRA adapters in closed form by solving a rank-constrained K-FAC natural-gradient objective via curvature-weighted rank-\(r\) projection, achieving the best average accuracy across 7 benchmarks and 3 model backbones under matched training budgets while preserving LoRA’s throughput and memory footprint.

## Abstract
Low-rank adaptation (LoRA) and its variants have become the dominant paradigm for parameter-efficient fine-tuning (PEFT) of large language models. Existing data-aware initialization methods typically rely on a single signal--the pretrained weights, activation covariance, or gradient--when choosing the starting point for adapter optimization. We introduce NG-LoRA, which obtains the adapter factors by solving a rank-constrained natural-gradient objective in closed form and then trains them under the same budget as conventional adapters. Our method estimates Kronecker-factored curvature (K-FAC) from a single forward-backward pass over a small calibration set, computes the unconstrained natural-gradient step, and projects it onto the best rank-r approximation in the curvature-weighted norm using the Eckart-Young-Mirsky theorem. For fixed, damped layer-wise K-FAC factors, the resulting update is the exact rank-r minimizer of this quadratic surrogate; a per-layer trust-region rescaling is then applied as a stability safeguard, and the factors are injected into an unmodified LoRA module. Across 7 benchmarks and 3 model backbones, with six baselines on every backbone (eleven on Qwen2.5-7B), NG-LoRA and its DoRA variant rank first and second in average accuracy under a matched 1000-step budget, and NG-LoRA stays ahead when baselines are independently tuned or given an equal wall-clock budget that includes its one-time construction cost. After construction, it retains LoRA's training throughput and memory footprint. The gains emerge early: with 100 polish steps, NG-LoRA is within 1.1 points of its best GSM8K result across all evaluated budgets. With zero post-construction optimizer steps, the closed-form adapter is the strongest constructed initialization on Qwen2.5-7B and Llama-3.1-8B, and on Qwen2.5-7B it matches the average accuracy of a fully trained LoRA.
