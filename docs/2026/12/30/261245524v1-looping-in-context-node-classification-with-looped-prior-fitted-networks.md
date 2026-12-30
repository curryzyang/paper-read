# Looping in Context: Node Classification with Looped Prior-Fitted Networks

- 区域：速读区
- 排名：1
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Jeongwhan Choi, Jonghyeok Shin, Jongwoo Kim, Woosung Kang, Noseong Park
- 机构：KAIST
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45524v1) · [PDF](https://arxiv.org/pdf/2612.45524v1)

## TLDR
A mechanistic study of graph prior-fitted networks shows that attention transfers labels early while message passing remains essential on homophilous graphs and optimal depth grows with homophily, motivating Looped NodePFN—a single repeating block with per-graph in-context depth selection—which uses one-tenth the parameters, nearly matches 12-layer average accuracy (64.0% vs. 64.6%), and predicts up to 5.1× faster, though it is less accurate on heterophilous graphs.

## Abstract
Prior-fitted networks (PFNs) for graphs classify nodes on arbitrary graphs in a single forward pass. However, how their predictions are formed across layers remains unclear. For tabular foundation models, mechanistic studies show that depth performs iterative refinement and that a single looped transformer block can recover a full-depth model. We investigate whether this holds for graphs, where each layer also performs one hop of propagation. Six mechanistic experiments on the 12-layer NodePFN across 23 benchmarks show that depth plays two roles. The attention branch transfers the labels in the first layer and becomes redundant and self-repairing in later layers. The message-passing branch remains necessary on homophilous graphs, where the loss caused by removing one hop persists to the last layer. The depth at which predictions form increases with homophily in both NodePFN and GraphPFN, and a two-class analysis explains why no fixed depth is optimal across homophily levels. We propose Looped NodePFN, which applies a single block repeatedly and selects its depth for each graph in context from held-out labeled nodes, without gradient updates or additional parameters. With one-tenth of the parameters, it achieves a mean score of 64.0%, compared with 64.6% for the 12-layer model, although it is less accurate on heterophilous graphs, and predicts up to 5.1 times faster once its depth is selected. Thus, a single block suffices for NodePFN, provided that its iterations and message-passing steps are chosen per graph.
