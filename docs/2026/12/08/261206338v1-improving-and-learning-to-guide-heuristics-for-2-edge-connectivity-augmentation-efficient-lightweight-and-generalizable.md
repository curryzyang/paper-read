# Improving and Learning to Guide Heuristics for 2-Edge-Connectivity Augmentation: Efficient, Lightweight, and Generalizable

- 区域：速读区
- 排名：5
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Kristijan Verović, Adrian Satja Kurdija, Stjepan Požgaj, Marin Šilić
- 机构：University of Zagreb, Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06338v1) · [PDF](https://arxiv.org/pdf/2612.06338v1)

## TLDR
This paper improves a greedy heuristic for 2-edge-connectivity augmentation via faster integrated reductions and introduces the first lightweight GNN-guided approach, trained on small graphs and using an unsupervised loss, to achieve state-of-the-art performance with large optimality-gap reductions and strong generalization to much larger graphs.

## Abstract
In recent years, improving combinatorial optimization with machine learning has become an active area of research and experimentation. The 2-Edge-Connectivity Augmentation problem, which asks for a minimum-cost subset of candidate edges to add to a graph so that it becomes 2-edge-connected, is a fundamental NP-hard problem with important applications in network reliability and infrastructure design. In this paper, we first improve upon an existing heuristic by integrating structural reductions directly into the solving process while also significantly reducing the time complexity of the reductions. We then introduce the first machine learning approach for this problem, training a lightweight Graph Neural Network (GNN) on 30-node graphs and using its outputs to guide this improved heuristic toward better edge selections. On the unweighted instances, our improved and GNN-guided heuristic reduces the average optimality gap by 68--100\% on out-of-distribution instances of varying sizes for which optima are known, and shows similarly strong empirical improvements over greedy baselines on graphs with millions of nodes. Tests on weighted instances using the reduction-based heuristic guided by the GNN have shown comparable qualitative improvements. We also derive an unsupervised loss function for use in both learning and per-instance optimization, further improving performance. This combination of learned guidance and an improved algorithm establishes a new state-of-the-art heuristic for the 2-Edge-Connectivity Augmentation problem. These results confirm the utility of machine learning in combinatorial optimization and motivate its continued application to classical algorithms.
