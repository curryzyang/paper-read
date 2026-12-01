# How to track your tangent space: the geometry of the linear representation hypothesis

- 区域：速读区
- 排名：1
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Wyatt Mackey, B. Christopher Rinderspacher, Piotr Franaszczuk, David L. Boothe
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34986v1) · [PDF](https://arxiv.org/pdf/2611.34986v1)

## TLDR
The paper shows that language-model interpretability is dominated by the tangent (linear, on-manifold) component of activations, while the \(J\)-lens depends materially on arbitrary off-manifold extensions that can be manipulated without changing model outputs.

## Abstract
We examine how local geometry shapes interpretability by studying the tangent structure of the activation manifold of language models: we show that hidden states can be decomposed into linear and multidimensional components by projection onto the tangent space. Using this decomposition, we then show that linear components dominate the interpretable signature of the network. We then perform a similar decomposition of the recently proposed $J$-lens, to concentrate its on-manifold versus off-manifold data. We give a full analytic description of a tangent-native $J$-lens, and show that the normal contribution to the $J$-lens depends on the off-manifold extension of the network: in particular, the workspace readout can be changed arbitrarily subject to mild technical constraints, which could prevent a misaligned network from being detected. Empirically, we show that there is not a simple fix for this: the on-manifold Jacobian shows substantial cancellation in mid-to-late layers, and the $J$-lens outputs materially rely on their off-manifold projection.
