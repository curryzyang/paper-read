# What Actually Matters in Parameter-Efficient Fine-Tuning? Scale and Placement Dominate Method and Precision Under a Consumer-GPU Budget

- 区域：速读区
- 排名：3
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Kanak Anil Malpani
- 机构：National Institute of Technology Tiruchirappalli
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11733v1) · [PDF](https://arxiv.org/pdf/2612.11733v1)

## TLDR
Under a consumer-GPU budget, base-model scale and adapter placement dominate PEFT method choice, rank, and weight precision, with scale delivering about 12.5× more accuracy per GB of VRAM than precision—making 4-bit quantization primarily an enabler for using larger models rather than a mere memory-saving compromise.

## Abstract
A practitioner with one consumer GPU and a specialized task faces four decisions: how large a base model to use, where to put adapters, which parameter-efficient fine-tuning (PEFT) method to use, and at what precision to hold the frozen weights. The literature answers the third at length and the others barely at all. We run the full cross-product of six PEFT methods (LoRA, QLoRA, DoRA, PiSSA, LoftQ, AdaLoRA), three base models (Qwen2.5-1.5B/7B, Llama-3-8B) and two math benchmarks (GSM8K, MATH) under one budget, three seeds per cell, with Holm-Bonferroni-corrected significance tests and matched RTX 4060/4090 profiling. The four decisions differ in value by over an order of magnitude. Ordered by effect on GSM8K accuracy: base-model scale (+12.10 points, 1.5B to 7B at fixed 4-bit precision), adapter placement (+5.80, attention-only to all-linear), adapter method (+2.20, LoRA to PiSSA), rank (+1.70, r=16 to 64) and weight precision (+0.80, 4-bit to BF16); the scale row spans 1.5B to 7B and the rest are measured at 1.5B. Normalized by the VRAM each decision costs, scale returns 3.56 points/GB against precision's 0.29, a factor of 12.5, so 4-bit quantization is better understood as the enabling step for the decision that matters most than as a memory-saving compromise. We also correct a framing error common in this area, including our own earlier report: an adapted 1.5B model does beat an unadapted 7B model (71.40 +/- 0.27 vs 68.50 +/- 0.42, p=0.001), but loses to an adapted 7B by 11.90 points and to 4-bit 7B adaptation by 9.10 points at equal memory, so adaptation substitutes for scale only when inference cost, not training memory, binds. The method ordering is identical across all models and benchmarks (Kendall's tau=1.0, p=0.003), but sub-point differences resolve only at 7B and 8B, where seed variance is tighter. Code and analysis scripts are released.
