# MORS: Metric-ORthogonal Sparse Factorization for Loss-Aware LLM Compression

- 区域：速读区
- 排名：5
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Denis Makhov, Magauiya Zhussip, Stamatis Lefkimmiatis
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04379v1) · [PDF](https://arxiv.org/pdf/2612.04379v1)

## TLDR
MORS is a loss-aware sparse dictionary factorization framework for LLM compression that incorporates Kronecker-factored Fisher curvature into both orthogonal dictionary learning and compression allocation, consistently outperforming SVD-based low-rank baselines.

## Abstract
Sparse dictionary learning has shown advantages over SVD-based compression by providing a more flexible weight representation, yet loss-aware formulations have remained largely confined to low-rank methods. We introduce $\mathbf{MORS}$, a loss-aware sparse dictionary learning framework that incorporates second-order information from a Kronecker-factored empirical Fisher approximation into both the factorization objective and compression allocation. MORS optimizes the factorization directly in the original weight domain while constraining the dictionary to be orthogonal under the activation-side curvature metric. The general formulation supports full output-side curvature, while a diagonal surrogate decouples sparse support selection and admits efficient closed-form updates. Across diverse model families and compression ratios, MORS consistently outperforms strong SVD-based baselines, establishing loss-aware sparse dictionary compression as a competitive alternative to low-rank factorization.
