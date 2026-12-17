# Bias-Aware Joint Optimization of Task Processing and Synchronization in Task-Driven Cognitive Digital Twins

- 区域：速读区
- 排名：6
- 匹配度：3.9/10
- 来源：arxiv
- 作者：An Li, Zhen Li, Haoran Gao, Jun Cai
- 机构：Concordia University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25250v1) · [PDF](https://arxiv.org/pdf/2612.25250v1)

## TLDR
This paper proposes a bias-aware joint optimization framework for task processing and physical–digital twin synchronization in task-driven cognitive digital twins, modeling reliability-driven bias evolution and solving a long-term utility maximization problem via Lyapunov-guided factorized policy learning, with simulations showing an improved quality–delay tradeoff over DT and exhaustive-retrieval HDT baselines.

## Abstract
Cognitive digital twins (CDTs) support complex task execution by integrating semantic communication, digital twin (DT) state representation, knowledge retrieval, and contextual reasoning. In this paper, we study the joint optimization of task processing and synchronization between a physical twin (PT) and its DT in a task-driven CDT over an end-edge-cloud system. Each task is processed through semantic extraction and reconstruction, knowledge retrieval, and DT-aware candidate re-ranking, where the semantic extraction coefficient, retrieval intensity, and candidate-set size determine the quality-delay-energy tradeoff. Meanwhile, the inferred instruction is reused for DT state updating, so that task-processing reliability affects PT-DT bias evolution, while the accumulated bias and synchronization decisions influence subsequent task-processing quality. To characterize this coupling, we establish a reliability-driven PT-DT bias evolution model and derive a conservative lower bound on the conditional expected bias-aware inference-quality surrogate. We then formulate a long-term utility maximization problem that jointly optimizes task-processing and synchronization decisions under delay, quality, and long-term average energy constraints. To address the resulting mixed-integer, non-convex, and temporally coupled problem, we develop a Lyapunov-guided factorized policy-learning framework based on a queue-aware Markov decision process (QA-MDP), avoiding explicit enumeration of the complete joint action space. Simulations show that the proposed mechanism achieves a better quality-delay tradeoff than DT and exhaustive-retrieval human digital twin (HDT) baselines while approaching their quality under relaxed resource configurations.
