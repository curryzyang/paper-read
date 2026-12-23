# HAMP: Hessian Aware Automatic Mixed Precision QAT for Resource Constrained AI Systems

- 区域：速读区
- 排名：1
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Abhijeet Manoj Pal, Adithya Thonse, Manu Mathew
- 机构：Texas Instruments
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35715v1) · [PDF](https://arxiv.org/pdf/2612.35715v1)

## TLDR
HAMP is a fully automatic, deterministic Hessian-aware mixed-precision QAT pipeline that assigns hardware-constrained per-layer bitwidths via greedy sensitivity-based allocation and binary-search calibration, enabling accurate, compressed, and faster MCU deployment across classification, regression, anomaly detection, and forecasting tasks.

## Abstract
Resource constrained AI Systems require aggressive model compression while preserving accuracy. Existing quantization methods are ill suited for this setting. Post Training Quantization (PTQ) fails on small, domain-specific datasets which are prevalent in microcontroller (MCUs) applications. Uniform Quantization Aware Training (QAT) assigns identical bitwidths to all layers regardless of sensitivity. This causes catastrophic accuracy loss on regression tasks and models are not compressed as they could have been. We present HAMP, a fully automatic, deterministic, Hessian aware mixed precision QAT pipeline that assigns hardware constrained bitwidths per layer. It uses a greedy algorithm and automatically selects the target average bitwidth using a binary search over calibration runs. On a regression task, HAMP recovers model performance where uniform 8-bit QAT fails completely (R$^2$: -172 to 0.99). It also achieves 1.03x-1.73x faster inference over uniform 8-bit QAT and 1.3x-5.5x SRAM reduction over float32 baselines for classification datasets. It is validated across 23 datasets spanning classification, regression, anomaly detection and forecasting on commercially available MCU devices. It is also benchmarked at MLPerf Tiny benchmark datasets.
