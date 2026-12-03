# SCOPE: Decoupling Condition Scaffolds from Diffusion Targets for Probabilistic Traffic Imputation

- 区域：精读区
- 排名：3
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Xinjin Li, Tianxin Zhou, Yiliu Xu, Chengge Wen, Ziwei Hong, Junning Ding, Xinzhe Chai, Yu Ma, Jinghan Cao, Yuhang He
- 机构：Northeastern University, Carnegie Mellon University, Ohio State University, Lehigh University, Brown University, Columbia University, University of Southern California, University of Virginia, San Francisco State University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02463v1) · [PDF](https://arxiv.org/pdf/2612.02463v1)

## TLDR
SCOPE is a boundary-scaffolded conditional diffusion model for probabilistic traffic imputation that decouples a fixed bidirectional boundary scaffold from original-signal diffusion and uses S4-based temporal modeling with parallel temporal and sensor attention to improve reconstruction under contiguous sensor outages, achieving lower block-missing error than CSDI on PeMS08.

## Abstract
Probabilistic traffic imputation requires modeling temporal and cross-sensor dependencies under incomplete observations. Contiguous sensor outages reduce local context and complicate the construction of informative conditions for diffusion models. We present SCOPE, a boundary-scaffolded conditional diffusion model that combines an explicit representation of observed boundaries with original-signal generation. A fixed bidirectional scaffold provides a reference for missing entries without requiring a separately trained pre-imputer. The denoiser integrates structured state-space modeling with parallel temporal and sensor attention, and reverse diffusion reconstructs missing values while preserving observations. Experiments on PeMS08 show that SCOPE achieves the lowest error in five of six test metric--pattern combinations, including all three block-missing metrics. Relative to CSDI, block-missing MAE, MSE, and CRPS decrease by 21.61%, 47.59%, and 22.51%, respectively. Removing the scaffold or sensor attention increases block-validation MAE by 10.76% or 42.19%. These results demonstrate the effectiveness of combining explicit boundary conditioning with temporal and cross-sensor dependency modeling for probabilistic traffic reconstruction.


## 精读解读（中文）
### 一、研究动机
概率交通填补需要在不完整观测下同时建模时间与跨传感器依赖，而连续传感器中断会削弱局部上下文，使扩散模型难以获得有信息量的条件，并且条件构造与扩散目标容易混淆。现有插值或预填补条件可能引入额外模型与误差，因此需要把显式边界条件与原始信号生成解耦，以更稳健地重建连续缺失。

### 二、技术方案（Method）
以交通窗口 X 和上下文掩码 M 为输入，用缺失位置最近的前后观测值做双向填充并取均值构造固定边界脚手架 B，缺失位置按双端、单端或训练传感器均值回退，得到仅在缺失处替换的 X_fill，不训练单独预填补器。去噪器将含噪缺失状态与保留观测拼接，经输入投影后由时间 S4、并行时间注意力和传感器注意力提取依赖，再通过门控残差融合预测噪声。采用 DDPM 前向过程仅在缺失位置加噪，反向扩散逐步估计噪声与反向均值，并在每步重插保留观测，在原始信号坐标重建缺失值；采样 K 次得到概率分布，均值用于 MAE/MSE，样本用于 CRPS。

### 三、结果（Result）
在 PeMS08 上，SCOPE 在六种指标与缺失模式组合中的五种取得最低误差，并覆盖全部三种块缺失指标。相较 CSDI，块缺失 MAE、MSE、CRPS 分别下降 21.61%、47.59%、22.51%。消融显示移除脚手架或传感器注意力会使块验证 MAE 分别上升 10.76% 和 42.19%，说明边界条件与跨传感器注意力均为关键组件。

### 四、结论（Conclusion）
SCOPE 通过固定双向边界脚手架提供显式条件、在原始信号坐标进行条件扩散，并联合 S4 时间建模与并行时空注意力，在保留观测一致性的同时实现更准确的确定性与概率交通填补。结果支持将条件脚手架与扩散目标解耦是处理连续缺失的有效设计。

### 五、方法论与关键技术细节
数据为 PeMS08 并按训练统计归一化，评估后逆归一化；脚手架由观测上下文和训练传感器均值构成，复杂度为 O(TN)，在所有扩散步和样本间复用，训练中人工目标在双向搜索前移除。关键实现包括扩散步数 S、反向方差调度、缺失位置高斯初始化、每步观测钳制、K 个样本及 MAE/MSE 用均值、CRPS 用样本。局限在于固定中点脚手架不刻画缺口内部的距离加权轨迹，全传感器窗口缺失依赖均值回退，传感器注意力无结构约束，且扩散采样带来 S×K 的计算开销。
