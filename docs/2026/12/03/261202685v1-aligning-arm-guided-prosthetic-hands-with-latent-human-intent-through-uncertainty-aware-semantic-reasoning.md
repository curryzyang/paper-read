# Aligning Arm-Guided Prosthetic Hands with Latent Human Intent through Uncertainty-Aware Semantic Reasoning

- 区域：速读区
- 排名：4
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Zhaoda Du, Michael Bowman, Xiaoli Zhang
- 机构：Colorado School of Mines, University of Pennsylvania
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02685v1) · [PDF](https://arxiv.org/pdf/2612.02685v1)

## TLDR
The paper introduces an uncertainty-aware vision-language framework for arm-guided prosthetic hands that infers latent grasp/release intent from egocentric visual history, stabilizes predictions with temporal regularization, and applies a context-aware release safety filter under high uncertainty, achieving 91.4% and 84.6% first-attempt success on seen and unseen manipulation tasks, respectively.

## Abstract
Vision-based semi-autonomous prosthetic hands aim to reduce the user's control burden by managing grasp and release while the user guides the arm. However, existing controllers rely on proximity cues or learned motion patterns that may not capture the semantic context of the interaction, leading to wrong decisions misaligned with the user's intent in various tasks of real world. Precise manipulation alignment requires the prosthetic hand to make decisions using both task semantics and the user's arm motion. Vision-language models (VLMs) offer semantic understanding of human-object interactions, but translating this understanding into reliable hand-state transitions remains underexplored. We propose a semantic- and uncertainty-aware framework for arm-guided prosthetic control that infers the user's intent from egocentric visual history. The framework stabilizes VLM predictions through Uncertainty-aware Temporal Regularization. A separate VLM serves as an external uncertainty estimator: it assesses whether the learned temporal prior applies to the ongoing human-object interaction, and its output determines the strength of regularization. Under high uncertainty, the framework also triggers a Context-Aware Release Safety Filter to assess whether the hand can open without causing an unintended drop. We compared five control methods in 900 trials across six manipulation tasks. On seen tasks, task-averaged first-attempt success was 91.4% for our framework, 56.1% for the imitation learning baseline, and 74.2% for Pure VLM. On unseen tasks, the corresponding rates were 84.6%, 2.6%, and 50.0%.
