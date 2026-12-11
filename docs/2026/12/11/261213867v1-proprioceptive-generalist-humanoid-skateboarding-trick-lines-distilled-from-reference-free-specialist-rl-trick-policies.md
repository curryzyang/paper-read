# Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies

- 区域：精读区
- 排名：8
- 匹配度：4.5/10
- 来源：arxiv
- 作者：William Thibault, William Melek, Katja Mombaur
- 机构：Karlsruhe Institute of Technology, University of Waterloo
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13867v1) · [PDF](https://arxiv.org/pdf/2612.13867v1)

## TLDR
This paper presents a reference-free specialist reinforcement learning pipeline for humanoid skateboard tricks that is distilled via teacher-student behavior cloning and DAgger into a proprioceptive causal-transformer generalist policy capable of riding continuous skateboard trick lines in MuJoCo on the Unitree G1.

## Abstract
Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance. However, complex trick like those performed by human skateboarders on humanoid robots remains an active area of study, particularly for continuous, chained trick sequences. This work develops a pipeline for performing airborne and ground-based skateboard trick sequences, otherwise known as trick lines. The pipeline consists of a reference-free approach to teaching specialist reinforcement learning (RL) policies for ollies, kickflips, pop shove-its and manuals using a state machine and contact stage rewards approach, followed by a Teacher-Student distillation stage with behaviour cloning and DAgger to distill the tricks into a proprioceptive generalist policy that facilitates riding the trick lines. The proposed causal transformer generalist is compared with a history-multilayer perceptron (history-MLP) for a variety of history windows as well as a sequenced specialist reference. Using detailed modelling and high-fidelity MuJoCo simulations, both the tricks and trick lines are demonstrated on the Unitree G1 robot.


## 精读解读（中文）
### 一、研究动机
人形机器人滑板技巧需要在无驱动、带铰接的滑板上通过一系列单侧间歇接触完成腾空与平衡控制，比常规全身 loco-manipulation 更复杂；现有工作多停留在简单滑行、上下板或单一技巧，机器人尺度参考动作和精确板态数据难以获得，连续技巧线路（trick lines）仍未被解决。

### 二、技术方案（Method）
提出五阶段流水线：先在MuJoCo Warp高保真仿真中用PPO为ollie、kickflip、pop shove-it和manual分别训练无参考的专家策略，奖励由状态机与接触阶段奖励构成；再将专家策略在各技巧落点数据集上微调以实现技巧间直接状态交接；随后用含板位姿、接触和阶段等特权信息的教师策略采集约7.4M样本，通过行为克隆和DAgger将349/356维教师输入蒸馏为147维机器人可测本体感知学生策略；学生采用32步历史的因果Transformer，输出29个关节目标并以50Hz PD控制执行，最终在完整trick line上迭代聚合数据训练。

### 三、结果（Result）
该流水线在Unitree G1仿真中成功产生ollie、kickflip、pop shove-it、manual及连续技巧线路，且学生策略不依赖板或仿真特权观测；在2至64步历史窗口对比中，因果Transformer优于history-MLP且参数量更少（约0.62M），说明序列建模更适合从本体感知历史中推断接触与板态并完成技巧衔接。

### 四、结论（Conclusion）
研究表明，无参考专家RL、落点微调、教师-学生蒸馏与DAgger相结合，可把人形机器人滑板技巧整合为单一本体感知通用策略并骑完整技巧线路；因果Transformer在该任务中是比history-MLP更有效的历史编码器，为复杂接触型loco-manipulation提供了一条可扩展管线。

### 五、方法论与关键技术细节
仿真物理步长0.625ms（1600Hz）、控制50Hz，G1为6自由度浮动基座加29个PD位置控制关节，滑板重2.08kg、6自由度浮动基座、转向架为带刚度的单自由度铰链、轮子自由转动；关键先验是手工设计的状态机/接触阶段奖励和落点微调数据，损失为关节目标的MSE行为克隆，DAgger的β按0.5→0.25→0退火；主要局限是仅在MuJoCo仿真验证，依赖高保真板模型与奖励设计，尚未展示真实机器人部署和对外部扰动的鲁棒性。
