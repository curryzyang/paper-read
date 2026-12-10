# LED-ML: Causal Lens of Layer-wise Energy Dissipation in LLM

- 区域：速读区
- 排名：6
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Sudharsan Vijayaraghavan
- 机构：Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11729v1) · [PDF](https://arxiv.org/pdf/2612.11729v1)

## TLDR
LED-ML is a lightweight hook-based observability toolkit that captures and visualizes LLM layer-wise forward activations and target-logit VJPs as text/GIF maps for intuitive causal debugging, training diagnostics, and internal-state analysis.

## Abstract
This paper presents an observability mechanism for LLM internals that simultaneously captures forward activations and Vector-Jacobian Products (VJPs) of target output logits. It provides lightweight, hook based implementation designed to extract runtime tensors and target gradients safely across layers. A down-sampled subset of these captured tensors are rendered into text based visual maps and Graphics Interchange Format(GIF) animations. This framework provides an illustrative and intuitive interface for analyzing the internal states and semantic interpretations of deep models, enabling architecture debugging, training diagnostics, and dynamic routing.
