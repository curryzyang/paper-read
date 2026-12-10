# ResRound: Improving Native NVFP4 Training via Sparse Activation Residuals and Activation-Aware Weight Rounding

- 区域：速读区
- 排名：1
- 匹配度：4.0/10
- 来源：arxiv
- 作者：LuHan Zhang, Xinrui Yang, Shaohuai Shi
- 机构：Harbin Institute of Technology, Shenzhen
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11732v1) · [PDF](https://arxiv.org/pdf/2612.11732v1)

## TLDR
ResRound improves native NVFP4 training by identifying forward activation and weight quantization as the main accuracy bottleneck and correcting it with sparse BF16 activation residuals and activation-aware weight rounding, fused into the NVFP4 GEMM kernel to retain near-NVFP4 throughput.

## Abstract
Emerging 4-bit GEMM formats such as NVFP4 and MXFP4 provide markedly higher throughput with native hardware support, spurring efforts to close the gap between FP4 and BF16 training using methods like random Hadamard transforms and stochastic rounding. However, current approaches still show an accuracy deficit relative to BF16 when trained with the same token budget. In this paper, through controlled operand-level ablations, we analyze the source of this deficit and identify forward activation and weight quantization as key conditional contributors. In response, we introduce ResRound, which reduces quantization error to obtain better convergence than NVFP4 while maintaining NVFP4-level throughput via three new techniques. First, we leverage sparse activation residuals (SAR) by selecting large mean-centered activation outliers using a two-sided threshold and restoring them as a sparse BF16 residual, thereby reducing forward-pass computation error. Second, we propose activation-aware weight rounding (AWR), which uses sampled quantized activations to adjust specific E2M1 up/down rounding choices while keeping the native NVFP4 scaling factors unchanged. Third, we design a fused kernel that integrates residual selection, activation quantization, sparse BF16 correction, and NVFP4 GEMM into a single operation, minimizing the extra compute cost of SAR and AWR without altering the backward pass graph. On eight NVIDIA Blackwell GPUs, ResRound achieves $1.33\times$/$1.30\times$ the BF16 training throughput on Llama 2 7B/Llama 3.1 8B, while preserving 96.6%/96.3% of the throughput of the state-of-the-art NVFP4 implementation in Transformer Engine (TE-NVFP4). For GPT-2 345M and Llama 1.24B, ResRound recovers 30.7% and 40.0% of the final-5% mean validation-loss gap between TE-NVFP4 and BF16, respectively.
