# Learning to Solve Non-Potential Variational Inequalities with Amortized Extragradient

- 区域：精读区
- 排名：7
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Benjamin Hudson, Rui Yao, Kenan Zhang, Laurent Charlin, Emma Frejinger
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02714v1) · [PDF](https://arxiv.org/pdf/2612.02714v1)

## TLDR
**TLDR:** The paper proposes **AmortizedEG**, a gradient-descent-based amortized optimization method that trains a model to map problem parameters directly to equilibria for non-potential monotone Lipschitz variational inequalities, with provable convergence and improved accuracy and warm-start performance over existing amortized and self-supervised approaches.

## Abstract
Non-potential variational inequalities (VIs) model equilibria in multi-agent systems where agents pursue heterogeneous objectives, such as energy markets, online auctions, and transportation networks. Designing such systems requires computing equilibria under different parameters, which quickly becomes prohibitively expensive with existing VI solvers. Amortized optimization offers a solution, yet existing approaches struggle on these problems: a rotational component in the VI operator Jacobian means there is no underlying scalar objective (i.e., potential) to descend. We propose AmortizedEG, which uses gradient descent to train a model mapping problem parameters directly to equilibria. Model predictions provably converge to solutions of any fixed set of monotone Lipschitz VIs. In random zero-sum games, a model trained using our method achieves a lower natural residual than the same model trained by gradient descent on the Nikaido-Isoda gap (NashConv) and, using a softmax projection, also a lower gap. In spatial price equilibria, the accuracy of self-supervised amortized optimization degrades as the rotational component of the operator Jacobian strengthens, while our method remains accurate, and using its predictions to warm-start a classical solver is faster than solving from cold.


## 精读解读（中文）
### 一、研究动机
非势变分不等式刻画多智能体系统中智能体目标异质时的均衡，广泛出现在能源市场、在线拍卖和交通网络等场景；设计这类系统需要在不同参数下反复计算均衡，而现有变分不等式求解器计算代价高。摊销优化有望直接学习参数到均衡的映射，但非势问题的算子雅可比含旋转分量，不存在可下降的标量势函数，导致现有摊销方法难以适用。

### 二、技术方案（Method）
AmortizedEG将参数化变分不等式实例作为输入，学习模型g_φ(θ)直接输出均衡候选x；训练时以可微的外推梯度步骤为核心，对预测依次执行基于算子F的前向步和校正步，并用预测与对应外推梯度不动点之间的残差构造损失，通过梯度下降更新模型参数φ。推理时模型直接给出预测，也可将预测作为经典变分不等式求解器的热启动初值。理论分析表明，对任意固定的一组单调Lipschitz变分不等式，模型预测经外推梯度过程可收敛到解。

### 三、结果（Result）
在随机零和博弈中，AmortizedEG训练出的模型自然残差低于用Nikaido-Isola gap（NashConv）梯度下降训练的同一模型，并且在采用softmax投影时也取得更低的gap。在空间价格均衡中，自监督摊销优化的精度会随算子雅可比旋转分量增强而下降，而AmortizedEG仍保持准确；用其预测热启动经典求解器也比冷启动求解更快。

### 四、结论（Conclusion）
AmortizedEG通过外推梯度训练摊销模型，绕过了非势变分不等式缺少标量势函数的障碍，为参数化均衡问题提供了一种可证明收敛且实验上更准确、更易热启动的求解范式。结果表明，在存在旋转分量的多智能体均衡问题中，直接以变分不等式算子结构设计摊销训练目标优于依赖势函数或gap的基线。

### 五、方法论与关键技术细节
关键点包括：问题需满足单调Lipschitz变分不等式假设；核心先验是使用外推梯度而非标量势下降；训练信号来自预测经外推梯度校正后的自然残差或不动点偏差；实验对比Nikaido-Isola gap/NashConv基线和自监督摊销基线，并用自然残差、gap及热启动加速衡量；softmax投影用于处理单纯形约束；局限性在于理论针对固定单调Lipschitz实例集合，实验覆盖随机零和博弈与空间价格均衡，旋转分量强度、步长等超参与参数分布外泛化仍需进一步检验。
