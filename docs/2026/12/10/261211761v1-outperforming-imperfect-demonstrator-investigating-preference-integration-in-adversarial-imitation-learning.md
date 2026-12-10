# Outperforming Imperfect Demonstrator: Investigating Preference Integration in Adversarial Imitation Learning

- 区域：精读区
- 排名：5
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Soham Saha, Srijita Das
- 机构：University of Michigan-Dearborn
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11761v1) · [PDF](https://arxiv.org/pdf/2612.11761v1)

## TLDR
The paper systematically integrates sub-optimal preference signals from online or offline reward models into adversarial imitation learning at the data, discriminator, and policy levels, finding that discriminator-level preference regularization—especially combined with data-level reweighting—most effectively improves policy learning from highly sub-optimal demonstrations.

## Abstract
Demonstrations and preferences offer complementary forms of supervision in settings where environmental rewards are sparse or unavailable. Demonstrations provide explicit behavioral guid- ance, while preferences offer comparative feedback over pairs of trajectories. Most prior work assumes access to optimal teachers for single or both modalities, an assumption that is unrealistic in practice. We study the joint integration of sub-optimal demonstra- tions and preferences within an Adversarial Imitation Learning (AIL) framework, investigating how and at which stages preference signals derived from a sub-optimal reward model trained online or offline can most effectively complement sub-optimal behavioral demonstrations. To this end, we propose a principled multi-level integration operating at three levels: (i) data level, where demon- stration trajectories are reweighted via a preference-derived dis- tribution; (ii) discriminator level, where discriminator updates are softly regularized toward preference model scores to reduce the in- fluence of sub-optimal demonstrations; and (iii) policy level, where the value estimator is regularized to align with preference model signals, steering policy optimization toward preferred behavior. Ex- periments across five challenging continuous-control benchmarks from MuJoCo and Meta-World demonstrate that integration across discriminator and data significantly improves policy learning over prior non-preference and partial-preference baselines, under highly sub-optimal dual supervision.


## 精读解读（中文）
### 一、研究动机
现有示范学习与偏好学习多假设可获得最优教师，但真实场景中示范与偏好往往同时次优，直接模仿会放大示范者偏差。本文研究在对抗模仿学习框架中联合利用次优示范和次优偏好信号，并系统分析偏好信号应在数据、判别器还是策略阶段注入才能最有效缓解模仿偏差。

### 二、技术方案（Method）
在DAC式离策略AIL/SAIL骨架上，用TD3 actor-critic学习策略，判别器匹配示范与学习者占用分布并产生模仿奖励；偏好奖励模型按Bradley-Terry模型用成对轨迹偏好训练，可离线预训练或与AIL在线联合训练，并以轨迹折扣回报Gφ作为偏好分数。数据层用softmax权重w(τ)=exp(Gφ(τ)/β)/Σexp(Gφ(τ′)/β)对示范轨迹重加权，并代入加权判别器损失以降低低质量示范影响；判别器层将判别器更新朝偏好模型分数软正则，并引入软轨迹对齐系数损失；策略层则正则化价值估计/策略优化使其与偏好信号对齐。训练时循环执行策略采样、判别器更新、TD3 critic/actor更新，在线变体同时更新偏好奖励模型，推理时仅用学习到的策略。

### 三、结果（Result）
在MuJoCo四个连续控制任务和Meta-World一个任务上，当示范与偏好模型均高度次优时，数据层与判别器层的偏好集成显著优于非偏好和部分偏好基线；判别器级偏好对齐在多数评测领域优于其他单点集成方式，策略级单独集成收益相对有限。理论上还给出偏好分数误差导致的判别器损失偏差上界，即不超过Lℓ(ψ)ΔG/(4β)，说明温度β可调节对偏好分数噪声的鲁棒性。

### 四、结论（Conclusion）
偏好信号更适合作为AIL中的正则项而非替代判别器奖励：判别器层集成是多数任务中最有效的注入点，数据层重加权也能有效抑制次优示范的负面影响，而策略层对齐需谨慎使用。该结果表明，在示范与偏好双 supervision 均不完美时，多级偏好集成可让策略学习超越次优示范者及次优偏好模型诱导的行为。

### 五、方法论与关键技术细节
输入包括仅在训练开始时可用的一组次优示范轨迹、成对轨迹偏好标签以及贯穿训练可访问的次优偏好奖励模型；训练中不使用真实每步奖励或轨迹回报，仅用于评估。关键实现包括Bradley-Terry交叉熵偏好损失、按轨迹偏好回报的softmax重加权、加权判别器BCE损失、TD3 critic的MSE贝尔曼损失，以及判别器和策略/价值端的偏好对齐正则；温度β控制权重集中度与噪声敏感性。软max重加权不会硬性丢弃任何示范，但性能依赖偏好分数与真实回报的相关性；偏好模型噪声、尺度不匹配及在线/离线训练差异是主要约束。局限性在于实验仅覆盖五个连续控制基准，且策略级正则并非稳定最优，偏好模型质量和任务相关性会影响集成收益。
