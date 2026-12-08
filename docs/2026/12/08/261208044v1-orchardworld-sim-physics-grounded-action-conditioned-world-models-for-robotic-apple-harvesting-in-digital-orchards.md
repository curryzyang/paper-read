# OrchardWorld-Sim: Physics-Grounded Action-Conditioned World Models for Robotic Apple Harvesting in Digital Orchards

- 区域：速读区
- 排名：6
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Ranjan Sapkota, Konstantinos I. Roumeliotis
- 机构：Oregon State University, Cornell University, University of the Peloponnese
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08044v1) · [PDF](https://arxiv.org/pdf/2612.08044v1)

## TLDR
OrchardWorld-Sim is a physics-grounded digital-orchard framework that trains an action-conditioned latent-dynamics world model on simulated randomized harvesting trajectories to predict detachment, contact, damage, visibility, and execution outcomes, enabling calibrated action ranking and abstention that improve simulated apple-harvest success and reduce branch contact versus detect-and-pick.

## Abstract
Robotic apple harvesting is constrained not only by fruit detection but also by uncertain detachment, compliant branch motion, foliage occlusion, and potentially harmful robot--canopy interaction. Collecting sufficient physical interaction data in commercial orchards is costly, seasonal, and difficult to reproduce safely. We present \textbf{OrchardWorld-Sim}, a physics-grounded digital-orchard workflow that uses randomized-action and checkpoint-restored trajectories to learn action-conditioned predictive models for apple-harvesting robots. Built on OrchardBench, the workflow generates synchronized RGB-D observations, robot state, executed actions, contact events, fruit-detachment outcomes, and post-action observations across domain-randomized canopies. A 15.4\,M-parameter latent-dynamics model predicts harvest success, fruit detachment, branch contact, damage, target visibility, and execution time to rank candidate actions and abstain when expected utility is low. From 20,394 valid decisions collected on 4,880 randomized trees, the model improved detachment prediction over detector-only features (AUROC 0.778 versus 0.664) and harvest-success prediction (AP 0.469 versus 0.245). An action-aware gradient-boosted baseline without images came close on success and contact ranking, whereas the world model was clearly better at predicting detachment. On 16 unseen procedural tree-generation seeds, calibrated action selection achieved 56.4% harvest success per attempt and 37.4% branch contact, versus 33.1% and 61.6% for detect-and-pick. A checkpoint-restored analysis further showed that lateral corridors are optimal for a minority of individual fruit states despite their poorer average performance. We provide a simulation foundation for physics-aware target selection for future apple harvesting robots; code and data: https://github.com/SustainableFieldRoboticsLab/OrchardWorld
