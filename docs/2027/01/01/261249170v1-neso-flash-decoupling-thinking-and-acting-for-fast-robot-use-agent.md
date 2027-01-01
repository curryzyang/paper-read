# Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent

- 区域：速读区
- 排名：2
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Pengchong Qiao, Kehan Li, Zesen Cheng, Minghao Zhu, Kun Xiang, Bohan Hou, Xin Li, Siteng Huang, Minghua Zeng, Min Fu, Yaxi Zhao, Siheng Li, Chengju Liu, Jianfei Yang, Deli Zhao, Mingxiu Chen
- 机构：MolinX
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49170v1) · [PDF](https://arxiv.org/pdf/2612.49170v1)

## TLDR
Neso-Flash is a unified multimodal robot-use agent that decouples deliberate Thinker planning from fast, non-thinking Actor execution within a single policy, achieving much higher action throughput and lower token usage while preserving or improving manipulation success.

## Abstract
Robot-Use Agents (RUAs) extend the agentic capabilities of large language models (LLMs) to robot manipulation, demonstrating promising generalization across objects, scenes, and robot embodiments. Existing RUAs generally follow an observe--think--act loop in which they perform detailed reasoning about visual feedback at the cost of substantial inference latency. To achieve fast action execution while preserving deliberate planning, we introduce Neso-Flash, a unified robot-use agent that integrates a Thinker-Actor paradigm into a single multimodal policy. Neso-Flash plans the task as a main Thinker agent that spawns an Actor subagent for one subtask at a time. Inheriting the Thinker's multimodal context and reasoning trace, the Actor executes closed-loop actions in non-thinking mode using fresh visual feedback and reports back with the latest observation for further planning. We train Neso-Flash from Neso-27B via end-to-end hierarchical reinforcement learning, which combines hierarchical progress-based credit assignment with shared-prefix tree training across forked trajectories. On LIBERO, Neso-Flash achieves $4.17\times$ higher action throughput than Neso-27B while generating $79.1\%$ fewer tokens per action, yielding a $2.18\times$ wall-clock speedup on successful episodes (excluding simulation overhead). Besides, Neso-Flash improves success rates across LIBERO-Goal and Levels 2 and 3 of LIBERO-Enhance while matching Neso-27B overall in zero-shot transfer to dual-arm tasks on RoboDojo.
