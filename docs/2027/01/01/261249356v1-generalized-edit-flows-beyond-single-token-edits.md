# Generalized Edit Flows Beyond Single-Token Edits

- 区域：速读区
- 排名：4
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Zhiqi Li, Yuchen Zhu, Fred Zhangzhi Peng, Duowen Chen, Molei Tao, Bo Zhu
- 机构：Georgia Institute of Technology, Duke University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49356v1) · [PDF](https://arxiv.org/pdf/2612.49356v1)

## TLDR
The paper introduces Generalized Edit Flows, a framework for discrete generative flows over arbitrary structured objects and multi-token operations that derives closed-form transition rates and exact conditional sampling from operation graphs, recovers masked diffusion and Edit Flows as special cases, and substantially improves structural validity by jointly editing constrained units—raising MNIST quadtree validity from 0.06% to 65.9% and QM9 SMILES validity from 57.9% to 78.5%.

## Abstract
Masked diffusion and Edit Flows operate on token sequences with single-token edits. Yet many natural units of generation, from matched parentheses to the children of a tree node, span multiple tokens. Splitting these units into separate edits complicates constraint preservation and discards their dependencies under independent parallel sampling. We introduce Generalized Edit Flows, a framework for discrete generative flows over arbitrary objects and operations. We derive closed-form conditional transition rates from shortest-path distances in the operation graph and establish exact conditional sampling at arbitrary step sizes whenever an alignment exists. Our framework recovers masked diffusion and Edit Flows as special cases. By operating directly on structured objects without serialization, edits can preserve structural constraints throughout generation. A single edit can also write multiple dependent tokens jointly, and we show that grouping decisions into a single edit reduces the minimum KL divergence to a factorized distribution over edits by exactly their total correlation. On MNIST quadtrees with four network calls, editing individual quadrants directly on the tree improves validity from 0.06% to 32.1%, and jointly expanding all four quadrants further raises it to 65.9%. On QM9 with eight network calls, adding matched parentheses, ring closures and molecular fragments to Edit Flows improves SMILES validity from 57.9% to 78.5% under the same backbone and training budget.
