# Geometry-Aware Randomized Kaczmarz: Fairer Solutions on Non-Uniform Geometries

- 区域：精读区
- 排名：7
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Alejandra Castillo, Jamie Haddock, Iryna Hartsock, Lara Kassab, Deanna Needell, Alexander Sietsema
- 机构：Pomona College, California State University Fullerton, Harvey Mudd College, University of California, Los Angeles, H. Lee Moffitt Cancer Center & Research Institute
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45591v1) · [PDF](https://arxiv.org/pdf/2612.45591v1)

## TLDR
Geo-RK is a geometry-aware randomized Kaczmarz variant that uses k-nearest-neighbor local density estimates and residual-scaled softmax row sampling to balance residuals across sparse and dense regions, improving fairness across population groups with only a modest increase in total error.

## Abstract
We propose Geometry-Aware Randomized Kaczmarz (Geo-RK), a variant of randomized Kaczmarz designed for inconsistent linear systems in which the rows of the coefficient matrix (i.e., observations) arise from a non-uniformly dense sampling of an underlying geometric domain. Randomized Kaczmarz (RK) converges to within a bounded radius of the least squares solution, while Randomized Extended Kaczmarz (REK) converges to the least squares solution. Since this solution is dominated by the high-density regions of the geometry, it can lead to very large residuals in the sparser regions. Geo-RK estimates a local density for each row using a one-shot k-nearest-neighbor pass, then samples rows with probability proportional to a softmax in the current residual scaled by this local density. A "temperature" parameter allows one to interpolate between a "density-equalized" RK and stochastic gradient descent on the residual infinity-norm (often referred to as a greedy step). We show experimentally that Geo-RK can improve fairness across population groups with only a modest tradeoff in total error.


## 精读解读（中文）
### 一、研究动机
在科学计算与机器学习中，观测行常来自非均匀采样的几何域，最小二乘解会被高密度区域主导，使稀疏或代表性不足子群出现显著更大的残差，单纯最小化平均损失因而可能放大表示差异。作者希望在不预先给定几何、也不依赖组标签的情况下，设计一种几何感知的随机Kaczmarz行采样策略，使不同区域的残差更均衡。

### 二、技术方案（Method）
Geo-RK在标准Kaczmarz投影更新基础上，先对系数矩阵A的每一行做一次性k近邻密度估计，以平均k近邻距离d_i定义局部密度rho_i=1/(epsilon+d_i)。算法定期每T步计算残差快照r_bar=Ax-b，并按softmax形式把当前残差信号与局部密度结合，采样概率正比于(1-alpha) exp(beta|r_bar_i|/||r_bar||_inf)||a_i||^2/rho_i 加上 alpha/m 的均匀混合项。随后对抽中行执行标准Kaczmarz更新x <- x + (b_i-a_i^T x)a_i/||a_i||^2，先用若干步标准RK预热，最后对后半段迭代做尾部平均返回。温度beta控制从密度均衡的RK到残差无穷范数贪心步之间的连续插值，alpha保证每行仍有正采样概率。

### 三、结果（Result）
在由两个高密度云和中间稀疏桥组成的600点合成数据上，50个随机种子显示Geo-RK把区域间最坏残差公平差距从LSQ/RK/REK的约3.33降至1.34，同时RMS残差从约1.86升至2.11，全局无穷范数残差从4.30降至3.33，体现了公平性与总体拟合误差的权衡。在Communities and Crime数据上，较高beta的Geo-RK显著缩小受保护群体间的最坏残差差距，并降低Black、Hispanic和White群体的最坏残差，但Asian群体略有变差；在LSAC数据上，含一个显著离群个体时Geo-RK明显改善公平差距，而移除离群点后各方法差距明显缩小。

### 四、结论（Conclusion）
Geo-RK通过数据驱动的局部密度与残差softmax倾斜采样，为地理或群体分布不均的线性系统提供了一种无需组标签的公平化求解方案，可在有限总体误差代价下降低最坏区域或群体残差差距。其效果高度依赖温度beta，并可能对离群点敏感，因此实际应用需结合预处理与公平性目标谨慎调参；未来工作包括更高效的密度估计、流形图拉普拉斯密度、beta退火策略及收敛率分析。

### 五、方法论与关键技术细节
合成实验m=600、n=3，含两个各250点的高斯云和100点稀疏桥，每个方法运行50个epoch即K=50m次行更新，并取最后一半迭代的尾部平均，Geo-RK默认超参为k=10、beta=2、alpha=0.1、T=m/5；敏感性分析显示beta影响最大，k和alpha有中等且一致的趋势，T/m影响可忽略。Communities and Crime经去除缺失严重行列并按列归一化至[0,1]后含1993个社区和100个特征，按最大归一化种族比例构造受保护群体标签；LSAC经过预处理并专门比较含与不含一个极端离群白人性别个体的情况。一次性kNN密度估计复杂度为O(km log m)，通常被迭代行更新主导；方法不显式定义组标签先验，公平性在合成数据上以区域最坏残差极差衡量，在真实数据上用于评估群体间最坏残差；局限性包括beta需调参、总体RMS拟合有代价、对离群点和无穷范数目标敏感，且论文尚未给出收敛率保证。
