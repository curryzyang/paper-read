# Landau theory of regularized neural networks: critical exponents and initialization

- 区域：精读区
- 排名：7
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Joydeep Chakravarty, Diksha Jain, Ioanna Kourkoulou, Alexander Maloney
- 机构：Syracuse University, University of Cambridge, McGill University, Harvard University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27377v1) · [PDF](https://arxiv.org/pdf/2612.27377v1)

## TLDR
This paper applies Landau theory and mean-field analysis to show that regularization-induced transitions of trained neural network weights are classified by the regularizer degree relative to network depth—becoming continuous when they match—yielding experimentally confirmed critical exponents and a novel mean-field weight initialization that can improve and accelerate training.

## Abstract
The weights of a trained neural network can go from non-zero values to zero as the strength of the regularization is varied beyond a critical threshold. This phase transition can be classified using Landau theory, with the order of the phase transition depending on the degree of the regularizer relative to the network depth. Continuous phase transitions occur when the degree of the regularizer equals depth, and related scaling exponents can be derived using mean-field theory and confirmed experimentally. This mean-field theory provides a novel approach to weight initialization, in some cases leading to faster and more effective training.


## 精读解读（中文）
### 一、研究动机
神经网络训练中正则化强度变化时，最优权重会从非零变为零，形成类似物理相变的临界现象；已有工作在深层线性网络中发现连续相变与不连续相变并存，但缺少统一解释深度依赖性的理论框架。本文旨在用 Landau 理论分类这类相变的阶数与临界指数，并进一步把平均场解用于权重初始化以改善训练。

### 二、技术方案（Method）
考虑以 MSE 加 q 次幂 Frobenius 正则项 Σ_ℓ||W_ℓ||_F^q（q>0，L2 权重衰减对应 q=2）训练 K 层网络，以训练权重整体尺度 b 为序参量；利用深度线性网络将端到端权重 v 的乘积结构与诱导正则 Kγ||v||^{q/K} 约化为关于 b 的有效 Landau 势，按正则次数 q 与深度 K 的关系分类相变，并由均场/齐次性假设导出临界指数及其标度关系。对非线性网络（ReLU 等齐次激活、tanh 等奇函数激活）沿用同一分类论证；数值上跨不同深度、宽度、激活与数据集测量临界指数进行验证，并在加州房价回归上比较均场解直接求解与梯度训练，以及均场尺度初始化与 He、Xavier、正交、LSUV、GradInit 等在扫描学习率与正则强度下的表现。

### 三、结果（Result）
分类结果为：q<K 时在有限 γ 处出现一阶（权重跳变为零）相变，q=K 时出现连续相变，q>K 时不存在到零权重网络的有限相变；因此在任意深度选取 q=K 即可恢复连续相变，这解释了 L2 权重衰减下一隐藏层连续、更多隐藏层不连续的既有结果。连续相变附近最小化损失呈四次 Landau 形式 L=L0−Kt b²+A_e b⁴（t=γc−γ），数值测得的临界指数在各深度、宽度、激活与数据集设置下均与均场预测一致。线性网络 q=K 时均场解可直接由训练数据经验矩解标量方程得到，测试 MSE 与迭代训练相当或更好而计算代价降低两个数量级以上；ReLU 网络中均场尺度初始化在小学习率下平均最终测试 MSE 低于最佳常规初始化，即使最终不占优也在训练早期给出更低测试误差。

### 四、结论（Conclusion）
正则化神经网络的权重消失现象可用 Landau 相变理论统一刻画，相变阶数与临界指数由正则次数与网络深度的相对大小决定，且采用与深度匹配的 q 次正则可在任意深度获得连续相变。均场解既可对线性模型给出免迭代的直接求解，又能为非线性模型提供理论驱动的初始化尺度，在小学习率等设置下带来更快、更有效的训练，说明统计物理图像具有实际工程价值。

### 五、方法论与关键技术细节
目标函数为 L_γ(W)=E[(f_W(x)−y)²]+γΣ_ℓ||W_ℓ||_F^q，网络共 K 个可训练矩阵（D 个隐藏层时 K=D+1），序参量 b 取训练权重尺度，γ 类比温度、最小训练损失类比自由能；连续相变处有效势由 L0−Kt b²+A_e b⁴ 主导，系数 L0、A_e 依赖输入数据，临界指数关系仅由齐次性假设推出，适用于任意稳定幂次而非仅四次型。与桥回归（bridge regression）对应：端到端范数上的诱导惩罚为 Kγ||v||^{q/K}，故 q/K<1、=1（lasso）、>1 分别对应跳变、连续归零与永不归零三种情形。实现上线性网络仅需训练数据经验矩解标量方程；ReLU 网络均场只确定初始尺度而不确定最优权重方向，需再用 SGD 训练，比较基线含 He、Xavier、orthogonal、LSUV、GradInit，实验采用加州房价回归的标准训练/测试划分并扫描学习率与正则强度；加入 dropout 或改动架构细节不改变分类，而 tanh 平滑奇激活在深层可出现连续局部相变但其临界指数未必与四次 Landau 型一致，是其理论适用范围的局限。
