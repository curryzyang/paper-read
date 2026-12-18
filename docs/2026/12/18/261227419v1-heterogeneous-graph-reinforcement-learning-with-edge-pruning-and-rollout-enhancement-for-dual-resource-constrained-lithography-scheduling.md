# Heterogeneous Graph Reinforcement Learning with Edge Pruning and Rollout Enhancement for Dual-Resource Constrained Lithography Scheduling

- 区域：速读区
- 排名：9
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Jaejin Lee, Woosang Cho, Kabsoo Jang, George Runger
- 机构：Intel Corporation, Arizona State University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27419v1) · [PDF](https://arxiv.org/pdf/2612.27419v1)

## TLDR
This paper proposes a heterogeneous graph reinforcement learning framework with reticle-edge pruning and heuristic-anchored rollout training to solve dual-resource constrained lithography scheduling, achieving high-quality makespan solutions and scalable inference on industrial-size instances.

## Abstract
Lithography scheduling in semiconductor manufacturing requires efficiently pairing machines and reticles to minimize makespan under dual-resource constraints (DRC), where sequence-dependent transfer and setup penalties further complicate the problem. Exact methods such as mixed integer programming and constraint programming perform well on small and medium instances but fail to scale within realistic time spans for industrial-size problems. We propose a graph reinforcement learning framework that learns a dispatching policy delivering high-quality makespan solutions within a realistic time frame. A heterogeneous Graph Attention Network over job, machine, and reticle nodes is trained via Heuristic-Anchored parallel episodic rollout, which generates diverse trajectories by anchoring each episode's initial dispatch to different heuristic rules. A reticle-edge pruning strategy restricts reticle-reticle edges to only those relevant to pending decisions, enabling scalability to hundreds of reticles. Experiments show competitive solution quality on small and medium instances with significantly faster inference, and superior quality and efficiency on industrial-size instances. Rollout with beam search under the same time budget widens the performance gap further.
