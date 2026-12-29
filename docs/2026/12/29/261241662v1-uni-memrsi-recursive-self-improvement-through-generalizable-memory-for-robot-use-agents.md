# Uni-MemRSI: Recursive Self-Improvement through Generalizable Memory for Robot-Use Agents

- 区域：速读区
- 排名：4
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Zefan Feng, Yaoyu Yang, Tianqi Ni, Zhi Tao, Sifan Zhou, Fengyu Yang
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41662v1) · [PDF](https://arxiv.org/pdf/2612.41662v1)

## TLDR
Uni-MemRSI enables robot-use agents to recursively self-improve without parameter updates by retaining reusable manipulation tools and successful workflows in memory while rebinding scene-dependent parameters to new observations, improving repeated-task performance across changing layouts.

## Abstract
Robot-use agents can generate manipulation programs from visual observations, but repeated execution across changing layouts requires recovering useful procedures without replaying stale scene coordinates. Control logic and execution checks can remain applicable even when target poses and gripper orientations change. We introduce Uni-MemRSI, a framework for non-parametric recursive self-improvement that separates reusable manipulation tools from scene-dependent parameter binding. Within an episode, an Astra planner composes and revises parameterized tools in a persistent Python session, while multiview geometry grounds their arguments in current observations. Across episodes of the same task, MemRSI retains the latest successful workflow and its tools alongside a separate failure diagnosis. The planner rebinds execution parameters to each new scene and incorporates feedback-driven corrections into the tools, preserving successful procedures when later attempts fail. An optional active stereo interface reconstructs local geometry from wrist-camera RGB views to support grasp selection and clearance checks under occlusion. On RoboDojo, Uni-MemRSI-Base achieves a mean score of 94.35 and a success rate of 93.15\%, averaged equally across four capabilities. Matched evaluations further show that task-level memory reduces runtime on repeated tasks while keeping the planner weights fixed.
