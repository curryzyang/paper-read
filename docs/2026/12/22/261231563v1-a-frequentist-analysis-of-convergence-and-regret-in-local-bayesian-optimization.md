# A Frequentist Analysis of Convergence and Regret in Local Bayesian Optimization

- 区域：精读区
- 排名：9
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Alexander von Rohr, Claire Vernade, Christian Fiedler
- 机构：Munich Center for Machine Learning, Technical University of Munich, University of Technology Nuremberg
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31563v1) · [PDF](https://arxiv.org/pdf/2612.31563v1)

## TLDR
This paper provides a frequentist analysis of gradient-information Bayesian optimization that quantifies the batch-size tradeoff between gradient accuracy and descent steps and derives high-probability convergence and local regret guarantees of \(\widetilde{\mathcal O}(T^{-1/2})\) for sufficiently smooth Matérn kernels and \(\widetilde{\mathcal O}(T^{-1})\) for squared-exponential kernels after \(T\) evaluations.

## Abstract
Local Bayesian optimization aims to improve an existing design with few noisy function evaluations. Gradient-information Bayesian optimization (GIBO) uses Bayesian experimental design to estimate the gradient at each of its iterates. Larger batches can improve gradient accuracy but leave fewer descent steps within a fixed budget. We develop a frequentist analysis of this tradeoff for a fixed objective in a reproducing kernel Hilbert space under conditionally sub-Gaussian observation noise. We establish time-uniform confidence bounds for Gaussian process gradient estimates and derive sharper kernel-specific bounds on posterior gradient uncertainty. These yield high-probability guarantees for convergence to stationarity. Under local gradient dominance, we derive bounds on last-iterate local simple regret and introduce cumulative recommendation regret. After $T$ function evaluations, both last-iterate and average recommendation regret are $\widetilde{\mathcal O}(T^{-1/2})$ for sufficiently smooth Matérn kernels. For the squared-exponential kernel in fixed dimension, both are $\widetilde{\mathcal O}(T^{-1})$.


## 精读解读（中文）
### 一、研究动机
局部贝叶斯优化旨在用少量带噪函数评估改进已有设计，而梯度信息贝叶斯优化（GIBO）通过贝叶斯实验设计在每个迭代点估计梯度。较大的批处理可提升梯度估计精度，但在固定评估预算下会减少下降步数；现有研究缺乏在频率学框架下对该权衡及评估预算依赖的收敛与遗憾保证。

### 二、技术方案（Method）
论文针对紧致域上属于再生核希尔伯特空间（RKHS）的固定目标函数，在条件次高斯观测噪声下分析 GIBO。算法用高斯过程代理计算核岭后验均值与梯度后验协方差，以最小化后验梯度宽度（梯度协方差迹的平方根）的 GI 采集函数选择每个批次的查询点，再用后验梯度均值沿负梯度方向更新迭代点。分析上建立对自适应采样轨迹一致有效的时间一致 GP 梯度置信界，并导出 Matérn 与平方指数核的核特定后验梯度不确定性界，进而给出收敛到平稳点的高概率保证；在局部梯度支配假设下推导末次迭代局部简单遗憾和累计推荐遗憾，并设计批次大小调度。

### 三、结果（Result）
在 T 次函数评估后，对足够光滑的 Matérn 核，末次迭代局部简单遗憾与平均推荐遗憾均达到 O(T^{-1/2}) 的忽略对数因子量级；对固定维数下的平方指数核，两者均达到 O(T^{-1}) 的忽略对数因子量级。平方指数核下存在批次调度使末次迭代遗憾为 O(T^{-1})、累计推荐遗憾为多对数级。所推导的梯度误差界还揭示了批次大小对收敛率的影响，并在足够光滑核上改进了标准两点构造的批次大小指数。

### 四、结论（Conclusion）
该工作为 GIBO 提供了频率学收敛与遗憾分析，明确量化了梯度估计精度与下降步数之间的批处理权衡，并表明保证率由核光滑性和维数决定。结果说明在合理批次调度与光滑性、局部梯度支配等假设下，GIBO 能高概率收敛到平稳点并持续给出有质量的局部推荐。

### 五、方法论与关键技术细节
关键假设包括目标函数在可分离 RKHS 中且范数有界、核平稳正定且混合导数连续、目标梯度 L-平滑、噪声条件零均值且 R-次高斯；GP 的名义噪声方差 λ 仅作正则化，不必等于 R^2。后验梯度宽度定义为梯度后验协方差迹的平方根，其平方与 GI-trace 采集函数同极小值；梯度置信界需在自适应查询点与迭代点上时间一致。遗憾分析需局部梯度支配，平方指数核的 O(T^{-1}) 率要求固定维数，且所有率均含对数因子和常数并依赖核光滑性；结论是局部优化而非全局最优保证，并受迭代点留在域内的步长条件等约束。
