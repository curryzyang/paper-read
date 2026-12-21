# Action-coordinate world models for precise control from offline data

- 区域：速读区
- 排名：4
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Tobias Schmähling, Edgar Wolf, Tobias Windisch
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29612v1) · [PDF](https://arxiv.org/pdf/2612.29612v1)

## TLDR
The paper introduces action-coordinate world models—latent representations where actions act linearly and the target lies at the origin—to enable precise control from offline high-dimensional observations, with theory and experiments showing they outperform planner-based and gradient-based world models.

## Abstract
World models are trained to predict and then used to plan. Where the task demands precision, the two objectives come apart: a model that fits its observations can still leave the planner without a route to the target. We study tasks in which objects have to be placed precisely to maximize a signal, although their positions are never observed directly and a context both displaces them and distorts every movement. For them, we introduce action-coordinates, latent representations in which actions act linearly and the target sits at the origin, and build a world model architecture on top of them that moves structure from the planner into the representation. Our theory gives conditions under which action-coordinates exist, the structure they impose, and when they can be learned from high-dimensional observations, together with a closed-form policy and conditions under which it is optimal. On challenging benchmarks of high-fidelity, visually observed tasks, action-coordinate world models outperform planner-based and gradient-based world models and confirm the assumptions of our theory.
