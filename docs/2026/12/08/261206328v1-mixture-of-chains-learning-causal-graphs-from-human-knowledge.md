# Mixture-of-Chains: Learning Causal Graphs from Human Knowledge

- 区域：速读区
- 排名：8
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Yuantao Wei, Huiling Liao, Ryan Feng Lin, Xiaoning Qian, Shuai Huang
- 机构：Illinois Institute of Technology, Mississippi State University, University of Washington, Texas A&M University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06328v1) · [PDF](https://arxiv.org/pdf/2612.06328v1)

## TLDR
**TLDR:** The paper proposes Mixture-of-Chains (MOC), a framework that learns globally consistent causal graphs directly from noisy, heterogeneous human pairwise causal judgments by modeling them as a mixture of latent causal chains and aggregating these chains into a DAG, showing that human knowledge can serve as a primary source for causal structure discovery.

## Abstract
Human causal knowledge offers a valuable yet underexplored source of structural information for causal discovery. However, eliciting and using such knowledge can be nontrivial, since causal beliefs are typically heterogeneous across individuals and human judgments can be noisy. Existing methods tend to treat human input as auxiliary constraints or priors, failing to capture the underlying causal structure and frequently yielding unreliable or cyclic graphs. In this paper, we propose Mixture-of-Chains (MOC), a framework for directly learning causal graphs from human causal judgments by modeling them as a mixture of latent causal chains. Each chain represents a coherent pathway within human belief structures, which allows MOC to capture variations across individuals and reasoning contexts. The framework adaptively extracts these chains from noisy inputs and integrates them into a globally consistent causal graph. Experiments on synthetic Bayesian network benchmarks and real human data show that MOC can effectively recover the ground-truth causal structures with strong robustness to input noise and inter-subject variability, supported by the theoretical analysis for recovery conditions. These results suggest that human knowledge can serve not merely as a supplement to data-driven methods, but as a primary source for causal structure learning, and highlight the promise of chain-level modeling for reliable causal discovery.
