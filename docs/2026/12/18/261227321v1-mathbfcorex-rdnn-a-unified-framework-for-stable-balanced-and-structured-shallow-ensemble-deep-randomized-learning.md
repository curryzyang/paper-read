# $\mathbf{CoreX}$-RdNN: A Unified Framework for Stable, Balanced, and Structured Shallow \& ensemble deep Randomized Learning

- 区域：速读区
- 排名：5
- 匹配度：3.8/10
- 来源：arxiv
- 作者：A. Rahaman, M. Sajid, M. Tanveer
- 机构：Indian Institute of Technology Indore
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27321v1) · [PDF](https://arxiv.org/pdf/2612.27321v1)

## TLDR
The paper proposes **CoreX-RVFL/CoreX-edRVFL**, a unified extension of randomized RVFL networks that combines trimmed-mean hidden activation stabilization, correlation-based direct-link feature balancing, and graph-Laplacian feature structuring to improve stability, balance, and generalization in both shallow and ensemble deep randomized learning.

## Abstract
RVFL networks enable efficient training by keeping the random input-to-hidden weights fixed and estimating only the output weights using standard ridge regularization. The output layer of RVFL combines the hidden features with the original inputs, which reach it through the direct link. However, extreme hidden activations in RVFL networks can influence the model's predictions, and direct links can carry redundant information from correlated inputs, which can hinder prediction. Standard ridge regularization also penalizes output weights individually, even when the corresponding features are strongly related.} To address these limitations, we propose the $\mathbf{Core}$ $\mathbf{E\!x}$tension of RVFL ($\mathbf{CoreX}$-RVFL), a unified framework {with three complementary modules.} $(i)$ $\mathbf{CoreX}$-RVFL-S (\textit{Stabilization Module}) {uses the mean of the non-extreme activations of each hidden feature and centers all activations of that feature using this mean, so that extreme activations have less influence on the center used for the output layer.} $(ii)$ $\mathbf{CoreX}$-RVFL-B (\textit{Balancing Module}) {uses signed Pearson correlation to select input features for the direct link and thereby limit the redundant information passed to the output layer.} $(iii)$ $\mathbf{CoreX}$-RVFL-G (\textit{Graph Structuring Module}) {incorporates relationships among the combined input and hidden features into output-weight estimation. It connects pairs of features in an undirected graph when their absolute Pearson correlation exceeds a threshold. The resulting graph Laplacian penalizes differences between the output-weight vectors of connected features.} We further introduce $\mathbf{CoreX}$- ensemble deep RVFL ($\mathbf{CoreX}$-edRVFL), which {applies the same modules at each layer of an ensemble deep network and combines the layer predictions by majority voting.
