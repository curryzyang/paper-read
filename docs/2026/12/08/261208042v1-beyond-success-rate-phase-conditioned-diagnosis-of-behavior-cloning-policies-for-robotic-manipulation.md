# Beyond Success Rate: Phase-Conditioned Diagnosis of Behavior Cloning Policies for Robotic Manipulation

- 区域：速读区
- 排名：3
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Maria Saibaa, Claudio Zito
- 机构：Albukhary International University, Heriot-Watt University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08042v1) · [PDF](https://arxiv.org/pdf/2612.08042v1)

## TLDR
The paper introduces **PhaseDiag**, a phase-conditioned diagnostic framework that complements aggregate success rates by evaluating behavior-cloning robotic manipulation policies from expert states at distinct task stages, revealing stage-specific capabilities and failure patterns that a single success rate obscures.

## Abstract
When a robot trained by behavior cloning fails to complete a task, its overall success rate does not explain where or how it fails. A low score may reflect difficulty at a particular task stage, or different failure patterns across trials. We introduce PhaseDiag, a diagnostic framework that complements overall performance measures with stage-by-stage evaluation. By assessing policy behavior at meaningful points in a task, PhaseDiag provides a more detailed picture of a policy's strengths and limitations than a single success rate can. We apply PhaseDiag to behavior-cloning policies trained for 50 (BC-50) and 500 (BC-500) epochs in the robosuite simulation tasks Lift and Stack. The results reveal differences across task stages, training durations, and evaluation conditions that overall success rates alone would not show. They also indicate that longer training does not consistently improve all measures. These findings demonstrate the value of describing policy performance as a profile of capabilities and limitations, rather than reducing it to a single number. PhaseDiag is intended to complement standard evaluation metrics and support more informative analysis of policy failures.
