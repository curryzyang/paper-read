# Lego-Diffusion: Compositional Structure-Preserving Generative Operators for Multiphysics PDEs from Sparse Observations

- 区域：精读区
- 排名：4
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Bongseok Kim, Jiahao Zhang, Yueqi Wang, Guang Lin
- 机构：Purdue University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04622v1) · [PDF](https://arxiv.org/pdf/2612.04622v1)

## TLDR
Lego-Diffusion is a plug-and-play, structure-preserving generative framework that trains separate conditional diffusion models for individual physical processes to infer PDE operator blocks from sparse, noisy coefficient measurements and assembles them into multiphysics systems without retraining, enabling accurate and uncertainty-aware predictions.

## Abstract
Predicting the evolution of a physical system is difficult when the material and transport coefficients of the system are available only through sparse and noisy measurements. We propose Lego-Diffusion, which infers and assembles the operator blocks of discretized partial differential equations (PDEs) directly from coefficient measurements. In the offline stage, Lego-Diffusion trains a separate conditional diffusion model for each physical process, including diffusion, advection, reaction, drift, and forcing. Each conditional diffusion model maps sparse, noisy coefficient measurements to the corresponding operator block through a structure-preserving parameterization. The parameterization enforces the symmetry associated with dissipation or conservation. For linear systems, each generated sample then satisfies a discrete energy law under backward Euler or implicit midpoint time integration. In the online stage, the trained diffusion models generate operator blocks conditioned on new coefficient measurements and assemble the generated blocks into multiple systems with different combinations of physical processes, without additional training. As a result, the plug-and-play design enables Lego-Diffusion to analyze a variety of multiphysics systems. In numerical experiments, we compare Lego-Diffusion with DiffusionPDE on six two-dimensional problems, including porous-medium dynamics and forced Navier-Stokes flows. Relative to reference solutions computed with the exact coefficients, the final-time relative L2 errors range from 0.72% to 7.38% for Lego-Diffusion and from 1.60% to 75.90% for DiffusionPDE. On three three-dimensional problems, the corresponding ranges are 3.48% to 7.24% and 9.47% to 32.97%, respectively. Additionally, we derive an a priori error bound in terms of the predicted operator blocks for exemplary linear PDEs.


## 精读解读（中文）
### 一、研究动机
当材料与输运系数只能通过稀疏、含噪测量获得时，预测多物理PDE系统的演化很困难；传统数值方法需完整系数场，PINN和算子学习通常需逐问题优化或成对解轨迹并需重训练，且难以保持耗散、守恒等物理结构。Lego-Diffusion旨在从稀疏观测中推断可复用的PDE离散算子块，并在线组装成不同物理过程组合的多物理系统，同时提供结构保持与不确定性量化。

### 二、技术方案（Method）
方法在Galerkin离散下把PDE写成若干物理机制算子块之和，离线阶段对扩散、对流、反应、漂移和强迫等每个过程分别训练一个条件扩散模型，将稀疏含噪系数测量映射到对应算子块；训练样本为系数场观测与同一系数场的精确算子块配对，不需要解轨迹。生成时采用结构保持参数化：耗散算子块约束为对称正定矩阵，保守算子块约束为反对称矩阵，其余块不加约束；在线阶段用训练好的生成器从新观测采样各算子块，由于所有块共享同一质量矩阵，可直接组装成新的多物理系统，并用后向欧拉或隐式中点等标准时间积分从任意初值和强迫项推进，得到解轨迹集合及预测区间。

### 三、结果（Result）
在六个二维问题上，包括多孔介质动力学和带强迫的Navier-Stokes流，Lego-Diffusion相对精确系数参考解的最终时刻相对L2误差为0.72%至7.38%，DiffusionPDE为1.60%至75.90%；在三个三维问题上，对应误差范围分别为3.48%至7.24%和9.47%至32.97%。消融与理论分析还表明，结构保持参数化使线性系统在特定时间积分下满足离散能量律，并可给出以预测算子块误差表示的先验误差界。

### 四、结论（Conclusion）
Lego-Diffusion通过生成而非直接回归解场，实现了从稀疏含噪系数观测到可复用算子块的推断，并支持无需额外训练的多物理系统插拔式组装、任意初值/强迫项下的时间推进以及基于集成与共形预测的区间校准。该框架在二维和三维多物理PDE基准上显著优于DiffusionPDE，并兼顾物理结构保持与可解释的误差/能量分析。

### 五、方法论与关键技术细节
关键技术点包括按物理过程分别训练条件EDM，使用EDM噪声扰动损失、预条件网络和Heun二阶采样；训练只需要稀疏含噪系数观测与精确算子块配对，不需要解轨迹。结构先验通过SPD或反对称参数化注入，公共Galerkin试探空间与质量矩阵保证块可组装，split conformal prediction用于校准预测区间。局限在于训练仍需精确算子块标签，稀疏观测下系数场可辨识性、周期域与固定Galerkin离散设定会影响适用性，理论误差界主要针对示例性线性PDE。
