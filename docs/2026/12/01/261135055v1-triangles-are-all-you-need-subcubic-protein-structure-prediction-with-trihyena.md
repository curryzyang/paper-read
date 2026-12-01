# Triangles Are All You Need: Subcubic Protein Structure Prediction with TriHyena

- 区域：速读区
- 排名：7
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Alireza Moradzadeh, Ben Fauber, Youhan Lee, Nathaniel Corley, Rohith Krishna, David Baker, Michelle Gill, Emine Kucukbenli, Saee Paliwal, Olivia Viessmann
- 机构：University of Washington, NVIDIA
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35055v1) · [PDF](https://arxiv.org/pdf/2611.35055v1)

## TLDR
TriHyena is a gated FFT-based triangle mixer that reduces protein structure model triangle operations from cubic to O(L² log L) complexity while maintaining accuracy, enabling 1.5–7× faster training than TriAttn/TriMul and serving as an efficient substitute in models like RoseTTAFold3 and Genie2.

## Abstract
Triangle attention (TriAttn) and triangle multiplication (TriMul) are core operations in protein structure models, but their cubic scaling limits training and inference on large biomolecules. We introduce TriHyena, a gated FFT-based triangle mixer with O(L^2 logL) compute complexity. At sequence length 2048, TriHyena trains 3.2 - 7.0x faster than TriAttn and 1.5 - 1.7x faster than TriMul across NVIDIA B300, B200, H200, H100, and A100 GPUs, with further gains at wider pair representations. In reduced-scale RoseTTAFold3 (RF3) ablations, replacing TriAttn with TriHyena preserves baseline protein and protein-protein interface lDDT. Replacing both TriAttn and TriMul with TriHyena, yielding an all-TriHyena model, retains baseline lDDT for monomers and is close in lDDT (-0.04) for protein interfaces. In protein generation with Genie2, replacing TriMul with TriHyena yields comparable designability and diversity. TriHyena is thus an efficient substitute for TriAttn and TriMul, and a basis for architectures that further reduce computational cost. Code: https://github.com/NVIDIA-BioNeMo/nvSubquadratic .
