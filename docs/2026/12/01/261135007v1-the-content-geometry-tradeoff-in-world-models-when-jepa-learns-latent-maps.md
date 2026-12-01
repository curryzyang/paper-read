# The Content-Geometry Tradeoff in World Models: When JEPA Learns Latent Maps

- 区域：精读区
- 排名：7
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Mengye Ren, Ying Wang, Christopher Hoang, Yilun Kuang, Yann LeCun
- 机构：AMI Labs, New York University
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35007v1) · [PDF](https://arxiv.org/pdf/2611.35007v1)

## TLDR
The paper shows that sliced variance regularization (SVReg) gives JEPA world models smooth latent geometry for planning but can trade away slowly changing task-relevant content, and proposes Slow SVReg to preserve that content and improve planning across navigation, reaching, and manipulation tasks.

## Abstract
A latent world model for planning needs two properties: latent distances that smoothly track progress toward a goal (geometry), and task-relevant factors that remain decodable from the latent representation (content). Common approaches prevent representation collapse with a stop-gradient (SG) target or a distributional regularizer, but we find that both often yield poor latent geometry. In this paper, we introduce sliced variance regularization (SVReg), which imposes a variance floor on latent projections along random directions. SVReg learns a smooth map of the agent's state. Its latent trajectories are smooth, and its latent distances track progress in navigation and reaching. These geometric benefits, however, can come with a tradeoff in content. SVReg can discard slowly changing, hard-to-predict factors, such as the pose of a manipulated object, that SG variants tend to preserve. To address this tradeoff, we propose Slow SVReg, which favors slowly changing factors with a slowness term and a gated residual predictor. It keeps these factors and improves planning. This simple recipe has the highest planning success in the hard settings of five visual control tasks, and it learns latent maps from first-person mazes and city walks.


## 精读解读（中文）
### 一、研究动机
面向规划的潜在世界模型同时需要几何性质与内容性质：潜在距离应平滑反映向目标推进的程度，任务相关因素也应保持可解码。作者发现，常用的停止梯度目标与分布正则化虽能防止表征坍塌，却常导致潜在几何变差；而能改善几何的切片方差正则化又可能丢弃缓慢变化、难以预测的任务内容，形成内容—几何权衡。

### 二、技术方案（Method）
方法基于无停止梯度的JEPA潜在动力学，用编码器将观测映射为潜在变量、用动作条件预测器建模时序转移。核心模块包括：对随机单位方向上的潜在投影施加单侧方差下限的切片方差正则化SVReg；在一组固定慢通道上加入按方差归一化的慢度项；以及默认复制当前潜在、仅学习预测变化并由可学习门控缩放的残差预测器，门控初始化为0.1。训练目标为JEPA预测损失加SVReg权重λ与慢度项权重β，推理时在潜在空间进行规划，并在五个视觉控制任务、第一人称迷宫和城市步行数据上评估。

### 三、结果（Result）
SVReg使潜在轨迹更平滑，潜在距离在导航与到达任务中能跟踪进度，第一人称迷宫中主成分可反映智能体位置；但会丢失缓慢且难预测的内容，例如方块高度或物体位姿。停止梯度变体更易保留这些内容，却出现几何锯齿和有限数据下的信号坍塌。Slow SVReg在保留慢变内容的同时改善规划，在五个视觉控制任务的困难设置中取得最高规划成功率，并在迷宫、Reacher、Cube、PushT及城市步行潜在地图上表现突出。

### 四、结论（Conclusion）
论文提出并实证了世界模型中的内容—几何权衡：无停止梯度的可预测性压力会抑制噪声但也压缩难预测因素，停止梯度则因单边目标导致几何不佳且对数据稀缺脆弱。通过慢通道与门控残差预测器偏好慢变因素，Slow SVReg能在不依赖停止梯度的情况下兼顾几何与内容，是一种简单且跨导航、建图、到达与操作任务有效的配方。

### 五、方法论与关键技术细节
线性动力学分析表明，无停止梯度目标会惩罚不可解释的目标方差，停止梯度目标在有限样本下可能读取噪声并出现信号坍塌，噪声虚假滞后协方差量级约为σ²√(d/T)；内容丢失主要来自潜在容量竞争，动作解释方差少且持续性高的因素更易被保留。评估使用留出数据上的岭回归读出R²与二值因素AUC衡量内容，并用潜在轨迹平滑性与距离排序衡量几何；SVReg通过随机方向投影检查混合方向，慢度项仅作用于固定慢通道子集，门控初值0.1。关键局限是理论分析主要基于线性编码器与线性预测器，慢通道集合固定，权重与任务相关，且方法仍可能丢弃极难预测的慢变因素。
