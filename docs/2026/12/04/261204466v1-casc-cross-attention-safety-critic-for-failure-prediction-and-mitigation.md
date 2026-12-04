# CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation

- 区域：精读区
- 排名：1
- 匹配度：5.2/10
- 来源：arxiv
- 作者：William Sharpless, Apoorva Sharma, Edward Schmerling, Karen Leung, Asher James Hancock, Maximilian Igl, Sushant Veer, Thomas Tian, Sylvia Lee Herbert, Boris Ivanovic, Marco Pavone
- 机构：University of California, San Diego, Princeton University, University of Washington, Stanford University, NVIDIA
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04466v1) · [PDF](https://arxiv.org/pdf/2612.04466v1)

## TLDR
The paper introduces CASC, a cross-attention safety critic that reads a VLA’s frozen VLM key-value cache to predict downstream action-expert safety-failure distributions and candidate-trajectory safety values, enabling proactive failure prediction and mitigation that reduces failures by 15% when used to rank actions.

## Abstract
A generalist policy must continuously navigate a diverse range of hazards under uncertainty and latency. Yet, state-of-the-art driving foundation models exhibit collision rates that are orders of magnitude higher than those of humans. Moreover, existing methods treat failure as the binary complement of success, obscuring differences in severity and frequency. We investigate whether a VLA forecasts its own safety failures from the latent state of its underlying VLM, enabling proactive failure prediction and mitigation. To investigate this, we introduce the Cross-Attention Safety Critic (CASC), which predicts (a) the distribution of downstream action-expert (AE) failures and (b) the safety values of candidate trajectories. We demonstrate the CASC achieves the strongest failure prediction compared to foundation-model baselines, probing methods, and the VLA's own VLM. Furthermore, using the CASC to rank AE actions for selection reduces failures by 15% with only one additional candidate draw. Together, these results establish the VLM's key-value cache as a resource for predicting and mitigating unsafe behavior.


## 精读解读（中文）
### 一、研究动机
通用驾驶VLA策略需在不确定性和延迟下持续规避多样风险，但现有驾驶基础模型碰撞率仍比人类高数量级；同时既有方法把失败视为成功的二元补集，掩盖了严重程度与频率差异。论文研究VLA能否从其底层VLM的潜在状态中预判自身安全失败，从而实现主动失败预测与缓解。

### 二、技术方案（Method）
提出CASC，一个附加于混合Transformer范式的交叉注意力安全评论器：以冻结VLM的K/V缓存为输入，用学习到的安全查询在每个解码层读取对应键值，并输出各安全谓词及联合目标在1、3、6秒时域上的分位数、违规概率和时域最小边距均值；可选动作条件头结合候选轨迹预测样本级安全值以做安全过滤。训练监督来自同一场景反复采样动作专家得到的经验结果分布，采用分位数回归、经验违规率二元交叉熵和标准化均值回归，场景为训练/评估划分单元。数据侧先用VLM辅助构建失败分类并提出可执行谓词，再用几何与运动学评估器大规模标注，扫描约50万场景构造约28万失败富集场景，每场景6条动作专家轨迹，约3000小时采样轨迹；另用约4千场景×100样本的密集分布语料校准，并在Alpamayo 2、Alpamayo 2 Edge和QwenDrive上实例化。

### 三、结果（Result）
在约25小时、14,062个留出场景上，CASC在联合失败风险与平均安全边距的四类二分类问题上取得最强综合失败预测性能，优于零样本前沿VLM、K/V MLP探针以及VLA自身VLM基线；简单识别场景是否存在失败时各方法尚可，但预测高概率失败、平均接近失败和平均失败时CASC优势明显，MLP探针在高严重度分类上的能力不足CASC的一半。用CASC对动作专家候选动作排序选择，仅增加一次候选采样即可将失败率降低15%。稀有失败模式对所有方法仍具挑战。

### 四、结论（Conclusion）
结果表明VLM的K/V缓存包含可用于预测下游动作专家安全结果的有用信息，CASC可作为VLA的运行时安全监控器，在无需动作专家推理时预判失败，也可作为安全过滤器在候选轨迹执行前评估和拒绝不安全动作。该工作将K/V缓存确立为预测与缓解不安全行为的资源，并支持通过新增查询和监督扩展新安全谓词。

### 五、方法论与关键技术细节
关键实现包括：VLM保持冻结，CASC通过动作专家式Transformer及缓存前缀注意力跨层读取K/V；A2上用预训练动作专家初始化，并设27个查询，即9个安全目标乘3个时域；每个查询输出5个分位数、违规概率和均值，边距限制在[-1,1]，轨迹按评估时域内最差边距汇总，联合目标为各谓词最小边距。评估使用固定非反应式场景几何和确定性可执行评估器，属于偏保守的物理检查而非完整语义或责任判断；推理时场景级预测一次解码完成，无需扩散去噪或轨迹采样。局限性包括稀有失败模式仍难预测、评估器阈值与谓词设计影响监督质量，以及数据构建依赖失败富集采样和固定场景几何。
