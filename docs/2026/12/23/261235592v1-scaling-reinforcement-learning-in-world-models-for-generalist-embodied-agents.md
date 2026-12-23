# Scaling Reinforcement Learning in World Models for Generalist Embodied Agents

- 区域：精读区
- 排名：2
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Zhilong Zhang, Yihao Sun, Longfei Li, Hao Luo, Da Peng, Yucheng Wang, Guanghao Li, Juncheng Mu, Heyuan Yao, Yang Yu, Ceyuan Yang, Qian Wang
- 机构：Nanjing University, ByteDance Seed
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35592v1) · [PDF](https://arxiv.org/pdf/2612.35592v1)

## TLDR
This paper shows that scaling model-based reinforcement learning in a learned world model across up to 1,024 automatically constructed tasks substantially improves a vision-language-action policy’s generalization to unseen real-robot tasks, raising success from 41.58% to 70.70%.

## Abstract
We investigate whether scaling reinforcement learning (RL) in a world model improves robot policy generalization to unseen real-world tasks. We begin by fine-tuning Omni, a pretrained unified multimodal model, on egocentric human video, UMI recordings, and real-robot trajectories to predict multi-view observations from visual histories and robot actions for closed-loop rollouts on novel tasks. To supply diverse training tasks at scale, we build an agent-driven task construction pipeline that grounds manipulation tasks in recorded robot videos, expands initial-scene diversity through image editing, and validates candidates via world-model rollouts. Across this task pool, our model-based RL system collects parallel rollouts in the world model and optimizes a vision-language-action (VLA) policy with PPO using feedback from a VLM reward model. Scaling from 16 to 64, 256, and 1,024 tasks with 16,384 initial scenes yields consistent gains on 228 unseen real-robot tasks, raising success from 41.58% before RL to 70.70%. Beyond higher success rates, RL improves instruction following and accelerates execution, making the VLA a more reliable low-level controller for long-horizon embodied agents.


## 精读解读（中文）
### 一、研究动机
在多样任务上训练强化学习有潜力得到泛化到训练条件之外的操作策略，但在真实机器人上采集大规模交互数据成本高、速度慢且存在安全风险，而物理仿真器又受制于视觉与动力学上的仿真-真实差距。世界模型可以在不逐步真机执行的情况下通过在预测视觉观测与动作之间交替实现闭环推演，但已有工作大多只覆盖少量训练任务，因此本文要回答的关键问题是：在世界模型中扩展基于模型的强化学习任务规模，能否提升策略在真实机器人未见任务上的泛化能力。

### 二、技术方案（Method）
作者把问题建模为目标条件强化学习，观测由头部相机与两只腕部相机的三视角图像组成，动作是双臂末端执行器位姿增量与夹爪指令的动作块；先用自视角人类视频、UMI 手持录制数据和真实机器人轨迹（含失败轨迹）继续训练预训练统一多模态模型 Omni，把三视角拼成合成画布并以标记化后的离散化动作嵌入预测下一观测，监督采用潜在流匹配目标，随后用分布匹配蒸馏把采样从 25 步降到 4 步，并把世界模型在整个强化学习过程中冻结。推理时以有界历史窗口重复执行“策略出动作—世界模型生成下一多视角观测”的顺序循环。为了提供大规模训练任务，作者构建了智能体驱动的任务构造流水线：由视觉语言模型智能体从录制机器人视频中选取初始帧，撰写包含对象、动作、约束与成功判定标准的结构化任务描述，规划场景变体并用图像编辑改写头部视角、再用头部到腕部模型合成匹配的两个腕部视角，并由独立评审智能体检查场景一致性与世界模型推演结果后入库。策略训练阶段，自回归视觉-语言-动作（VLA）策略在世界模型中并行采样闭环推演，由视觉语言模型奖励模型根据任务完成标准打分，并用 PPO 更新策略。

### 三、结果（Result）
在固定 16,384 个初始场景的条件下，把训练任务数从 16 扩展到 64、256 和 1,024 后，在覆盖不同物体、布局、背景以及“抓取后再操作”组合的 228 个真实机器人未见任务上性能持续提升，成功率从强化学习前的 41.58% 提高到 70.70%。除成功率外，强化学习还提升了指令遵循能力并加快执行速度，使 VLA 成为更长时域具身智能体更可靠的低层控制器。

### 四、结论（Conclusion）
在世界模型中进行基于模型的强化学习，并同步扩展任务与初始场景规模，能够系统性提升机器人策略在真实未见任务上的泛化能力，说明训练分布规模而非单一任务精度是泛化的关键驱动因素。结合自动化任务构造与多视角一致的世界模型，该方法提供了绕开真机大规模采样的可扩展训练路径，并使训练所得 VLA 可作为长时域具身系统的低层执行模块。

### 五、方法论与关键技术细节
关键实现上，动作被离散化为双臂末端位姿增量与夹爪状态的词元并复用模型原有词表，按左臂/右臂固定顺序分组为动作块，并在不同数据源上采用不同时间聚合跨度以覆盖多种预测间隔；三视角以“头部在上、双腕在下”的合成画布联合生成而非独立预测，文本前缀统一指定具身、相机布局、动作格式与量化约定。世界模型用流匹配损失训练，再经 DMD 蒸馏降低采样步数以支撑高吞吐并行推演，且上下文只保留固定长度的近期历史以控制延迟；同一初始帧可生成多个不同任务（包括仅区分执行手的成对任务）以促进语言指令而非纯视觉线索的遵循，场景编辑后任务描述会同步更新，失败轨迹被人为混入以学习失败模式。局限性包括世界模型冻结且存在预测误差与分布外风险、奖励来自 VLM 打分而非真实环境信号、场景与推演需经智能体评审筛选，且评测为 228 个未见真实任务上的成功率而非全时域自主性验证。
