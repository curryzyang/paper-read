# Binarization in low-rank approximation and non-negative matrix factorization

- 区域：速读区
- 排名：12
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Alexander Sietsema, Deanna Needell, Yaniv Plan
- 机构：University of California, Los Angeles, University of British Columbia
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45586v1) · [PDF](https://arxiv.org/pdf/2612.45586v1)

## TLDR
This paper provides a geometric interpretation and empirical evaluation of how binarizing continuous input data affects non-negative matrix factorization for reconstruction and matrix completion, showing that quantization can substantially improve or harm inference depending on the data structure and offering practical guidance on when to binarize.

## Abstract
Non-negative matrix factorization (NMF) is a ubiquitous tool for analyzing high-dimensional data. In many data science applications, practitioners prefer to quantize input data in order to improve memory efficiency, remove noise, or understand simpler properties of the data. The effects of this decision are relatively underexplored in the context of NMF. Past work on near-low-rank matrix completion has surprisingly indicated that binarizing (2-quantizing) continuous input data can provide improved inference on binary tasks compared to using the original, non-binarized data as input. In this paper, we explore the effects of binarization on NMF for reconstruction and matrix completion tasks. We provide a new geometric interpretation of the behavior of low-rank matrix approximation for binarization. In synthetic and real-data experiments, we demonstrate situations in which quantization dramatically improves inference for NMF, as well as situations in which it harms inference. Our goal is to provide practical guidance on when to quantize for real-world applications.
