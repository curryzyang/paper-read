# SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation

- 区域：速读区
- 排名：3
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Yangkun Zhu, Yifan Zhu, Chengyu Lin, Jiaqi Quan, Zilong Xie, Wensi Huang, Yang Li, Minghao Liu, Jinda Du, Xingyu Ji, Yao Mu, Tutian Tang, Haoxiang Ma, Junhao Cai, Dong Wei, Jianwei Niu, Xiaoxu Xu, Yuan Xie, Fengming Shi, Wenqiang Xu, Xueyue Zhu, Yifu Yuan, Ce Hao, Jinhui Ye, Shiquan Wang, Cewu Lu, Qiaojun Yu, Weinan Zhang
- 机构：Shanghai AI Laboratory
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02556v1) · [PDF](https://arxiv.org/pdf/2612.02556v1)

## TLDR
SageVLA-D0 is an asynchronous dual-system VLA framework that couples a 10 Hz task-level arm–hand planner with a 40 Hz pose–wrench-pretrained interaction expert to refine arm motion using fresh physical feedback, achieving strong contact-rich dexterous manipulation performance in simulation and real-world tasks.

## Abstract
Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent. We present SageVLA-D0, an asynchronous dual-system framework that, to our knowledge, is the first VLA framework to couple a generalist task-level planner with a dedicated high-frequency interaction expert pretrained on paired end-effector pose-wrench data. We adopt a two-stage pretraining paradigm: System 1 learns coordinated arm-hand planning from human and robot trajectories with vision-language data, followed by pose-wrench pretraining of System 0 with System 1 frozen. System 0 learns to predict future end-effector poses from pose-wrench histories, with future wrench prediction as auxiliary supervision. Hybrid guidance, combining cached vision-language context and System 1's predicted arm trajectory, is shared across pretraining and deployment. At deployment, System 1 plans at 10Hz, while System 0 refines arm motion at 40Hz using fresh physical feedback without repeated VLM inference. We further develop a reusable agentic skill that enables GPT to profile VLA inference, optimize code, and validate numerical equivalence and GPU latency. On an NVIDIA RTX 5090, it achieves 4.29x and 5.6x single-module inference speedups for System 1 and System 0. In simulation, standalone System 1 achieves 66.18% on DexJoCo, leading evaluated policies without tactile input, 53.79% on the 19-task DexVerse benchmark, leading compared methods, and 33.6% stable success on Bench2Dex. Across 6 real-world contact-rich dexterous manipulation tasks, the complete SageVLA-D0 system achieves 85.7% mean success, exceeding System 1 alone by 40.0%, $π_{0.5}$ by 32.38%, and ForceVLA by 52.38%.
