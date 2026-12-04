# LOCAL: Local-Curvature Advantage Logit Regression for Scalable Policy Optimization

- 区域：精读区
- 排名：5
- 匹配度：4.9/10
- 来源：arxiv
- 作者：Yingxiao Huo, Yihe Zhou, Adrian Mircea Nenu, Wendelin Böhmer, Mingfei Sun
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04462v1) · [PDF](https://arxiv.org/pdf/2612.04462v1)

## TLDR
LOCAL is a scalable policy-optimization method that analytically removes the redundant state-dependent logit offset in target fitting and regresses only policy-relevant relative logit changes, preserving local Fisher curvature and improving performance across Atari, Procgen, and LLM RL post-training.

## Abstract
Policy optimization should account for how parameter updates change the policy distribution rather than their magnitude in parameter space. Natural policy gradient (NPG) and policy mirror descent (PMD) achieve this through parameter-space and state-wise curvature, respectively, and yield the same Boltzmann policy update for tabular softmax policies. This update determines the target logits only up to a state-dependent offset (SDO), since adding a common constant to all logits leaves the policy unchanged. While therefore negligible in the tabular setting, we show that the SDO becomes consequential under function approximation: fixing it during target fitting alters the curvature beyond the local Fisher geometry. We introduce LOCAL (Local-Curvature Advantage Logit Regression), which analytically profiles out the SDO and regresses only the policy-relevant relative logit changes. We show that the resulting objective preserves the local Fisher curvature in logit space and that its local linearization recovers NPG. We further derive a first-order implementation and a Top-$K$ approximation that makes the method practical for very large action spaces. LOCAL outperforms strong baselines on Atari and Procgen and performs comparably to PPO and GRPO in LLM post-training with RLHF and RLVR, showing that properly handling this seemingly redundant degree of freedom is important for policy learning with function approximation.


## 精读解读（中文）
### 一、研究动机
策略优化应关注参数更新如何改变策略分布，而不是参数空间中的更新幅度；自然策略梯度与策略镜像下降在表格 softmax 策略下给出同一 Boltzmann 更新，但该更新只确定到状态相关偏移（SDO），因为给所有 logit 加同一常数不改变策略。本文指出该偏移在函数逼近下并非可忽略：目标拟合时固定 SDO 会改变局部 Fisher 几何之外的曲率，因此需要显式处理这一看似冗余的自由度。

### 二、技术方案（Method）
LOCAL 从 Boltzmann 策略更新得到目标 logit，并解析地把状态相关偏移（SDO）profile 掉，只回归与策略相关的相对 logit 变化，而不是拟合含任意偏移的绝对目标 logit。作者证明该目标在 logit 空间保持局部 Fisher 曲率，且其局部线性化可恢复 NPG；进一步给出基于一阶信息的实现，并用 Top-K 近似使方法适用于超大动作空间，训练时以状态、动作、优势等为输入回归相对 logit 更新。

### 三、结果（Result）
在 Atari 与 Procgen 上，LOCAL 优于强基线；在 LLM 后训练中，无论 RLHF 还是 RLVR，LOCAL 与 PPO 和 GRPO 表现相当。结果说明，正确处理 SDO 这一在表格设置下看似冗余的自由度，对函数逼近下的策略学习具有实际影响。

### 四、结论（Conclusion）
LOCAL 通过解析消除 SDO 并仅回归策略相关的相对 logit 变化，保留了局部 Fisher 曲率并恢复 NPG 的局部行为，同时借助一阶实现和 Top-K 近似保持可扩展性。实验表明该方法在离散控制任务上超过强基线，并在 LLM 后训练中与主流 PPO/GRPO 可比，强调了函数逼近下正确处理状态相关偏移的重要性。

### 五、方法论与关键技术细节
关键实现包括：以 Boltzmann 策略更新确定目标 logit 至状态相关偏移，解析 profile 掉 SDO 后只拟合相对 logit 变化；目标函数在 logit 空间保持局部 Fisher 曲率，局部线性化对应 NPG；采用一阶实现降低计算需求，并用 Top-K 近似处理超大动作空间。方法依赖策略更新目标与局部曲率先验，主要约束是 Top-K 近似在大动作空间中的取舍，以及实验覆盖 Atari、Procgen 和 LLM 的 RLHF/RLVR 后训练场景。
