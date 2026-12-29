# Should SFT Prefer the Familiar? Diversity Collapse and Recovery via Model Merging

- 区域：精读区
- 排名：10
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Nuoya Xiong, Aarti Singh
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41608v1) · [PDF](https://arxiv.org/pdf/2612.41608v1)

## TLDR
Preferring familiar tokens during SFT improves post-SFT performance but causes diversity collapse and hurts subsequent RL, and merging the fine-tuned model with its pretrained base before RL restores diversity while preserving SFT gains and outperforming existing SFT variants and KL regularization.

## Abstract
Supervised fine-tuning (SFT) is widely used for downstream adaptation and often serves as initialization for further reinforcement learning (RL). Recently, several methods have improved SFT by upweighting tokens that are already familiar to the current policy. Some approaches such as DFT prioritize high-probability tokens within external data, while some approaches train on self-generated trajectories, which naturally contain tokens that are familiar to the current model. Although these methods have good post-SFT performance, we empirically find that preferring familiar tokens in SFT can substantially reduce policy diversity and lead to worse subsequent RL performance. We further show theoretically that such methods create a self-reinforcing dynamic that progressively contracts the model's effective support, causing the model to become overly concentrated and reduce diversity. To mitigate this effect, we propose a simple recovery approach: merging the fine-tuned model with its pretrained base model before RL. This approach can restore diversity lost during fine-tuning while preserving the gains in post-SFT performance. Across multiple mathematical reasoning and code generation benchmarks, base-model merging consistently outperforms recent SFT variants and standard regularization approaches such as KL-divergence regularization, yielding improvements in both post-SFT accuracy and subsequent RL performance.


## 精读解读（中文）
### 一、研究动机
监督微调（SFT）广泛用于下游适配，并常作为后续强化学习（RL）的初始化；近期方法通过提高当前策略已熟悉token的权重来改进SFT，但其对策略多样性和后续RL的影响尚不明确。论文实证发现，偏好熟悉token的SFT会显著降低策略多样性，并导致更差的后续RL表现。

### 二、技术方案（Method）
论文先在数学推理和代码生成任务上比较标准SFT与偏好熟悉token的SFT变体，包括对外部数据中高概率token加权的DFT以及基于自生成轨迹的训练，并评估后SFT准确率、策略多样性和后续RL性能；随后从理论上刻画熟悉token偏好引发的有效支持集收缩与自强化动态；最后提出在RL前将SFT模型与其预训练基座模型进行参数合并的恢复方案，并与KL散度正则化等标准正则化方法对比。

### 三、结果（Result）
偏好熟悉token的SFT方法虽然能获得较好的后SFT表现，但会显著压缩策略多样性并损害后续RL性能；将微调模型与预训练基座模型合并后，在多个数学推理和代码生成基准上一致优于近期SFT变体及KL散度正则化，同时保持或提升后SFT准确率并改善后续RL表现。

### 四、结论（Conclusion）
SFT不应单纯偏好熟悉token，因为该偏好会形成有效支持集逐步收缩的自强化过程并导致多样性塌缩；在RL前与预训练基座模型合并是一种简单有效的恢复方案，可恢复微调中损失的多样性，同时保留SFT阶段的性能收益。

### 五、方法论与关键技术细节
关键机制包括对熟悉token加权（外部数据高概率token或自生成轨迹中的熟悉token）、理论上的有效支持集收缩与自强化动态，以及在RL前合并微调模型和预训练基座模型；对照方法包括近期SFT变体和KL散度正则化。摘要未给出合并系数、数据规模、训练超参数、统计显著性和具体基准数值，相关实现细节需正文核验。
