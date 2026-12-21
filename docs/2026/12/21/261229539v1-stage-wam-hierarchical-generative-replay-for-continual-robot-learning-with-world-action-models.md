# STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models

- 区域：速读区
- 排名：1
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Youssef Ghallab, Asif Hanif, Shreya Shukla, Liang Ma, Xiaodan Liang, Fakhri Karray, Ivan Laptev
- 机构：Mohamed bin Zayed University of Artificial Intelligence
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29539v1) · [PDF](https://arxiv.org/pdf/2612.29539v1)

## TLDR
STAGE-WAM is a hierarchical generative replay method for continual robot learning that generates text-conditioned stage anchors and short world-action-model rollouts—prioritizing stages with the largest teacher–student disagreement—to reduce catastrophic forgetting without storing previous demonstrations, outperforming full-episode replay on LIBERO benchmarks and a real Franka robot.

## Abstract
Vision-language-action models can perform diverse manipulation tasks but tend to forget previously learned skills when learning new behaviors. World-action models can rehearse these skills by generating observations and actions, but prediction errors accumulate over full-episode rollouts, degrading replay and introducing errors in task learning. We introduce STAGE-WAM, a hierarchical generative replay method that exploits the local structure of policy and world-model training. Given a task instruction and a stage description, the model synthesizes an anchor comprising multi-view images and the robot's proprioceptive state. A frozen copy of the model generates short rollouts from these anchors, allowing replay to start at any task stage without first generating the preceding trajectory. Only task instructions and stage descriptions are retained from earlier tasks. The updated model trains on these rollouts alongside new demonstrations, prioritizing stages where its action predictions diverge most from those of the frozen model. Across all four LIBERO suites, STAGE-WAM reduces forgetting relative to full-episode replay under the same training budget while achieving comparable success on new tasks. Our experiments demonstrate a significant increase in success rates for previously learned tasks, from 8.9% to 70.4% on LIBERO-Long and from 71.8% to 93.6% on LIBERO-Object. Experiments with a Franka robot arm confirm the transfer of these results to real-world tasks. Code and models are available at https://youssef-ghallab.github.io/STAGE-WAM.
