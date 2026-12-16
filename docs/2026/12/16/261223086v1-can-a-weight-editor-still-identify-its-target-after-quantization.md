# Can a weight editor still identify its target after quantization?

- 区域：速读区
- 排名：14
- 匹配度：3.0/10
- 来源：arxiv
- 作者：Dekun Yang
- 机构：Zhejiang University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23086v1) · [PDF](https://arxiv.org/pdf/2612.23086v1)

## TLDR
After quantization, a model can preserve every tested answer while losing the assignment information a weight editor needs to identify and authorize its target, whereas direct coordinate readout or storage-time reflection can restore that information—showing that edit authorization and edit consequences rely on distinct information.

## Abstract
A language model can keep every tested answer after compression while losing the information a particular editor needs to decide whom to update. We study corrections that identify an employee by a previous assignment. A valid move requires exactly one holder. We encode site counts in a single existing projection and prove that, under a span condition, a rank-one perturbation can change the inferred counts while preserving every logit along fixed transcripts. We derive an integer uniqueness test and a sharp worst-case bound for concentrating the count response into one column during storage. On 48 new panels, a direct readout restores all decision triples for Qwen2.5-3B-Instruct after four-bit rounding. On SmolLM2-135M-Instruct, the same readout passes no panel with a dense probe and all 48 with a coordinate probe. The model also answers correctly for both movers on 29 panels. In a separate 32-panel SmolLM2 experiment, a storage-only reflection preserves all outward and return decisions on every panel, compared with none for an angle-matched random reflection. Stochastic rounding also preserves every decision cycle. Only ten aligned panels recover all four mover answers, and none recovers every person's answers across the cycle. These results separate the information required to authorize an edit from the information required to generate its consequences.
