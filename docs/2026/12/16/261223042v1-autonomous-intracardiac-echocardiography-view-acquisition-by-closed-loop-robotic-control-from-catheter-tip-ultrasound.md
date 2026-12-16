# Autonomous Intracardiac Echocardiography View Acquisition by Closed-loop Robotic Control from Catheter-tip Ultrasound

- 区域：速读区
- 排名：11
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Jaeyoung Huh, Young-Ho Kim, Ankur Kapoor, Puneet Sharma, Dorin Comaniciu
- 机构：Siemens Healthineers
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23042v1) · [PDF](https://arxiv.org/pdf/2612.23042v1)

## TLDR
The paper presents a closed-loop image-to-action robotic system that autonomously acquires clinically defined intracardiac echocardiography views from catheter-tip ultrasound feedback using a modular perception-to-actuation architecture with reliability-guided replanning, validated across 858 clinical cases, phantom studies, and in vivo porcine experiments.

## Abstract
Intracardiac echocardiography (ICE) guides many cardiac interventions, yet acquiring and re-acquiring diagnostic views remains technically demanding and operator dependent because the imaging sensor is embedded in a flexible catheter moving within the beating heart. Here we present a closed-loop image-to-action robotic system for autonomous acquisition of clinically defined ICE views from catheter-tip ultrasound. Sequential ultrasound observations and a clinician-specified target view are used to estimate the current-to-target imaging relationship and generate catheter control updates. A modular perception-to-actuation architecture separates target-view inference from catheter actuation mapping, enabling operation across disposable catheter instances without external tracking during deployment, while a reliability estimate governs replanning and stopping. We evaluated the system using ICE images and reconstructed cardiac meshes from 858 clinical cases, benchtop catheter studies, a flow-driven cardiac phantom, and two in vivo porcine experiments. In retrospective clinical evaluation, predicted imaging fans localized target anatomies with mean center-to-fan distances of 6.5-11.3 mm across six target classes. In phantom experiments, the robot acquired target views within 1-3 closed-loop replanning iterations, and in vivo experiments reproduced target-view appearances under physiological imaging conditions. These results demonstrate the feasibility of closed-loop ultrasound-driven robotic control for automated ICE view acquisition and recovery.
