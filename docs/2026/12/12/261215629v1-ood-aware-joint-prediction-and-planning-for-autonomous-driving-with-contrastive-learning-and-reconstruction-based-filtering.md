# OOD-Aware Joint Prediction and Planning for Autonomous Driving with Contrastive Learning and Reconstruction-Based Filtering

- 区域：精读区
- 排名：1
- 匹配度：5.3/10
- 来源：arxiv
- 作者：Yiran Zhang, Hui Shi, Shanhe Lou, Chen Lv
- 机构：Nanyang Technological University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15629v1) · [PDF](https://arxiv.org/pdf/2612.15629v1)

## TLDR
The paper proposes an OOD-aware joint prediction-and-planning framework for autonomous driving that uses Stackelberg-inspired sequential optimization and diffusion models to generate counterfactual samples, applies contrastive learning and reconstruction-based filtering to candidate plan–prediction pairs with a contingency fallback, and achieves 85.3% overall success in cross-dataset closed-loop evaluations.

## Abstract
Data-driven approaches demonstrate significant potential in comprehending complex traffic scenarios and endowing driving with advanced intelligence. However, deploying agents trained exclusively on clean datasets, without sufficient exposure to critical or hazardous situations, poses significant safety risks. Collecting balanced, diverse, and safety-critical data remains prohibitively expensive in practice. Furthermore, learning-based models often struggle with out-of-distribution scenarios, leading to overconfident and unreliable predictions despite extensive training. To address these challenges, we propose a prediction and planning framework that uses Stackelberg-inspired sequential optimization and diffusion models to generate counterfactual samples. The encoder is trained on both positive and generated counterfactual samples, while the decoder is trained to reconstruct the anchors from the real dataset. During inference, joint prediction-and-planning candidates are filtered using their contrastive similarity scores and reconstruction errors, and a contingency plan is used when no candidate satisfies the filtering criteria. We trained our agent using the Argoverse 2 dataset and evaluated its performance across diverse datasets, including the Argoverse 2 test set, HighD, RounD, NGSIM, and NuScenes, under log replay, cooperative, hybrid cooperative, and adversarial environments in a closed-loop fashion. The best-performing variant achieves an overall successful-accomplishment rate of 85.3% in the aggregated evaluation results. A limitation of the current contingency mechanism is that it may respond conservatively to OOD cases and cause unnecessary stops.


## 精读解读（中文）
### 一、研究动机
现有数据驱动预测规划方法多在干净、正常驾驶数据集上训练，缺乏对危险与安全关键场景的充分暴露，导致模型在分布外场景中过于自信且预测不可靠。同时，自车规划会改变周围交通参与者行为，预测与规划高度耦合，而碰撞等失败样本稀缺，使候选规划-预测组合的安全性难以可靠评估。

### 二、技术方案（Method）
论文先构建多智能体交互模型，将交互冲突边界附近且可能碰撞的联合预测-规划组合定义为不良样本，并采用Stackelberg启发式序贯优化生成强交互冲突反事实样本，再引入扩散模型提升反事实样本的多样性与类人真实性。训练时编码器同时使用真实正样本和生成的反事实负样本进行对比学习，解码器仅以真实数据集锚点轨迹为重构目标。推理时从静态与动态字典生成联合预测-规划候选，利用对比相似度分数和重构误差联合过滤候选；若没有候选满足过滤条件，则触发应急规划作为回退。

### 三、结果（Result）
模型仅在Argoverse 2上训练，却在Argoverse 2测试集、HighD、RounD、NGSIM和NuScenes上，于日志回放、协作、混合协作与对抗性交通行为下进行闭环评测。聚合评测中最佳变体取得85.3%的总体成功完成率，说明对比学习与重构误差联合过滤能够提升跨数据集和不同交互条件下的联合预测规划可靠性。

### 四、结论（Conclusion）
该工作将分布外感知引入联合预测与规划，通过反事实对比表征和锚点重构误差使系统能够区分良好与不良的规划-预测候选，并在训练分布覆盖不足时显式暴露自身局限。主要局限是当前应急机制在分布外情形下可能过于保守，导致不必要的停车。

### 五、方法论与关键技术细节
数据方面仅用Argoverse 2训练，评估覆盖Argoverse 2测试集、HighD、RounD、NGSIM和NuScenes；反事实生成结合Stackelberg式序贯优化与扩散模型，分别强调交互冲突和样本多样性、真实性；损失方面编码器使用正负样本对比损失，解码器使用真实锚点重构损失，推理时联合使用对比相似度与重构误差过滤静态和动态字典产生的候选；关键约束是反事实样本用于表征学习而非直接监督规划，应急回退虽提升安全性但可能造成保守停车，论文未给出过滤阈值的详细超参数与复杂度分析。
