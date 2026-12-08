# Few-shot Task Learning via Compositional Concept Inference

- 区域：精读区
- 排名：5
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Hanming Ye, Yiding Song, Yilun Du
- 机构：Harvard University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06459v1) · [PDF](https://arxiv.org/pdf/2612.06459v1)

## TLDR
COIN enables few-shot task learning by inferring reusable concepts from a few contextual demonstrations and composing them with a diffusion policy to solve novel tasks, achieving strong results on object rearrangement, goal-oriented navigation, and LIBERO robotics benchmarks.

## Abstract
Humans can learn new tasks from just a few demonstrations. Prior methods like behavior cloning struggle to replicate this ability because they imitate demonstrations without learning the underlying concepts, such as goals, positional relations, and constraints. To address this challenge, we propose COIN, an approach that solves novel tasks by inferring familiar concepts from contextual demonstrations then composing them. We implement this approach with a diffusion model, and show that it is effective at few-shot learning across diverse domains. On tasks including object rearrangement and goal-oriented navigation, COIN recombines previously seen concepts to solve novel tasks at inference time. On the LIBERO robotics benchmark, COIN achieves a 96.6% average success rate on LIBERO-90, matching pretrained policies such as $π_0$ with roughly $7\times$ fewer parameters. When fine-tuning on unseen tasks with limited demonstrations, COIN outperforms baselines by an increased margin, highlighting the advantage of concept inference over end-to-end policy adaptation in the few-shot regime. The website and code for this paper can be found at https://compositional-concepts.github.io/.


## 精读解读（中文）
### 一、研究动机
人类能从少量示范中学习新任务，关键在于推断目标、空间关系、约束等可复用概念并在新情境中重组，而行为克隆往往只模仿动作、不学习底层概念。语言条件虽能指定任务，但同一指令在不同场景可能需要不同行为，且常缺失程序性细节，因此需要从示范中直接推断并组合概念来实现少样本任务学习。

### 二、技术方案（Method）
COIN将任务行为分解为可组合概念：编码器E_phi把上下文示范映射为K个潜在概念z_1...z_K，扩散去噪器epsilon_theta在给定当前观测o、噪声动作x_t和时间t时分别以每个概念为条件预测噪声，并将K个噪声预测相加得到组合去噪方向。训练时采样任务m，再从同一任务独立采样上下文示范tau_c和目标轨迹tau，用目标轨迹的动作与观测计算单一组合去噪损失，联合训练编码器与策略，从而迫使编码器从一次执行中提取有助于另一执行动作生成的任务概念；测试时对新任务少量示范做一次前向编码得到概念并组合生成动作，也可在少样本上微调。

### 三、结果（Result）
在LIBERO机器人基准上，COIN在LIBERO-90达到96.6%平均成功率，以约7倍更少参数匹配pi0等预训练策略；在少样本微调未见任务时，COIN相对基线优势进一步扩大。在物体重排和目标导航等任务中，COIN能重组训练中分别见过的概念来解决未见概念组合，较非组合式模仿基线更可靠。

### 四、结论（Conclusion）
论文表明，从示范中推断可复用概念并在扩散策略的去噪预测中相加组合，是一种有效的少样本模仿学习框架。其优势来自概念组合推理和示范条件带来的行为模式选择，而不仅是端到端策略适配；在数据充足时也能以更小模型取得强性能，说明概念式任务表示对机器人策略学习具有实际价值。

### 五、方法论与关键技术细节
关键实现包括：概念无标签、无语言监督，仅通过策略去噪损失端到端学习；训练时上下文示范与目标轨迹独立同任务采样，避免编码器直接描述待去噪轨迹的捷径；低维域用池化轨迹特征加MLP编码器，图像操作先用策略的观测编码器嵌入示范帧；多个示范可独立编码后拼接概念潜变量，并共享同一加法组合规则。需注意该加法组合受得分组合启发但并非乘积专家模型的精确采样器，方法依赖同任务上下文示范，且未使用语言条件。
