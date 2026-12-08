# LAGEN: Are Vision-Language Agents Latency Aware?

- 区域：精读区
- 排名：7
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Talha Chafekar, Zihan Wang, Zeju Li, Xinyuan Li, Qineng Wang, Jiajun Wu, Yuke Zhu, Yi Dong, Zhiding Yu, Ruohan Zhang, Manling Li
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08038v1) · [PDF](https://arxiv.org/pdf/2612.08038v1)

## TLDR
The paper introduces LAGEN, a latency profiling and temporal replay framework that models deployment delay sequences to estimate and train vision-language-action policies for residual inference latency, showing that target-profile training improves real-time returns but that adaptation transfers asymmetrically across latency regimes and tasks.

## Abstract
Foundation-model agents, such as vision-language-action (VLA) policies, suffer from action latency: the environment keeps changing while the policy computes. Faster inference reduces this delay but does not eliminate it, and training with a delay chosen in advance may not match the target deployment. Current benchmarks hide the problem by pausing the environment during inference; evaluated in real time on an RTX 3090 GPU, VLA policies on 12 environments retain a median of only 6.6% of their zero-latency return. We study how to estimate the residual latency of a deployment, adapt a policy to it, and determine when the adaptation transfers. We introduce a latency profiling and replay framework that models which delays occur and whether large delays occur on consecutive requests, then replays new delay sequences in simulation. We find that (1) Across five GPU types, three tasks, and two models, Temporal replay best matches hardware-timed performance, reducing normalized mean absolute error (NMAE) from 8.93 to 3.81 percentage points compared with a fixed mean delay. (2) Training under the target profile improves hardware-timed return in all 36 task-architecture pairs, by 16% to 86% of zero-latency return, while transfer across delays is asymmetric and task-dependent. (3) An explicit latency value can be essential when training across delays, whereas the benefit of visual history depends on the task. Residual deployment latency can be modeled and incorporated into policy training, although adaptation does not generalize uniformly across latency regimes.


## 精读解读（中文）
### 一、研究动机
视觉-语言-动作等基础模型智能体在真实部署中存在动作时延：策略推理期间环境持续变化，而现有基准通常在推理时暂停环境，从而掩盖了实时控制中的性能退化。作者旨在研究如何估计部署残余时延、让策略适配目标时延，并判断这种适配何时可迁移。

### 二、技术方案（Method）
提出时延剖析与重放框架：在目标硬件上采集请求级推理时延，刻画时延分布以及大时延是否连续出现的时间相关性，再在仿真中重放新的时延序列用于训练和评估。策略训练时将目标部署的时延剖面纳入条件或训练过程，并可结合显式时延值与视觉历史，最后用硬件实时计时评估策略回报及跨时延迁移。

### 三、结果（Result）
在五种 GPU、三个任务和两个模型上，Temporal replay 最接近硬件实时计时性能，相比固定平均时延将 NMAE 从 8.93 降至 3.81 个百分点。按目标时延剖面训练在全部 36 个任务-架构组合上提升硬件实时回报，提升幅度为零时延回报的 16% 至 86%，但跨时延迁移呈不对称且依赖任务。

### 四、结论（Conclusion）
部署残余时延可以被建模并纳入策略训练，从而显著缓解实时动作延迟造成的性能损失；然而时延适配并不能在所有时延区间均匀泛化，实际部署需针对目标硬件时延剖面进行匹配训练与验证。

### 五、方法论与关键技术细节
实时评估显示在 RTX 3090 上 12 个环境中 VLA 策略仅保留零时延回报的中位数 6.6%，说明暂停环境的基准会高估性能。框架关键在先验上区分固定平均时延与具有连续大时延相关性的时延序列，并以 Temporal replay 作为更真实的训练/评估重放；显式时延值在跨时延训练中可能必不可少，而视觉历史收益依任务而定，主要局限是适配迁移的任务依赖性和时延区间非均匀性。
