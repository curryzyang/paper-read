# InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning

- 区域：精读区
- 排名：7
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Junwei Yu, Tsung-Han Wu, Zirui Wang, Fangzhou Zhao, Guanyou Li, Joseph E. Gonzalez, Adam Yala, David M. Chan, XuDong Wang, Trevor Darrell
- 机构：Duke University, UC Berkeley, UCSF
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04415v1) · [PDF](https://arxiv.org/pdf/2612.04415v1)

## TLDR
**TLDR:** InSync is an RL framework that aligns System 2 VLM planners with System 1 robotic execution by using a training-time world-state verifier to provide turn-level rewards for plans before and after execution, improving planning consistency, task success, training efficiency, and generalization across policies and environments.

## Abstract
Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of System 1 action execution, leading to commands that conflict with the current world state. To address this issue, we introduce InSync, the first reinforcement learning (RL) framework for agentic robotics to explicitly align System 2 planning with System 1 execution through turn-level feedback. InSync extends GRPO with a world-state verifier that provides rewards at two stages. Before execution, the verifier checks whether proposed commands account for expected state changes; after execution, it checks whether subsequent plans adapt to actual execution outcomes. The verifier is used only during training, so the planner requires no privileged world-state information at inference. Our framework supports a wide range of low-level policies, including symbolic skill executors, VLAs, and WAMs. Across EB-ALFRED and RoboLab-120, InSync consistently outperforms existing RL baselines with up to 4.5x better training efficiency than GRPO. Furthermore, InSync generalizes to unseen environments and tasks, achieving at least 1.3x higher task success and 3x fewer planning inconsistencies than prior agentic RL methods on EB-Habitat. It also transfers across low-level policies from $π_{0.5}$ to Cosmos3-Nano-Policy without further training.


## 精读解读（中文）
### 一、研究动机
双系统机器人把 System 2 的 VLM 规划器与 System 1 的低层策略组合起来，但现有 VLM 规划器往往不跟踪低层动作执行后的世界状态变化，导致命令与当前状态冲突，例如手里已有物体却继续抓取，或抓取失败后仍按已抓住物体来规划。现有 RL 后训练主要依赖 episode 级成功奖励，无法判断哪一轮决策出了问题：成功轨迹中的规划错误不会被惩罚，失败轨迹也难以定位错误来源。

### 二、技术方案（Method）
InSync 冻结 System 1 低层策略，只用 GRPO 类算法训练 System 2 VLM 规划器。每个 turn 中，规划器以任务指令、交互历史和当前观测为输入，输出一段按顺序执行的命令序列，由低层策略执行并返回新观测。关键模块是仅在训练期使用的规则化 world-state verifier：执行前检查每条命令是否考虑同一计划中先前命令的预期状态变化，执行后检查后续计划是否适应实际执行结果，并统计第 t 轮新增的不一致数 v_t。轨迹奖励定义为 R = S - λV（S 为成功指示，V 为不一致总数），任务成功时用下限 φ 保证成功仍是首要目标；再按各轮不一致占比把惩罚权重 w 分配到各 turn，构造 turn 级优势，其中同时包含组内相对的成功信号、对被标记轮次的惩罚以及组均值惩罚的回收。训练采用裁剪策略梯度、相对参考策略的 KL 惩罚和熵奖励，并用动态采样丢弃组内奖励完全相同的样本组。推理时不使用验证器，也不需要特权世界状态。

### 三、结果（Result）
在 EB-ALFRED 上，InSync 对 Qwen3.5-4B 和 Gemma-4-E4B-it 两个 System 2 规划器均提升任务成功率，超过 GRPO 最多 11.0 个百分点、超过此前最强的 agentic RL 基线 GiGPO 4.0 个百分点；在 RoboLab-120 的模糊指令集上，对冻结的 VLA（π0.5）和 WAM（Cosmos3）低层策略同样带来提升。训练效率上最高达到 GRPO 的 4.5 倍。泛化方面，在未见过的 EB-Habitat 环境中取得至少 1.3 倍的任务成功率和约 3 倍更少的规划不一致，并可从 π0.5 直接迁移到 Cosmos3-Nano-Policy 而无需额外训练。

### 四、结论（Conclusion）
把 System 1 执行结果的可验证一致性转化为 turn 级 RL 监督，是显式对齐 System 2 规划与 System 1 执行的有效途径。该方法在多种低层执行器（符号技能、VLA、WAM）和多个基准上稳定优于 GRPO 及先前 agentic RL 方法，并且学到的是可迁移的规划能力而非对某一执行接口的过拟合，可跨环境、跨任务、跨低层策略泛化。

### 五、方法论与关键技术细节
验证器为规则实现而非学习模型或 LLM 评判，对有预定义技能的情形跟踪物体状态（如冰箱是否打开、手是否被占用），对 VLA/WAM 情形跟踪物体位姿与夹爪状态并推断每条命令所需的前置条件；在 152 条人工检查的被标记命令中有 144 条为真实不一致，精度约 95%。超参上 λ 控制每条不一致的惩罚强度、φ 为成功奖励下限，turn 级优势会施加到该轮响应的所有 token 上，并配合 KL 惩罚与熵奖励稳定训练。局限在于验证器依赖训练期可获取的特权世界状态且需针对不同低层策略手工设计规则，推理阶段没有验证器因此无法在线检测和纠正不一致。
