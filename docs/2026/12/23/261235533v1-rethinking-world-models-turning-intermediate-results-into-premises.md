# Rethinking World Models: Turning Intermediate Results into Premises

- 区域：精读区
- 排名：6
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Mohan Liu
- 机构：Harbin Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35533v1) · [PDF](https://arxiv.org/pdf/2612.35533v1)

## TLDR
The paper proposes a recursive state-machine world model that generates, evaluates, and reuses intermediate propositions as premises—supervised by their downstream prediction benefit—and shows a 1.8M-parameter model trained for one epoch improves mean success on four visual control generalization sets by 16.25 percentage points over LeWM.

## Abstract
We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks by 16.25 percentage points. Fitting the state machine to LeWM's representations also substantially improves planning on Push-T. Experiments that intervene on the intermediate propositions show that the machine makes use of what it generates.


## 精读解读（中文）
### 一、研究动机
神经世界模型通常通过固定结构的一次前向计算完成预测，网络结构和可用资源限制了单次推理可组织的计算量。论文追问网络能否在不增加参数的情况下，通过递归生成、评估并把中间命题或表示作为下一步前提来扩展推理能力，并解决此类中间命题通常没有直接标签的问题。

### 二、技术方案（Method）
论文先提出理想状态机，由读取器、生成器、比较器和压缩器在命题空间中反复生成、评价、压缩并复用中间命题，再用神经网络逼近该机器。视觉世界模型采用JEPA式离线无奖励学习，从观测和动作编码得到Z_t与U_t，命题表示为[Z_t,U_t,F_t]，由Writer生成中间命题、Generator产生候选世界变化，在同一外时间步内以共享参数迭代K个内部轮次并输出Z_t+ΔZ_t^K。命题空间按组维护，压缩器重组记忆，门控网络输出保留门与写入门以融合旧记忆、压缩内容和当前命题。训练使用未来预测损失、随机掩码中间状态的掩码预测损失、基于下游预测误差改善的hinge命题价值监督以及逐门独立的目标模仿损失；规划时冻结参数，用CEM在潜空间优化动作序列，并通过MPC在环境反馈后写入观测变化并重规划。

### 三、结果（Result）
模型以约1.8M参数、仅为LeWM约十分之一的参数量且只训练一个epoch，在四个视觉控制任务泛化集上的平均成功率提升16.25个百分点，并报告均值成功率82.00%。将状态机拟合到LeWM共享表示上也能显著改善Push-T规划。干预实验显示，在固定权重和轮次时冻结或打乱中间命题会同时损害预测与规划，且递归过程中平均预测误差逐步下降，说明机器确实使用了自己生成的命题。

### 四、结论（Conclusion）
世界模型的能力不仅取决于参数量，也取决于如何组织递归计算并把中间结果转化为后续推理前提。通过以下游预测改善来监督命题价值，网络可以在缺少中间标签时学会生成、保留、压缩和更新命题，并以较小参数和训练成本获得更强的泛化控制与规划表现。

### 五、方法论与关键技术细节
命题价值定义为保留旧记忆与写入新命题两条分支的下游误差之差，即V=保留误差减写入误差，价值依赖当前命题空间上下文，同一命题在不同状态下价值不同。门控监督对每个门分别做正负扰动g_i±δ_i且δ_i=g_i(1-g_i)，用下游误差差确定目标并配合tanh归一化，比较器本身无可训练参数；总损失由预测、掩码预测、hinge价值与门模仿项按λ权重组成，目标编码器采用在线参数的指数滑动平均并停止梯度。实现中跨轮共享参数、Z_t与U_t保持固定、命题空间分组有限且训练时变化历史长度并做RMS幅度校准以减小数值漂移；方法为离线无奖励且不依赖目标或物理状态，局限在于命题语义不可解释、有限记忆下的价值是上下文相关且单个写入可能整体有用但局部无益，因此需要独立门控监督。
