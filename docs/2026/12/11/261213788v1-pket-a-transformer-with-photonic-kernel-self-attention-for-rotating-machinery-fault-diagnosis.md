# PKET: A Transformer with Photonic Kernel Self-Attention for Rotating Machinery Fault Diagnosis

- 区域：速读区
- 排名：9
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Ren-Xin Zhao
- 机构：Xiangtan University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13788v1) · [PDF](https://arxiv.org/pdf/2612.13788v1)

## TLDR
The paper proposes PKET, a Transformer that replaces standard self-attention with a trainable photonic-kernel self-attention mechanism based on photonic query–key inner products, enabling robust rotating-machinery fault diagnosis under noise, speed variation, and distribution shift while achieving strong macro-F1 in parameter-matched, noise-robustness, and label-limited settings.

## Abstract
Rotating-machinery fault diagnosis is challenged by interference and noise that mask weak fault signatures, speed-dependent changes that increase intra-class variability, and differing operating conditions between training and test data that can induce distribution shifts. To address this problem, a Photonic Kernel Self-Attention Mechanism (PKSAM) is proposed and incorporated into a Transformer encoder to construct a Photonic Kernel Enhanced Transformer (PKET). PKSAM uses a shared query/key projection and a trainable photonic feature map. The photonic kernel self-attention score is the photonic query-key inner product, with the return-event probability defining each scalar kernel value; the pairwise values form a kernel Gram matrix that is positive semidefinite under exact kernel probabilities. PKSAM row-normalizes the kernel Gram matrix to produce nonnegative attention weights and applies them to value vectors for aggregation. Five experiments on CWRU, JNU, MFPT, SEU, and UConn comprise a parameter-matched comparison, a held-out operating-condition evaluation, a noise-robustness evaluation under additive signal noise and photonic phase perturbation, different proportions of labeled training groups, and component ablations. In the parameter-matched comparison, PKET achieves the highest average macro-F1 of $0.9284\pm0.0689$, whereas the quantum self-attention baseline obtains a higher average macro-F1 in the held-out operating-condition evaluation, $0.6433\pm0.2728$ versus $0.6191\pm0.3198$ for PKET. PKET also achieves the highest macro-F1 at signal-to-noise ratios of 20 dB and 10 dB and across proportions of labeled training groups from 10\% to 100\%. These results demonstrate that PKSAM provides a new research and practical approach for fault diagnosis of rotating machinery.
