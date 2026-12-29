# Tarot: Optimizing RL Post-Training with Predictive Filter and Group-Utility-Aware Scheduler

- 区域：速读区
- 排名：9
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Gangmuk Lim, Aneesh Durg, Brighten Godfrey, Christopher J. Rossbach, Aashaka Shah, Roshan Dathathri
- 机构：University of Illinois Urbana-Champaign, University of Texas at Austin, Microsoft, Microsoft Research
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41639v1) · [PDF](https://arxiv.org/pdf/2612.41639v1)

## TLDR
Tarot is a rollout-plugin system for group-based RL post-training that uses learned predictive filtering to discard unlikely-useful groups early and a group-utility-aware scheduler to prioritize useful trajectories, improving end-to-end post-training throughput by 1.21× on average and reaching target accuracy 1.52× faster while preserving accuracy.

## Abstract
Large Language Models (LLMs) are post-trained with Reinforcement Learning (RL) to improve their performance on specific tasks. In group-based RL methods, rollout generates multiple trajectories per prompt, forming a group; during training, the model learns from differences in the rewards among trajectories in the same group. Prior systems reduce the time to complete a trajectory or a group, but groups where all trajectories succeed or all fail teach the model nothing. Post-training systems discard such groups after rollout, yet generating them costs as much as generating any other group.
  We present Tarot, a set of plugins to the rollout system that reduce wasted rollout work and improve post-training goodput. Tarot uses the initial trajectories of a group to predict whether the group is useful to the trainer and discards groups that are unlikely to be useful. The predictor is based on simple decision trees that are learned during rollout, so it adapts to both the current model and the dataset. Furthermore, Tarot prioritizes groups based on their arrival order and predicted usefulness, and schedules each trajectory with its group's priority. On up to 16 NVIDIA H100 GPUs, Tarot improves the end-to-end post-training time for the same training steps by 1.21x on average across four workloads compared to the state-of-the-art, while preserving accuracy. For Qwen3-8B on 8 H100 GPUs with the Terminal-Bench dataset, Tarot reaches the same accuracy level 1.52x faster, reducing the time to reach it from 29.6 hours to 19.5 hours.
