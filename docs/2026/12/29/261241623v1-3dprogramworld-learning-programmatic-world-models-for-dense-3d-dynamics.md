# 3DProgramWorld: Learning Programmatic World Models for Dense 3D Dynamics

- 区域：速读区
- 排名：3
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Ali Bahri, Hongliang Li, Mehrdad Noori, Mahdi Beitollahi, Sobhan Hemati, Mehdi Setayesh, Jie Chuai, Zhitang Chen
- 机构：Huawei Noah’s Ark Lab, Queen’s University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41623v1) · [PDF](https://arxiv.org/pdf/2612.41623v1)

## TLDR
3DProgramWorld is an LLM-designed, executable programmatic world model for dense, action-conditioned 3D point dynamics that learns its own parameters from recorded data and targeted physical interventions, achieving lower prediction error than large neural world models while using substantially less data and running on CPU without the LLM or simulator.

## Abstract
Predicting 3D point motion under robot actions is essential for anticipating and planning physical interactions. Neural world models learn these dynamics implicitly from large-scale interaction data, including physical and geometric relationships that are already known. We instead study programmatic world models: executable programs that map 3D observations and robot actions to future point positions. We propose 3DProgramWorld, to our knowledge, the first such framework for dense, action-conditioned 3D dynamics. A large language model (LLM) leverages its physical knowledge to write the program, including its own learning algorithm, which fits the program to thousands of recorded clips beyond the LLM's context. The program encodes physical and geometric rules and learns from data which objects move and how they move. The LLM refines the program by analyzing its errors and designing targeted physical experiments. On BEHAVIOR-1K, the program achieves a lower mean error than PointWorld, a neural world model trained on approximately two million trajectories, while learning from substantially less data and running on a CPU without an LLM or simulator. On RoboTwin, it achieves a lower moving-point error than UNITAS, a 3D world-action model trained on about 27,000 episodes, while learning from about 1,900 episodes. These results demonstrate that the physical knowledge of LLMs can be leveraged to construct 3D world models with substantially less interaction data.
