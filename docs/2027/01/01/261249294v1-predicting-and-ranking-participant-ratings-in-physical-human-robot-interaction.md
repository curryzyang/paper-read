# Predicting and Ranking Participant Ratings in Physical Human-Robot Interaction

- 区域：速读区
- 排名：14
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Jaeseok Kim, Seif Farag, Anand Kumar Mishra, Filippo Cavallo, Jee-Hwan Ryu
- 机构：West Virginia University, KAIST, University of Florence
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49294v1) · [PDF](https://arxiv.org/pdf/2612.49294v1)

## TLDR
In a retrospective analysis of 800 teleoperated physical human–robot interaction trials, a simple baseline using task identity, trial identifier, and recorded length helped rank interactions that participants rated less favorably, while nine robot motion and wrist force/torque summaries provided no clear additional benefit and generated text showed limited agreement with participant ratings.

## Abstract
Can robot logs help identify interactions that participants rated less favorably? We retrospectively analyzed 800 trials from 20 participants, each of whom completed ten repetitions of four teleoperated physical human-robot interaction tasks. We ranked trials within each participant and task, defining the target as ratings outside the two most favorable archived categories. An exploratory leave-one-participant-out analysis compared a logistic baseline using task identity, trial identifier and recorded length with a model that also used nine summaries of robot motion and wrist force and torque. Adding these summaries changed within-group AUROC by +0.002 (95% participant-bootstrap interval -0.037 to +0.039). In a simulated selection of three of ten trials, the expected number of less favorably rated trials was 1.38 for random selection, 1.81 for the baseline and 1.78 for the augmented model. The baseline improved on random selection by 0.43 trials per group (95% interval +0.29 to +0.58). In a separate exploratory analysis, sensor-conditioned text agreed with binary rating labels in 55.75% of trials, compared with 58.38% for a fixed verbalization of classifier predictions. In this dataset, trial identifiers and recorded length provided a useful benchmark for ranking repeated interactions. The nine robot summaries showed no clear additional benefit over that benchmark.
