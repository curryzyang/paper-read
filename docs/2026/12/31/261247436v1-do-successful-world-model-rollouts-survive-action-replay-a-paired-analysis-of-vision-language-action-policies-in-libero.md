# Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO

- 区域：速读区
- 排名：5
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Bojun Long, Zonghao Yan, Xuanlu Zhao, Zhonghao Sun, Hanbo Ma, Liuhaichen Yang, Ningwei Bai, Zezhi Tang
- 机构：National University of Singapore, The University of Manchester, University College London
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47436v1) · [PDF](https://arxiv.org/pdf/2612.47436v1)

## TLDR
A paired LIBERO evaluation shows that 27.0% of visually accepted world-model rollouts fail when their recorded actions are replayed—even though the same policy often succeeds with simulator feedback—demonstrating that visual success judgments do not guarantee reliably replayable actions.

## Abstract
When a world model depicts successful task completion, will the recorded actions succeed if replayed from the same initial state? We evaluate 4,500 action sequences selected by a vision-language-action policy under visual feedback from WoVR. We replay each sequence in LIBERO and independently evaluate the same policy with simulator feedback. Among sequences classified as successful by a visual reward model, 27.0% failed on replay (95% scene bootstrap CI, 25.2%-28.8%). From the starting states of these failed replays, the policy succeeded in 71.3% of trials when allowed to respond to simulator observations. We also observed replay failures among visually accepted OpenSora rollouts. Human observers often predicted success for sequences that failed, even when they could subsequently identify discrepancies in paired videos. We therefore tested whether prior executions of the same task provide additional evidence before replay. On LIBERO-Goal, task-specific logistic regression and nearest-neighbor voting with 60 historical trials per task detected more failures at held-out initial states, at the cost of rejecting some successful sequences. Evidence of improvement was weaker on LIBERO-Spatial. These findings distinguish the reliability of a recorded action sequence from the ability of a policy to complete a task under feedback.
