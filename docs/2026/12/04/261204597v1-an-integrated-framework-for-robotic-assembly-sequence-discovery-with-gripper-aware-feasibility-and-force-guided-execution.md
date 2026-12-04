# An Integrated Framework for Robotic Assembly Sequence Discovery with Gripper-Aware Feasibility and Force-Guided Execution

- 区域：速读区
- 排名：6
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Anton Kim, Chang Shu, Aigerim Nurbayeva, Shinkyu Park
- 机构：KAUST
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04597v1) · [PDF](https://arxiv.org/pdf/2612.04597v1)

## TLDR
The paper presents an integrated framework for robotic multi-part assembly that combines graph-based sequence planning, gripper-aware feasibility recovery through pushing, GNN-based search acceleration trained on cheaper gripper-unaware labels, and force-guided execution validated on a physical UR10e.

## Abstract
We present an integrated framework for automated robotic assembly sequence planning of multi-part structures, combining graph-based planning, gripper-aware feasibility recovery, learned computational acceleration, and force-guided execution on a physical robot. The assembly problem is formulated as a search over a graph in which each node represents a structurally stable subassembly and each edge corresponds to a feasible assembly action, evaluated through a multi-level hierarchy that applies inexpensive stability and dislocation checks before high-fidelity physics simulation. When gripper geometry disconnects the assembly graph, we restore connectivity with a non-prehensile pushing skill and a sampling-based method for identifying grasp-to-push transitions. Since edges verified as feasible without considering gripper geometry typically remain feasible once it is included, we train a Graph Neural Network (GNN) on less expensive gripper-unaware labels to prioritize candidate assembly sequences, relying on downstream verification and grasp-to-push recovery for the exceptions. Within the full framework, this prioritization reduces pre-feasibility checking time by 89% across 24 assembly sets. The complete framework is validated on a physical UR10e platform, completing multi-part assemblies of up to 12 parts with force servoing for contact-force regulation.
