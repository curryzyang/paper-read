# Grid Optimization Foundational Models with Multi-Task Pre-Training

- 区域：精读区
- 排名：5
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Michael Klamkin, Eric Perim, Christoffel Doorman, Kyri Baker, Miha Zgubič, Steven Bohez, Azzeddine Chenine, Yuan Chen, Sofia Liguori, Çağlar Ünlü, Sophie Elster, Sims Witherspoon, Andreas Fidjeland, Anna Koivuniemi, Peter Battaglia, Marc Peter Deisenroth, Luis Piloto
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39979v1) · [PDF](https://arxiv.org/pdf/2612.39979v1)

## TLDR
This paper proposes training a foundational neural grid optimization model via multi-task pre-training specialized to a single transmission system operator, showing that jointly learning three distinct grid optimization tasks yields positive transfer and outperforms equivalent single-task models.

## Abstract
Recent research on neural grid optimization has received considerable attention due to the promise of producing solutions of reasonable accuracy at orders-of-magnitude speedup compared to classical methods. The vast majority of prior work in this field considers the classical Optimal Power Flow formulation, though Transmission System Operators (TSOs) have to solve many other optimization problems when planning and operating the grid. This paper explores using multi-task learning techniques to train a foundational grid optimization model. Unlike prior work that attempts to achieve topology generalization, we instead focus on solving multiple different problems while specializing to the topology, operational capabilities, and responsibilities of a particular TSO. We argue that this multi-task-single-operator setting is both more aligned with real-world deployment constraints and results in better performance: results on small and large test cases show that models simultaneously pre-trained on three distinct optimization tasks achieve positive transfer, outperforming equivalent single-task models.


## 精读解读（中文）
### 一、研究动机
现有神经电网优化研究多聚焦单一最优潮流（OPF）任务，且常追求跨拓扑泛化，但实际输电系统运营商（TSO）需在特定拓扑、运行能力与监管责任下求解多种优化问题，并受数据主权限制难以共享真实数据。因此，本文提出更贴近实际部署的多任务-单运营商设定，为每个运营商训练一个可同时服务多类优化任务的基础模型，并验证多任务预训练能否带来正向迁移。

### 二、技术方案（Method）
提出Multi-Task Neural Grid Optimization（MT-NGO）框架，将不同优化问题视为任务，在交流潮流物理模型下同时训练三个任务：有界潮流（BPF）、移相变压器优化（PST）和最优潮流（OPF）。模型采用图神经网络：任务特定的外层编码器与解码器、带AdaLN-LoRA适配的共享编码器与解码器、带AdaLN的共享处理器及任务特定处理器，并为OPF和PST配置AC Power Flow层以保证功率平衡约束满足；训练时按运营商分别训练一个模型，通过任务条件化共享物理基础潜在空间，使模型同时从多任务数据中学习。

### 三、结果（Result）
在小型和大型测试案例及三个不同电网上，使用相同数据集、基础架构和总训练步数预算时，同时在三个不同优化任务上预训练的模型均实现正向迁移，性能优于等效的单任务模型；这表明多任务共享参数能够提升单一运营商场景下的求解表现。

### 四、结论（Conclusion）
多任务-单运营商的基础电网优化模型比跨拓扑泛化或单一任务训练更符合真实TSO的部署约束，并能在不增加总训练预算的情况下通过任务间共享获得正向迁移，为面向特定运营商的多任务基础模型提供了可行路径。

### 五、方法论与关键技术细节
每个任务是不同的交流潮流优化公式：OPF以最大化负荷服务价值减去发电成本和约束违反惩罚为目标，约束包括基尔霍夫电流定律、欧姆定律、监测支路热限、参考相角及发电/电压/松弛变量边界；PST将移相角作为离散决策变量、固定负荷调度并收紧电压边界；BPF省略热限并固定非平衡机有功和PV/平衡节点电压，仅最小化不平衡。实现关键点包括任务特定编码器/解码器与处理器、共享编码器/解码器及AdaLN-LoRA适配、ACPF层嵌入，以及按运营商训练而非跨运营商共享数据；该设定避免数据主权问题，但模型专门化于单一运营商拓扑，框架可扩展至机组组合或最优线路切换等任务。
