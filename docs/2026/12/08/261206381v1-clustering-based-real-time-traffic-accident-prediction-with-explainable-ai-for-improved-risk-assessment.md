# Clustering-Based Real-Time Traffic Accident Prediction with Explainable AI for Improved Risk Assessment

- 区域：精读区
- 排名：2
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Mohamed Mouaici, Fr{é}d{é}ric Royet
- 机构：Logipro
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06381v1) · [PDF](https://arxiv.org/pdf/2612.06381v1)

## TLDR
The paper proposes a clustering-based real-time traffic accident prediction framework that groups accident-prone zones by multi-source similarity, trains specialized predictive models per cluster, and uses LIME to provide interpretable explanations, improving accident detection and generalization to unseen zones.

## Abstract
This paper presents a novel approach for real-time traffic accident prediction that leverages a clustering-based methodology and integrates multiple data sources, including historical accident records, traffic conditions, weather information, and road infrastructure characteristics. The proposed system identifies accident-prone zones by analyzing geospatial patterns in accident occurrences and clusters these zones based on multi-criteria similarities. Subsequently, six predictive models are trained separately on each cluster to capture context-specific risk factors. The performance of the cluster-based models is evaluated against a global model trained on the entire dataset, showing that specialized models outperform the global model in detecting accident occurrences, with significant improvements in recall and F1-score. Further, the generalization ability of the approach is assessed by predicting accident occurrences in previously unseen zones, demonstrating the effectiveness of the clustering approach. To enhance interpretability, the integration of LIME (Local Interpretable Model-agnostic Explanations) is proposed to provide textual explanations for each prediction, supporting informed decision-making and proactive accident prevention.


## 精读解读（中文）
### 一、研究动机
交通事故每年造成约119万人死亡和大量伤害，经济与社会成本高，实时事故预测是主动道路安全管理的关键工具。现有研究仍受数据标准化不足、时空依赖建模不充分、跨区域泛化能力弱以及预测可解释性不足等限制。本文希望构建兼顾准确性、可迁移性和透明度的实时事故预测系统，并通过聚类使模型适配不同区域特征，借助可解释AI支持交通管理者决策。

### 二、技术方案（Method）
研究整合ONISR三年157,561起事故记录、Weatherstack天气、HERE实时交通和OpenStreetMap道路设施数据，经GPS与完整日期合并、类别数值化、相关性特征筛选和归一化后保留48个特征。以Haversine距离和1 km半径识别出88个事故多发区，再依据天气、交通和基础设施多准则特征用DBSCAN将区域聚为6簇并剔除噪声区。对每起事故提取前6小时观测，将t与t-1标为事故、t-2至t-6标为非事故，以80/20划分数据并仅在训练集用SMOTE平衡类别，在每簇分别训练SVM、决策树、随机森林、XGBoost、ANN和加权分类模型WCM六个二分类器。新区域先以簇内区域平均特征向量表示簇质心，再用融合Haversine地理距离及交通、天气、设施差异的欧氏距离分配到最近簇并复用该簇模型，最后对每个簇模型应用LIME并通过扰动输入和局部线性代理模型生成自然语言解释。

### 三、结果（Result）
在未过采样的20%原始测试集上，按簇训练模型整体在综合F1和部分召回指标上优于全量全局模型：XGBoost簇模型取得最高平均Precision 0.675、Recall 0.625和F1 0.649，优于全局XGBoost的0.559、0.642和0.598；随机森林簇模型F1为0.619，高于全局的0.593，但Recall从0.623降至0.602；决策树簇模型Recall从0.534升至0.625、F1从0.534升至0.572，而SVM簇模型表现下降。新区域分配实验表明该聚类式方案可泛化到未见区域，LIME为每次预测提供可读的局部风险因素解释。

### 四、结论（Conclusion）
聚类式实时事故预测框架通过识别事故多发区并按多准则相似性分组，使各簇模型能够捕捉本地化风险模式，在综合F1和部分召回场景中优于单一全局模型，并支持新区域复用相近簇模型。结合LIME的文本解释可提升预测透明度，为交通信号调整、预警发布和限速等主动干预提供依据。

### 五、方法论与关键技术细节
关键实现包括1 km半径与Haversine邻近定义事故多发区、DBSCAN无需预设簇数且可识别任意形状和噪声、6簇分别建模、每起事故前6小时窗口构造标签、80/20划分且SMOTE仅作用于训练集、原始类别分布保留用于测试、簇质心平均向量与地理/交通/天气/设施综合距离完成新区域分配。局限在于数据仅覆盖法国三年且依赖外部天气与交通API，1 km半径和DBSCAN参数按经验调节并剔除噪声区，SMOTE合成样本可能改变训练分布，LIME仅为局部近似解释，且部分模型指标并非全面提升。
