# Quantum-Inspired Contrastive Mixture-of-Experts for Continuous Control

- 区域：精读区
- 排名：6
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Xinghao Niu
- 机构：Lomonosov Moscow State University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29460v1) · [PDF](https://arxiv.org/pdf/2612.29460v1)

## TLDR
This paper proposes a quantum-inspired Contrastive Mixture-of-Experts (CMoE) whose spectral routing is driven by eigenvalues of a learnable gating density matrix, partitions experts into positive and negative components, and trains them with a three-part objective including expert orthogonality and a contrastive spectral entropy derived from von Neumann and quantum relative entropy, yielding stable parameter scaling and improved robustness for Soft Actor-Critic continuous control under non-stationary environments.

## Abstract
Mixture-of-Experts (MoE) architectures have been empirically demonstrated to be an effective paradigm for scaling up deep neural network parameters in LLMs. But these gating mechanisms frequently suffer from expert collapse, redundant representations for continuous control tasks under non-stationary environments. Drawing inspiration from quantum mechanics, this work proposes the quantum-inspired Contrastive Mixture-of-Experts (CMoE) with a novel spectral routing mechanism driven by the eigenvalues of a learnable gating density matrix. Experts of CMoE are partitioned into positive and negative functional components. To regulate expert training and guarantee computation stability, a three-component learning objective is further proposed: (i) a common task-specific prediction loss, (ii) constraint enforcing orthogonality between positive and negative experts, and (iii) a novel contrastive spectral entropy derived from von Neumann entropy and quantum relative entropy. CMoE is further empirically evaluated by integrating it into the Soft Actor-Critic (SAC) algorithm to replace policy and value networks on challenging continuous control benchmarks of Gymnasium MuJoCo. Extensive experimental evaluations demonstrate that CMoE achieves stable parameter scaling and significantly enhance performance robustness in the presence of environment non-stationarity.


## 精读解读（中文）
### 一、研究动机
混合专家（MoE）在LLM中已被证明能有效扩展参数，但其门控机制在连续控制和非平稳环境下常出现专家崩溃与表示冗余，现有MoE变体尚未将LLM的缩放收益带到复杂连续控制任务。因此需要一种能稳定扩展参数并提升非平稳鲁棒性的新架构。

### 二、技术方案（Method）
提出量子启发对比混合专家（CMoE），将专家分为M个正FNN和N个负FNN，用可学习门控基矩阵A构造密度矩阵ρ_gate=AA^T/Tr(AA^T)，取其特征值排序后分别作为正负专家的谱路由权重，最终输出为正专家加权和减负专家加权和。训练损失包含三部分：任务预测损失L_basic、正负专家密度矩阵正交约束L_ortho=Tr(ρ^+ρ^-)以及对比谱熵L_ent=Σλ_i^- log(λ_i^-·sg(λ_i^+))，其中λ^+和λ^-来自投影后密度矩阵的特征分解。将CMoE集成到SAC中替换策略网络和价值网络，在Gymnasium MuJoCo连续控制基准上进行训练与评估。

### 三、结果（Result）
实验表明CMoE在Gymnasium MuJoCo连续控制基准上实现了稳定的参数缩放，并显著增强了智能体在环境非平稳条件下的性能鲁棒性。与常规MoE门控相比，其谱路由和对比谱熵损失有效缓解了专家崩溃与冗余表示问题，使参数增加不导致性能退化。

### 四、结论（Conclusion）
该工作建立了量子力学谱分解与MoE门控之间的新联系，通过正负专家划分、正交约束和对比谱熵构成的三组件目标，为连续控制提供了一种可稳定扩展参数且抗非平稳干扰的通用网络模块。将CMoE嵌入SAC后验证了其有效性和鲁棒性，表明谱路由机制是提升深度强化学习连续控制性能的有前景方向。

### 五、方法论与关键技术细节
关键实现包括：门控基矩阵A为(M+N)×(M+N)可学习方阵，需对ρ_gate做特征分解并按特征值升序前M给正专家、后N给负专家；正负专家输出经W_pos/W_neg投影为方阵后计算密度矩阵ρ^+/ρ^-，再特征分解得到λ^+/λ^-，其中λ^+降序、λ^-升序；L_ent使用停止梯度(sg)作用于λ^+以保证数值稳定，理论部分证明该熵项迫使负专家填补正专家留下的表示空隙；实验在Gymnasium MuJoCo连续控制任务上进行，将CMoE替换SAC的策略和价值网络；局限包括特征分解带来随专家数平方增长的门控矩阵开销，且实验验证目前限于MuJoCo基准，尚未覆盖更广泛DRL域。
