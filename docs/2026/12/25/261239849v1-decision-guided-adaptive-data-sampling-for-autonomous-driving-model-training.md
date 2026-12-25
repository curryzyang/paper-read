# Decision-Guided Adaptive Data Sampling for Autonomous Driving Model Training

- 区域：精读区
- 排名：4
- 匹配度：4.9/10
- 来源：arxiv
- 作者：Masaki Nambata, Shota Yamazaki, Jo Nishiyama, Takuya Nanri
- 机构：Nissan Motor Co., Ltd.
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39849v1) · [PDF](https://arxiv.org/pdf/2612.39849v1)

## TLDR
This paper proposes a decision-guided adaptive data sampling framework that uses an ontology of driving decisions and their causal factors to dynamically retrieve and add underrepresented low-performing scenes during training, improving data efficiency and autonomous driving model performance on rare safety-critical scenarios.

## Abstract
Large-scale driving datasets are widely used to expose autonomous driving models to diverse scenes. However, real-world datasets often contains redundant scenes, creating biased distributions in which safety-critical scenarios are highly rare. This limits models' exposure to safety-relevant scenarios and degrades their performance on safety-critical scenarios. Moreover, the optimal balance between the long tail and common driving scenes cannot be determined in advance because it depends on the definition of rarity, training stability, and model characteristics. To address this problem, we propose a training framework that dynamically optimizes model experience through ontology-based data sampling. The ontology represents driving decisions and their causal factors, allowing scenes to be evaluated not only by model performance but also by driving-relevant events. Using this representation, the framework updates the training dataset according to the learning status of the models. Our experiments show that our method improves the data-efficiency of training and performance in rare driving scenarios.


## 精读解读（中文）
### 一、研究动机
大规模真实驾驶数据以常规跟车、直行等场景为主，存在大量冗余，导致数据分布偏斜、安全关键的长尾场景极为稀少，模型在安全相关场景上的表现受限；而长尾与常见场景的最优配比取决于稀有性定义、训练稳定性与模型特性，无法预先确定。已有的预筛选式数据策展依赖数据分布而非具体模型的学习状态，主动学习式方法又仅以预测精度判定样本，无法揭示模型究竟在哪些驾驶决策及其因果因素上失败，因此难以有针对性地补足模型缺失的经验。

### 二、技术方案（Method）
该方法先为数据集自动构建本体标注：将样本以 2 Hz 滑窗切分为 8 秒序列（步长 1 帧，关键帧为 t+4，t~t+3 为历史、t+4~t+15 为未来），输入 10 Hz 的相机数据、自车状态与轨迹；先由规则从封闭集合中提取纵/横向 Meta Action，再用大型视觉语言模型（Qwen）基于历史信息开放式标注关键目标、交通灯、让行/停止控制、道路事件、车道线、路径意图与 ODD 约束等因果因素，并在两步推理中先选出 Top-3 关键原因、再结合未来信息与 Meta Action 预测纵向与横向 Driving Decision，最后将决策作为高层概念、因果因素名称及其位置/状态属性作为低层实体，用 has 等关系连成知识图谱并经专家人工复核修正。训练阶段采用迭代式自适应采样：设定总数据预算 B，第 1 个 epoch 按各决策在全集中的出现频率升序取前 10% 样本构成初始子集以避免冷启动的性能退化；此后每个 epoch 在验证集上以多任务指标的加权平均计算样本得分 S，将超过阈值的低分样本的本体作为查询，转成离散特征向量后与训练池中未入选样本计算余弦相似度，取 top-k 加入训练集，直至达到预算，再在扩充后的子集上继续训练。

### 三、结果（Result）
作者报告，该框架通过按模型当前学习状态持续补充缺失的决策—因果体验，在受限数据预算下提升了训练的数据效率，并在稀有/长尾驾驶场景上取得优于基线的性能与鲁棒性；同时消融显示以本体（决策+因果因素）检索比仅按精度筛选样本更能定向补足模型的薄弱环节。由于全文表格数据未在可见文本中完整呈现，具体数值指标需以原文定量评估表为准。

### 四、结论（Conclusion）
将场景表示为“驾驶决策—因果因素”本体，并以其检索相似场景进行动态采样，可在不预先人为设定长尾比例的前提下，让模型经验随其学习状况自适应演化；该方法在保持端到端自动驾驶模型训练效率的同时，显著增强了对安全关键稀有场景的覆盖与鲁棒性，说明从决策过程而非仅从精度或视觉相似性来评估样本，是数据高效训练的有效路径。

### 五、方法论与关键技术细节
关键实现细节包括：序列切分为 8 秒、2 Hz、1 帧步长，关键帧 t+4，自车状态与轨迹 10 Hz；驾驶决策与 Meta Action 均取自封闭标签集（引用 Alpamayo 的 Chain of Causation 定义），因果因素为开放式 VLM 标注但给出七类代表性类别并优先输出直接原因、无则输出 None；本体图按纵向/横向两个决策拆分为子图以提升检索多样性，因果因素经 VLM 归一化为名称实体并将位置、状态等属性作为低层实体与关系；检索中用余弦相似度在嵌入空间做 TopK，训练集与候选池互斥且总预算 B 截断；初始化取决策频率最低的 10% 样本；超参如低分阈值、top-k、预算 B、初始比例均需人工设定，且流程依赖大规模 VLM/LLM 标注与专家复核，标注成本、VLM 噪声以及本体模式与阈值设定的通用性构成其主要局限。
