# Context-Enriched Graph Neural Networks for EV Charging Station Energy Demand Forecasting

- 区域：精读区
- 排名：9
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Lydia Douaidi, Latifa Aya Zekri, Sidi-Mohammed Senouci, Fouzi Harrou
- 机构：King Abdullah University of Science and Technology, École Supérieure en Informatique 08 Mai 1945, Université Bourgogne Europe
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.07986v1) · [PDF](https://arxiv.org/pdf/2612.07986v1)

## TLDR
This paper proposes a context-enriched spatio-temporal graph neural network framework that integrates historical load, points-of-interest, and population density to forecast EV charging station energy demand more accurately than LSTM and GRU baselines across urban and semi-rural datasets.

## Abstract
Efficient management of electric vehicle charging station (EVCS) networks is essential to ensure grid stability and sustainable urban mobility. Accurate load forecasting supports operators in balancing energy consumption, handling variable demand, and planning infrastructure expansion. However, existing forecasting methods often neglect spatial dependencies among stations, or insufficiently exploit heterogeneous urban data, limiting prediction accuracy. This paper proposes a spatio-temporal graph neural network (STGNN) framework that integrates heterogeneous features, historical load profiles, points-of-interest distributions, and population density into static spatial graphs for EVCS forecasting. Four advanced STGNN architectures, Multivariate Time Graph Neural Network (MTGNN), Attention-Based Spatio-Temporal Graph Convolutional Network (ASTGCN), Spatio-Temporal Convolution (STConv), and Attention Temporal Graph Convolutional Network (A3TGCN), are systematically benchmarked against temporal baselines, Long Short-Term Memory (LSTM) and Gated Recurrent Unit (GRU). Experiments on two geographically diverse datasets, Palo Alto, USA (urban), and Yonne, France (semi-rural), demonstrate that the best STGNN reduces test root mean squared error to 8.32 and 15.16, compared with 10.65/18.24 for LSTM and 11.31/20.36 for GRU, with $R^{2}$ up to 0.86. Graph-based spatio-temporal modeling enables accurate, efficient, and generalizable EVCS forecasting across diverse urban settings.


## 精读解读（中文）
### 一、研究动机
电动汽车充电站网络扩张带来峰值负荷与电网稳定压力，准确预测充电需求对运营商平衡能耗、规划扩容和电网协调至关重要。现有方法常忽略站点间空间依赖，或未充分利用POI、人口密度等异构城市数据，导致预测精度受限。

### 二、技术方案（Method）
论文构建站点级日前预测框架：将充电站作为静态空间图节点，边由道路网络连通性（如站间旅行时间）和功能邻近关系定义，并采用有向加权边表达负载再分配等方向性影响；节点特征融合历史充电负荷、POI分布、人口密度和时间指标。时间维度用滑动窗口构造输入张量 X_{t-w+1:t}∈R^{w×N×F}，经时空编码器和图消息传递/图卷积联合建模站点自身历史与邻居活动，再由预测头输出未来w步各站需求。研究系统比较MTGNN、ASTGCN、STConv、A3TGCN四类STGNN，并与仅用时间序列的LSTM、GRU基线对照；推理时以历史窗口生成下一日各站预测。

### 三、结果（Result）
在两个地理差异明显的数据集Palo Alto（城市）和Yonne（半乡村）上，最佳STGNN将测试RMSE降至8.32和15.16，优于LSTM的10.65/18.24和GRU的11.31/20.36，R²最高达0.86。结果表明引入站点间图结构和POI、人口密度等上下文特征能稳定提升日前充电负荷预测精度，并在城市与半乡村场景中保持泛化能力。

### 四、结论（Conclusion）
图基时空建模能够同时利用充电站空间相关性与时间动态，是提升EVCS能量需求预测精度和跨区域适用性的有效方案。该框架面向日前站点级预测，更适合容量规划、投资决策和电网协调，而非分钟级实时控制。

### 五、方法论与关键技术细节
关键实现包括静态图拓扑固定而节点状态随时间演化、边采用道路连通性与功能邻近并赋权且有向、滑动窗口长度w与节点特征维数F构成输入，以及消息函数M和节点更新函数U实现邻域信息传播。实验使用Palo Alto和Yonne两个真实数据集，评价指标包括RMSE和R²，并以LSTM、GRU作为纯时间基线保证对比公平。方法优势是数据需求相对可控、可复现且适配异构城市环境；局限在于静态图不刻画动态拓扑，日级预测粒度较粗，图构建依赖道路、POI和人口数据质量，且预览未完整披露损失函数与全部超参数细节。
