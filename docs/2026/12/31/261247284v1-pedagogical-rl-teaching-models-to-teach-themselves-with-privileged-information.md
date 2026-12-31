# Pedagogical RL: Teaching Models to Teach Themselves with Privileged Information

- 区域：精读区
- 排名：2
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Souradip Chakraborty, Noah Ziems, Furong Huang, Meng Jiang, Amrit Singh Bedi, Omar Khattab
- 机构：MIT, Laude Institute, University of Maryland, University of Central Florida, University of Notre Dame
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47284v1) · [PDF](https://arxiv.org/pdf/2612.47284v1)

## TLDR
Pedagogical RL trains an LLM’s privileged-information-aware self-teacher to produce rollouts that are both correct and stepwise reachable by the student, then supervises the student on these “pedagogical” rollouts, substantially outperforming on-policy RL and self-distillation on difficult reasoning and agentic tasks.

## Abstract
Typical LLM post-training algorithms operate $\textit{on-policy}$, and can therefore be notoriously sample-inefficient on tasks beyond the LLM's capabilities. They rely on $\textit{privileged information}$ (e.g., labeled final answer or execution feedback) to $\textit{evaluate}$ rollouts but not for $\textit{finding}$ rollouts worth learning from in the first place. Can we leverage privileged information to actively sample the rollouts that on-policy RL wants to stumble upon through sheer compute? We introduce Pedagogical RL, a simple recipe for training LLMs to convert access to privileged information into self-teachable rollouts, i.e. correct attempts whose every step is reachable by the model without privileged information. This outperforms on-policy RL and on-policy self-distillation on reasoning and agentic tasks that are difficult for the LLMs being trained, in most cases improving 3B--14B models by over $\textbf{10--40%}$ in regression, coding, and competition math and by over $\textbf{170--200%}$ in molecule generation and agentic search.


## 精读解读（中文）
### 一、研究动机
典型 LLM 后训练中的 on-policy RL 与 on-policy 自蒸馏在超出模型能力的困难任务上样本效率很低；它们虽然利用标注答案、执行反馈等特权信息评估 rollout，却没有用这些信息主动寻找值得学习的 rollout。作者因此提出：能否让模型利用特权信息主动采样既正确、又由模型自身在无特权信息时逐步可达的“可教学” rollout，从而把困难 RL 问题转化为训练自教师的问题。

### 二、技术方案（Method）
PRL 交替执行教师 RL 与学生同化：教师是同一基座模型的副本，可同时看到问题 x 和特权信息 c，并生成私有教学思考 h 与面向学生的示范 rollout τ；当前固定的学生策略 π_S 在仅给定 x 时估计 τ 的可达性 G(τ,x)。教师以“教学奖励” r_ped=R(x,c,τ)·G(τ,x) 做策略梯度更新，该奖励将正确性与逐步可达性联合相乘并要求二者落在同一 rollout 上，同时对学生会突兀的“尖峰”步骤施加不成比例惩罚；随后筛选满足 R≥δ 的成功示范，以 surprisal-gated 模仿方式训练学生仅凭 x 复现 τ，并可选择继续用任务奖励做 on-policy RL。训练按 P 个阶段迭代，每阶段进行 K 次教师更新、每提示采样 n 条 rollout，并由更新后的学生重新计算下一阶段的可达性。

### 三、结果（Result）
在 3B–14B 的指令微调与推理模型上，PRL 在竞赛数学、代码生成、推理密集型回归、分子生成和智能体搜索五类任务的留出测试集上均取得最佳表现，且在多数情况下超过 GRPO 与 OPSD 中较优者：回归、代码和竞赛数学提升超过 10–40%，分子生成与智能体搜索提升超过 170–200%。PRL 在验证集上超过所有基线的峰值分数且常需更少 rollout；在智能体搜索中，GRPO 用约 30K rollout 仅获少量 recall 提升，OPSD 甚至崩溃，而 PRL 明显更有效。

### 四、结论（Conclusion）
PRL 表明，特权信息不必只用于评估，还可以训练自教师把“知道答案”转化为学生可逐步复现的正确示范，从而缓解困难任务上的稀疏奖励与样本低效问题。其核心是将答案正确性与无特权信息条件下的逐步可达性联合优化，并通过教师私有教学思考与示范分离来避免直接泄漏答案。

### 五、方法论与关键技术细节
实验覆盖五类特权信息：竞赛数学最终答案、代码参考解、回归参考分数、分子生成参考产物、智能体搜索 gold documents；任务通常对模型很难，二值奖励稀疏。关键实现是可达性由当前学生策略估计，教师 RL 期间学生固定；奖励是乘积式联合约束而非可加目标，并显式惩罚单个不可达尖峰步骤；教师私有教学思考不计入奖励评估但教学奖励作用于整条教师 rollout；学生模仿使用 surprisal-gated 降权异常惊讶 token，成功筛选阈值 δ 与阶段数 P、每阶段教师更新数 K、每提示采样数 n 为关键超参。局限性在于依赖可验证奖励和训练期特权上下文、可达性估计质量会影响教师学习，且演示仍可能偶发跳步，需要门控模仿或可选后续 on-policy RL 修正。
