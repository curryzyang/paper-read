# STP: A Parameter-level Sharing CFD Surrogate Model for Steady and Transient Tasks

- 区域：精读区
- 排名：4
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Zhongqi Hu
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11738v1) · [PDF](https://arxiv.org/pdf/2612.11738v1)

## TLDR
The paper proposes STP, a parameter-sharing multi-task CFD surrogate model with branched encoders/decoders and a shared Transolver-based processor, enabling simultaneous steady-flow prediction and transient time-sequence inference using one set of trainable parameters and an alternating training strategy.

## Abstract
Fluid dynamics surrogate models based on deep learning have developed rapidly, but current works focus solely on single task, either predicting steady convergent flow fields or inferring unsteady time sequences. In this paper, we propose the Steady-Transient Predictor (STP), a parameter-level sharing multi-task computational fluid dynamics (CFD) surrogate model for both steady and unsteady tasks. The STP has an architecture of two branched encoders, one shared processor, and two branched decoders. Its processor consists of multiple Transolver modules connected in series, which learn the spatial operators of the two-dimensional incompressible Navier-Stokes equations. Its decoder on the transient branch consists of multiple MeshGraphNet (MGN) modules connected in series, which learn the time-discrete integration operator. We employ a batch-level alternating training strategy, enabling it to balance performance across both tasks while avoiding catastrophic forgetting. STP uses one set of trainable parameters to simultaneously solve both steady and transient tasks. The results show that STP successfully captured flow patterns in both tasks sharing one checkpoint, but few bad cases exist. We also trained the STP on two independent processors as an ablation experiment. The results showed that the shared architecture reduced the number of parameters by 24.05%, while improving accuracy by 7.87% for steady tasks. However, in transient tasks, accuracy for single-step predictions decreased by 11.91%, and the long-term extrapolation divergence rate increased by 33.91%. The model capability of STP, including the precision of physical field prediction and the ability to resist error accumulation and pattern collapse during autoregressive rollout, requires further research and optimization.


## 精读解读（中文）
### 一、研究动机
现有AI4CFD代理模型多只面向单一任务，要么预测稳态收敛流场，要么推演非定常时序，而工程评估常需同时获得设计工况稳态参考流场与扰动后的瞬态恢复过程。作者因此提出能否用一套可训练参数同时求解稳态预测与瞬态 rollout，并避免分阶段训练导致的灾难性遗忘。

### 二、技术方案（Method）
STP将非定常PDE分解为时间项与空间算子，稳态视为时间项为零的极限，因此采用“双分支编码器—共享处理器—双分支解码器”架构：稳态与瞬态编码器均为MLP，将几何坐标与物理特征映射到统一潜空间；共享处理器由多层Transolver物理切片自注意力模块串联，学习二维不可压缩N-S方程空间算子；稳态解码器用MLP直接输出收敛场，瞬态解码器用多层MeshGraphNet在网格拓扑上做消息传递并预测状态增量Δu，再由MLP输出，从而拟合时间离散积分算子。训练采用批次级交替策略，在AirfRANS稳态任务（约18万节点，720/80/200划分）与Cylinder Flow瞬态任务（约1885节点，1000/100/100划分，600步序列）间交替取批次更新共享参数；推理时稳态单次前向，瞬态以当前状态和图拓扑自回归预测增量并迭代推进。

### 三、结果（Result）
实验表明STP用一个共享checkpoint成功捕捉了两类任务的流场模式，但仍存在少量bad cases。与两个独立处理器消融相比，共享架构参数数量减少24.05%，稳态任务精度提升7.87%；但瞬态任务单步预测精度下降11.91%，长期外推发散率上升33.91%。

### 四、结论（Conclusion）
参数级共享在稳态预测与参数效率上表现出优势，说明单一代理模型同时服务稳态与瞬态任务具有可行性。然而共享架构对瞬态单步精度和长期自回归稳定性造成退化，误差累积与模式坍塌问题仍需进一步研究和优化。

### 五、方法论与关键技术细节
方法关键先验是二维不可压缩N-S方程可拆分空间算子与时间项，稳态对应算子零点搜索、瞬态对应空间算子时间积分；编码器沿特征维拼接空间几何属性与物理特征，输出维度对齐共享Transolver隐藏维。共享Transolver层采用PreNorm与残差连接，核心为物理切片聚合、缩放点积注意力和切片状态广播回节点；瞬态MGN重新引入局部图拓扑，进行边特征计算、节点邻域聚合、与Transolver特征残差拼接后预测Δu而非直接预测u。数据与实现上使用AirfRANS稳态翼型流场和Cylinder Flow瞬态圆柱绕流，训练采用批次级交替以平衡共享处理器梯度；可见文本未完整给出损失函数、学习率、层数、切片数等超参，且模型仍受瞬态自回归误差累积、长期发散和少量坏例限制。
