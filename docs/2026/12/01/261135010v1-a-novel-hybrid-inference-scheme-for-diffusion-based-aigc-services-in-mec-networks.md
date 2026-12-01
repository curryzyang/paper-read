# A Novel Hybrid Inference Scheme for Diffusion-Based AIGC Services in MEC Networks

- 区域：精读区
- 排名：10
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Xinyi Zhuang, Jiaqi Wu, Yuan Luo, Ming Tang, Huaizhe Liu, Hongjia Wu, Lin Gao, Qinyu Zhang
- 机构：Guangdong University of Finance, Harbin Institute of Technology, Shenzhen, Southern University of Science and Technology, Shenzhen Loop Area Institute, The Chinese University of Hong Kong, Shenzhen, The Education University of Hong Kong
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35010v1) · [PDF](https://arxiv.org/pdf/2611.35010v1)

## TLDR
The paper proposes a hybrid inference scheme for diffusion-based AIGC in MEC networks that shares common intermediate results among semantically similar users via public prompts and then personalizes outputs, with a new quality metric and joint optimization of user clustering, inference steps, and resource allocation via semantic clustering and DRL-plus-optimization, achieving 36.8%–94.3% performance gains over benchmarks.

## Abstract
AI-Generated Content (AIGC) powered by Generative Diffusion Models (GDMs) is transforming content creation and driving significant advancements across various fields. With the advancement of Mobile Edge Computing (MEC) and model compression techniques, GDMs are increasingly being deployed on Edge Servers (ESs) and User Equipment (UEs), offering more adaptive and flexible AIGC services. In the MEC scenario, however, designing an efficient inference scheme remains a significant challenge, due to the diverse intentions of users, as well as the resource limitations of ESs and UEs. In this work, we propose a novel Hybrid Inference Scheme (HIS) for MEC-enabled AIGC services, consisting of two phases: (i) a common inference phase that generates shared intermediate results for users with similar intentions using public prompts derived from their provided personal prompts, and (ii) a personalized inference phase that generates final results (contents) for each individual user based on their personal prompts. To quantitatively measure the service quality of the HIS, we derive a novel Hybrid Inference Quality Metric (HIQM) through real-world data, which measures the semantic alignment of generated content across varying semantic similarities and common inference steps. Building upon this metric, we formulate a joint optimization problem that integrates user clustering, model inferencing, and resource allocation, aiming to optimize service quality, delay, and energy consumption jointly. We further propose a semantic-based user clustering approach, and an integrated deep reinforcement learning and optimization approach for model inferencing and resource allocation. Simulation results demonstrate that our approach significantly outperforms existing benchmarks, achieving performance improvements ranging from 36.8% to 94.3%.


## 精读解读（中文）
### 一、研究动机
在MEC场景中，扩散模型驱动的AIGC服务受用户意图多样、边缘服务器与终端资源受限影响，现有独立推理方案未利用用户意图相似性，而现有协作推理又常以随机选取或过度同质化方式共享中间结果，难以兼顾质量、时延与能耗。为此，论文希望设计一种能利用意图相似性进行协作、并可联合优化用户聚类、模型推理与资源分配的高效推理方案。

### 二、技术方案（Method）
论文提出两阶段混合推理方案HIS：第一阶段为公共推理，基于由用户个人提示派生出的公共提示，为意图相似用户生成共享中间结果，并设计语义强度调制器SIM增强公共推理；第二阶段为个性化推理，各用户基于个人提示从共享中间结果继续生成最终内容。为量化HIS服务质量，论文通过真实数据拟合出混合推理质量指标HIQM，刻画不同语义相似度与公共推理步数下生成内容与提示的语义对齐程度；在此基础上建立联合优化问题，集成用户聚类、模型推理与资源分配，采用改进的层次凝聚聚类HAC进行语义用户聚类，并用IPPO深度强化学习优化公共/个性化推理步数，再基于凸优化推导资源分配的闭式解。

### 三、结果（Result）
仿真结果表明，所提方案在服务质量、时延和能耗的综合权衡上显著优于现有基准，性能提升范围为36.8%至94.3%。核心发现是：按语义相似性聚类并合理划分公共与个性化推理步数，可在保证生成内容语义对齐的同时减少冗余计算；联合优化推理步数与资源分配比单独优化更有效。

### 四、结论（Conclusion）
论文表明，面向MEC中扩散模型AIGC服务，利用用户意图相似性进行公共-个性化混合推理，并将用户聚类、模型推理和资源分配联合优化，能够显著提升整体服务性能。HIS与现有模型加速、压缩及LoRA类个性化方法正交，具备可组合性和实际部署潜力。

### 五、方法论与关键技术细节
关键实现包括：以SDE视角描述GDM反向去噪推理，公共推理步数和个性化推理步数作为核心决策变量；HIQM由真实实验数据导出，依赖语义相似度与公共步数，具有数据依赖性；用户聚类采用语义约束下改进HAC；推理步数由IPPO学习优化，资源分配由凸优化给出闭式解；场景为一个ES与多个UE均部署压缩后GDM，目标联合优化质量、时延与能耗。局限性在于评估以仿真为主，HIQM的泛化性依赖数据覆盖，DRL训练与聚类计算带来额外复杂度，且方案效果受用户意图分布和模型压缩部署条件影响。
