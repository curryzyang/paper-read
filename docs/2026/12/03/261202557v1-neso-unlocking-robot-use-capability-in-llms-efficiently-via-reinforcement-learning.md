# Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning

- 区域：精读区
- 排名：5
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Kehan Li, Kun Xiang, Zesen Cheng, Pengchong Qiao, Minghao Zhu, Bohan Hou, Xin Li, Minghua Zeng, Siteng Huang, Yaxi Zhao, Xu Wang, Siheng Li, Chengju Liu, Jianfei Yang, Deli Zhao, Mingxiu Chen
- 机构：MolinX
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02557v1) · [PDF](https://arxiv.org/pdf/2612.02557v1)

## TLDR
Neso introduces open-weight 4B/27B LLM-based robot-use agents trained efficiently via a reinforcement-learning pipeline—tree-structured curriculum, verifiable progress rewards, and staged context annealing—that enables direct closed-loop manipulation from instructions and vision without expert demonstrations and generalizes to unseen simulated and real robots.

## Abstract
We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. Both models issue end-effector commands directly from task instructions, visual observa- tions, and robot state. We train Neso-27B through simulated interaction on LIBERO-Spatial tasks, without expert demonstrations or external action policies. To facilitate efficient reinforcement learning (RL) for Neso-27B, we devise Neso-RL that uses a tree-structured curriculum to accelerate exploration on full tasks, verifiable task progress to address sparse rewards, and staged context annealing to reduce the cost of long rollouts. We further distill the successful RL rollouts of Neso-27B into Neso-4B and refine it with RL to enable local deployment of RUA. On LIBERO-Spatial, post-training raises the success rate of Neso-27B from 0.2% to 70.6%, and the 4B model even reaches 71.6%. In addition, Neso-27B shows strong robustness to various task perturbations, obtaining 67.8% and 68.2% success rates on the Spatial subsets of LIBERO-Plus and LIBERO-PRO, respectively. More surprisingly, although trained only on a single-arm Franka in simulation, it achieves 60.0% zero-shot success rate on the general-pickup task of RoboDojo (dual-arm ARX-X5 in simulation) and succeeds in 12 of 40 trials on four unseen real-robot tasks (OpenARM). This study provides an efficient approach for robot-use agent training, showing promising potential for scaling and generalizing to demanding real-world tasks


## 精读解读（中文）
### 一、研究动机
现有视觉-语言-动作模型依赖昂贵的专家演示，且在分布偏移下泛化受限；闭源大模型虽展示直接机器人控制潜力，但权重不可得，难以进行机器人特定后训练和自托管部署。将通用开源 LLM 高效训练为机器人使用智能体（RUA）仍面临奖励稀疏和长时程 rollout 成本高两大挑战。

### 二、技术方案（Method）
Neso 将机器人操作建模为多轮决策过程：策略输入任务指令、视觉观测、机器人状态和交互历史，经观察—推理—行动循环直接输出末端执行器命令或工具调用，并用执行反馈更新下一轮决策。Neso-RL 在 LIBERO-Spatial 仿真中做在线强化学习，不使用专家演示或外部动作策略：Progress-Guided Policy Optimization 用可验证物理进度构造轨迹级与轮级稠密奖励，并结合 GRPO 组内归一化和 DAPO Clip-Higher 目标；Tree-Structured Curriculum Learning 将任务递归分解为前置技能树，子任务达标后解锁父任务；Staged Annealing Strategy 分阶段收紧上下文预算并用早停终止停滞轨迹。随后将 Neso-27B 成功 RL rollout 蒸馏到 Neso-4B，并继续用 RL 精调以支持本地部署。

### 三、结果（Result）
在 LIBERO-Spatial 上，后训练将 Neso-27B 成功率从 0.2% 提升到 70.6%，蒸馏加 RL 的 Neso-4B 达到 71.6%。Neso-27B 在 LIBERO-Plus 和 LIBERO-PRO 的 Spatial 子集上分别达到 67.8% 和 68.2%，并在仅用仿真单臂 Franka 训练的情况下，于 RoboDojo 双臂 ARX-X5 的 general-pickup 任务零样本达到 60.0%，在四类未见真实机器人 OpenARM 任务 40 次试验中成功 12 次。Neso-RL 约用 1000 H100 等效 GPU 小时达到与标准 GRPO 和 DAPO 相当的成功率与进度奖励水平。

### 四、结论（Conclusion）
Neso 证明了开源权重 LLM 可通过高效仿真 RL 获得直接闭环机器人操作能力，并在较小算力和无专家演示条件下实现较强扰动鲁棒性与跨环境、跨任务乃至跨具身零样本迁移。4B 变体从 27B 成功轨迹中蒸馏并 RL 精调，使 RUA 本地部署成为可能；该方法为机器人使用智能体的高效训练、扩展和真实场景泛化提供了可行路径。

### 五、方法论与关键技术细节
任务进度将抓放操作拆为接近、抓取、抬升、放置四阶段，用仿真器可验证物理条件计算节点信用并按权重求和，成功时进度置 1；轨迹奖励由终端成功、最终进度和成功门控的效率项组成，轮级奖励为进度增量加终端成功奖励，最终优势为轨迹级优势加 λ 倍轮级蒙特卡洛回报归一化优势。训练采用 PPO 式裁剪代理目标，上裁剪阈值 ε_high=0.28，并对每条轨迹内可训练 token 先平均、再在采样轨迹间平均。4B 模型仅使用 18K 条来自 Neso-27B 的 RL rollout 蒸馏再加 RL，整体训练约 1000 H100 等效 GPU 小时。局限包括主要训练与评测集中在 LIBERO-Spatial 仿真抓放任务，进度函数依赖可验证仿真状态，真实 OpenARM 成功率为 12/40，跨具身真实部署仍有明显差距。
