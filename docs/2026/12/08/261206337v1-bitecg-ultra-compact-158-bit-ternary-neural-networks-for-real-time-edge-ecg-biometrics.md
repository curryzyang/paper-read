# BitECG: Ultra-Compact 1.58-bit Ternary Neural Networks for Real-Time Edge ECG Biometrics

- 区域：速读区
- 排名：12
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Youssef Elmir, Larbi Boubchir
- 机构：University of Paris 8, École supérieure en Sciences et Technologies de l'Informatique et du Numérique
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06337v1) · [PDF](https://arxiv.org/pdf/2612.06337v1)

## TLDR
BitECG is an ultra-compact 1.58-bit ternary 1D CNN trained from scratch that achieves near-FP32 ECG biometric identification accuracy while fitting within sub-350 KB memory budgets and enabling 1.56–2.50 ms per-heartbeat inference on a single-thread CPU proxy, though validation on physical edge hardware remains future work.

## Abstract
Deep learning models for Electrocardiogram (ECG) biometric identification are accurate, but their memory and energy demands are hard to meet on edge hardware. This paper presents BitECG, an ultra-compact 1.58-bit ternary 1D convolutional neural network trained from scratch with quantization-aware training and edge-preserving signal refinements. Hardware feasibility is assessed without accelerator bias on a single-thread CPU benchmark that profiles memory, single-core latency, operation counts, and a theoretical CMOS energy model; identification is evaluated on ECG-ID, CYBHi, and Heartprint. BitECG reaches 88.46% record identification on Heartprint and 81.48% on ECG-ID, within 2.1~points of its FP32 student on Heartprint and 0.7~points above it on ECG-ID under identical whitened record scoring, with record-level EERs of 2.9%/5.1%, and 91.80%--73.21% on CYBHi under its published within-phase protocol (34.85%--41.54% cross-phase), at or near the FP32 baseline throughout. It converts 97.0%--97.8% of FP32 multiply-accumulate operations into ternary bit operations, and needs only 0.15--0.28~MB of weight storage, 17--66~KB of peak activation RAM, and 1.56--2.50~ms per heartbeat at standard width. These results indicate that high-precision continuous ECG biometrics fit within sub-350~KB budgets on microcontroller-class hardware. Nonetheless, the budgets are estimated on a single-thread CPU proxy; validation on physical edge platforms remains future work.
