# A Randomized Sketching Framework for Weak-Form PDE Identification from Streaming Data

- 区域：精读区
- 排名：6
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Kyuwon Lee, Alireza Doostan
- 机构：University of Colorado Boulder
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39832v1) · [PDF](https://arxiv.org/pdf/2612.39832v1)

## TLDR
The paper proposes a streaming weak-form SINDy framework that uses separable space–time test functions and a fixed Gaussian sketch to compress each snapshot’s spatially integrated target/library block, enabling memory-efficient PDE identification from high-resolution streaming data with accuracy comparable to offline WSINDy and more reliable term recovery than online WSINDy under limited memory.

## Abstract
Offline weak-form sparse identification of nonlinear dynamics (WSINDy) processes the full dataset in batch. We develop a streaming WSINDy formulation to identify partial differential equations (PDEs) from high-resolution data under memory constraints. Separable space-time test functions enable streaming assembly of the overdetermined linear system by separating spatial integration of incoming snapshots from deferred temporal integration. A snapshot records the field over the spatial grid at one sampling time. Each snapshot yields a block of $K_x$ rows, one per spatial query point. The block contains a target vector for the selected state component and a library matrix with one column per candidate PDE term. We use randomized sketching to reduce storage. A single fixed Gaussian sketch, shared by all snapshots, reduces each block from $K_x$ to $k$ rows. It combines only rows from the same sampling time. We integrate the retained blocks over the full observation interval. Sparse regression estimates PDE coefficients without reconstructing the original snapshots. For fixed $k$, storage per sketched block is independent of spatial resolution. The empirically selected $k$ is the only additional tuning parameter. We derive a sufficient condition on $k$ under which the relative difference between the solutions to the sketched and unsketched full-library least squares sub-problems associated with the sparse regression is bounded with high probability. Empirical tests on four benchmark PDEs show accuracy comparable to offline WSINDy with reduced memory requirements. The method provides more reliable recovery of the correct terms than an online variant of WSINDy under comparable, limited memory budgets.


## 精读解读（中文）
### 一、研究动机
离线弱形式稀疏辨识WSINDy需要批量处理全部高分辨率时空数据，长期流式观测受内存限制难以保留完整快照历史，因此需要一种在有限内存下直接从流式数据辨识PDE的方法。现有在线WSINDy仍保留滑动窗口且每个快照存储随空间分辨率增长，在固定内存预算下可保留的样本更少，故需要在压缩历史的同时保持物理坐标下候选PDE项的辨识能力。

### 二、技术方案（Method）
该方法对每个到达的空间快照先用可分离时空测试函数做空间积分，将所选状态分量的目标向量与每个候选PDE项组成的库矩阵块从Kx行压缩为k行；具体使用所有快照共享的固定高斯草图，且草图只混合同一采样时刻的空间查询行，从而在丢弃原始快照前保留后续时间积分所需信息。随后对所有保留下来的草图块在完整观测区间上做延迟时间积分，其中时间导数作用在时间测试函数上，得到压缩后的过定线性系统，并用改进的顺序阈值最小二乘MSTLS直接从该系统估计原始候选PDE项的稀疏系数，无需重构原始场数据。

### 三、结果（Result）
在四个基准PDE上的实验表明，所提流式草图WSINDy在显著降低存储需求的同时取得与离线WSINDy相当的辨识精度；在可比且有限的内存预算下，它比在线WSINDy变体更可靠地恢复正确候选项。文中还通过对Euler–Bernoulli梁比较草图与未草图MSTLS系数向量，考察了空间分辨率、噪声水平和库大小对所需草图维数k的影响。

### 四、结论（Conclusion）
可分离测试函数与共享高斯草图使WSINDy能够以逐快照方式组装并压缩回归系统，且草图维数k是经验选择的主要新增调参量；对于固定k，存储不再显式依赖空间分辨率，从而适合内存受限的高分辨率流式PDE辨识。但该方法目前对所有时刻做一次全局回归，不更新系数，因此不能跟踪时变系数；与POD流式压缩相比也未利用空间低秩假设，长期流式存储仍随采样时刻数线性增长。

### 五、方法论与关键技术细节
关键实现是将同一固定高斯草图作用于每个采样时刻空间积分后的目标块和库块，这等价于对离线WSINDy系统施加重复块对角草图；每目标方程每采样时刻的草图存储为k(Nlib+1)个元素，当前快照处理时仍需临时保存全分辨率数据，长流式场景可进一步用顺序QR降低时间维存储。理论分析针对稀疏回归关联的全库最小二乘子问题，给出了在给定容差下草图解与未草图解相对差异以高概率有界所需的k的充分条件，该条件不显式依赖空间分辨率；但由于阈值化可能改变保留项，该界不保证最终MSTLS估计。实验中的k需经验选取，且该框架不保证时变系数跟踪，也未对空间数据作低秩假设。
