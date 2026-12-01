# BRepJEPA: Predictive Self-Supervised Learning on Heterogeneous B-Rep Graphs

- 区域：精读区
- 排名：9
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Konstantinos Gkrispanis, Stavros Nousias, André Borrmann
- 机构：Technical University of Munich
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35067v1) · [PDF](https://arxiv.org/pdf/2611.35067v1)

## TLDR
BRepJEPA is a joint-embedding predictive self-supervised pretraining method for B-Rep CAD models that learns transferable encoders by predicting latent representations of masked topology-defined entities from the rest of the solid, outperforming reconstruction-based and other evaluated frozen encoders, especially when labels are scarce.

## Abstract
We introduce BRepJEPA, the first joint-embedding predictive pretraining method for B-Reps. Unlike existing reconstruction-based methods for CAD, BRepJEPA predicts the latent representations of masked boundary loops, oriented edges, region boundaries, and faces from the rest of the solid. Our targets average normalized states across all layers of an exponential-moving-average teacher, while a sketched isotropic-Gaussian regularizer prevents dimensional collapse. We pretrain on 100k ABC solids and evaluate on four tasks against BRepMAE, Brep2Shape, UV-Net, and Graph-JEPA using their official implementations. BRepJEPA is the strongest of the evaluated frozen encoders on every task, with the largest margins when labels are scarce. Ablations show that multi-depth targets contribute most of the gain and that topology-defined targets provide additional improvements. These results establish latent prediction as an effective means of pretraining B-Rep encoders.


## 精读解读（中文）
### 一、研究动机
现有B-Rep自监督方法多通过重构被遮挡的几何或拓扑属性来预训练，目标是复现输入属性，而非围绕制造结构组织潜空间；同时CAD标注昂贵、无标注STEP模型丰富，因此需要一种面向B-Rep的潜空间预测式预训练方法。

### 二、技术方案（Method）
方法将实体建模为含面、边、顶点节点及八类有向关系的异质B-Rep图，使用UV网格CNN、NURBS控制网点网络、描述子MLP、边1D CNN和顶点MLP得到256维初始token，再经4层关系感知GATv2编码器输出实体表示。采用JEPA式教师—学生框架：在线分支编码被遮挡图，EMA教师编码完整图并提供目标；遮挡单元包括边界环、带方向coedge、连通面区域外边界和面，预测器以锚定面、目标族、方向嵌入及目标实体mask token为查询，预测多深度教师表示。教师目标对全部层级的LayerNorm归一化表示取平均，在线投影嵌入施加SIGReg各向同性高斯正则以防止维度坍缩；损失为按目标族内平均后再跨族平均的SmoothL1，并对教师目标停止梯度。预训练数据为10万ABC实体，下游以冻结编码器在Fusion 360面分割、MFInstSeg加工特征分割、TMCAD零件分类和BrepEDIT编辑结果检索上评估。

### 三、结果（Result）
在四个下游任务的冻结编码器比较中，BRepJEPA均优于BRepMAE、Brep2Shape、UV-Net和Graph-JEPA，相对掩码重构最高提升约9.5个macro-F1点，且标签越稀缺优势越大。消融显示多深度教师目标贡献最大，拓扑定义目标相较同规模随机局部目标稳定提升约0.6至1.5个点，并在编辑结果检索任务上领先。

### 四、结论（Conclusion）
结果表明，在B-Rep上进行潜空间预测而非输入重构，可学习到更具迁移性的几何与拓扑表示，是预训练B-Rep编码器的有效途径；该工作建立了首个面向B-Rep的联合嵌入预测预训练框架。

### 五、方法论与关键技术细节
实现上每个实体图采样2个环、4个coedge、1个区域边界和3个面目标并逐步重采样，区域为1至3跳面邻接、3至25个面，超过64个实体的目标用64个均匀间隔token表示；coedge目标经随机初始化且冻结的方向条件映射构造，遮挡边关联顶点也被遮挡，涉及遮挡边的loop-succession关系被移除。SIGReg在每实体抽一个实体的子批次上计算以避免面间非独立偏差，随机方向投影后用17个t点梯形积分近似Epps-Pulley距离；EMA教师、stop-gradient和按族均衡损失是关键约束。局限包括预训练仅用ABC数据、评估限于四个任务且主要针对冻结编码器迁移，方法依赖B-Rep拓扑目标设计与异质图建模。
