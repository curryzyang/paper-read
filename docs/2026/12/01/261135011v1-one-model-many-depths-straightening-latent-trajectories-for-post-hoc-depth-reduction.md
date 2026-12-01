# One Model, Many Depths: Straightening Latent Trajectories for Post-Hoc Depth Reduction

- 区域：精读区
- 排名：3
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Siddharth Rout, Nguyen Thi Hong Linh, Peter Yichen Chen, Eldad Haber
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35011v1) · [PDF](https://arxiv.org/pdf/2611.35011v1)

## TLDR
The paper proposes a trajectory-straightening regularizer that encourages transformer layers to update latent states in a shared direction, enabling post-hoc depth reduction via extrapolated layer replacement and producing more depth-flexible models that degrade more gracefully—though with real trade-offs and no uniform win over LayerDrop.

## Abstract
Stacked layers in a transformer can be read as steps of a discretized ODE acting on a latent state. In standard models, this latent trajectory is strongly curved, and pruning layers after training sharply degrades performance. We propose a trajectory-straightening regularizer that penalizes each layer's update for deviating from the average update, which pushes successive layers to move the hidden state in a shared direction. At inference, an extrapolation rule replaces dropped layers by repeating the last computed update. We test the idea on vision transformers (for classification of MNIST, CIFAR100, satellite cloud images) and on diffusion transformers (for MNIST super-resolution, Moving MNIST video prediction, 2m temperature nowcasting). The regularizer lowers a directional-misalignment measure by one to several orders of magnitude and, at moderate strengths, largely preserves full-depth quality on most tasks. Models trained with it degrade far more gracefully than unconstrained models when layers are removed, and more gracefully than LayerDrop under aggressive reductions, although LayerDrop is as good or better for mild reductions. The costs are real: lower full-depth quality at large $λ$, steep accuracy loss under aggressive depth reduction on harder tasks, and slower optimization. We compare against LayerDrop, a structured-dropout baseline, on every task. Our evidence is that shaping the geometry of latent trajectories is a promising route to depth-flexible models, not that it already beats existing alternatives. Code is available at https://github.com/Siddharth-Rout/straightenedTransformer.


## 精读解读（中文）
### 一、研究动机
标准Transformer的堆叠层可视为作用于潜状态的离散ODE步骤，但训练后的潜轨迹曲率较大，直接剪除层会导致性能急剧下降。作者希望通过对潜轨迹几何进行塑形，使模型在训练后能够灵活减少深度，并让移除层后的性能退化更平缓。

### 二、技术方案（Method）
将每层更新视为潜状态轨迹的一步，在训练损失中加入轨迹拉直正则项，惩罚各层更新偏离平均更新的程度，从而推动连续层沿共享方向移动潜状态；在视觉Transformer分类任务（MNIST、CIFAR100、卫星云图）和扩散Transformer任务（MNIST超分辨率、Moving MNIST视频预测、2m温度临近预报）上训练并评估；推理时若丢弃某些层，则用重复最后已计算更新的外推规则替代被丢弃层的更新；并在所有任务上与LayerDrop结构化-dropout基线比较。

### 三、结果（Result）
该正则项使方向错位度量降低一到数个数量级；在中等正则强度下，大多数任务的全深度质量基本得到保持；移除层时，使用该正则训练的模型比无约束模型退化更平缓，且在激进降深时优于LayerDrop，但在轻度降深时LayerDrop相当或更好；代价包括大λ下全深度质量下降、较难任务在激进降深时精度陡降以及优化变慢。

### 四、结论（Conclusion）
结果表明，塑形潜轨迹几何是实现深度灵活模型的一条有前景路径；但现有证据不支持其已经全面优于LayerDrop等替代方案，更多是提供了轨迹正则化方向的初步验证。

### 五、方法论与关键技术细节
关键实现是每层更新与平均更新的方向一致性惩罚，正则强度λ需要在全深度质量与降深鲁棒性之间权衡；推理外推采用重复最后更新而非重新训练；实验覆盖视觉分类与扩散式生成/预测任务，并与LayerDrop逐任务对比；局限性包括大λ损害全深度性能、难任务激进减深仍显著掉点、优化变慢，且结论受限于所列任务与模型规模。
