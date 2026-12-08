# Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening

- 区域：精读区
- 排名：6
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Seong Jong Yoo, Vaishnavi S Patil, Joseph JaJa, Yiannis Aloimonos, Cornelia Fermüller
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06453v1) · [PDF](https://arxiv.org/pdf/2612.06453v1)

## TLDR
Variance Path Diffusion (VPD) treats noise variance as a free random variable via a Gamma process pinned to a nominal schedule, enabling a single sampling-time parameter to control per-region and temporal noise allocation for inpainting, editing, and motion in-betweening, achieving state-of-the-art results.

## Abstract
Diffusion models corrupt each coordinate on a single, predefined noise schedule, yet most conditional tasks, such as inpainting, local editing, and motion in-betweening, require noise levels that differ across space and time. Existing methods specify such region-wise schedules separately for each task. We study the problem by treating the variance as a random variable. Variance Path Diffusion (VPD) models the cumulative noise as a Gamma process pinned in expectation to a nominal schedule, making variance allocation a free design variable. We show that under a shared rate, a well-behaved low-noise regime forces the path to be nearly deterministic, and repair it with a Time-Varying-Rate (TVR) construction based on Beta thinning, which restores admissible VPD properties while leaving the marginals intact, and show that the randomness of the path is bounded and empirically does not affect quality. What remains is structure. A single allocation parameter $γ$, applied at sampling time to one model trained once, spans unconditional generation, editing, and inpainting. VPD covers temporal allocation for motion. VPD achieves the lowest or tied all-joint keyframe error on HumanML3D in-betweening, and sets a new state of the art for inpainting on FFHQ, LSUN Bedroom, and ImageNet.


## 精读解读（中文）
### 一、研究动机
扩散模型通常对每个坐标使用同一条预定义噪声调度，但修复、局部编辑和运动补间等条件任务实际需要在空间与时间上分配不同噪声强度。现有方法往往为每个任务单独设计区域级调度，缺乏统一且可解释的方差分配框架。

### 二、技术方案（Method）
VPD将累积噪声方差视为随机变量，用Gamma过程建模，并把其在期望上约束到名义调度，使方差分配成为自由设计变量。针对共享速率下低噪声区制导致路径近乎确定的问题，作者提出基于Beta thinning的时变速率（TVR）构造，在保持边际分布不变的同时恢复VPD所需性质。训练一次模型后，在采样时用单一分配参数γ施加区域或时间方差路径，从而统一覆盖无条件生成、编辑、修复以及运动补间。

### 三、结果（Result）
在HumanML3D运动补间任务上，VPD取得最低或并列最低的全关节关键帧误差；在FFHQ、LSUN Bedroom和ImageNet修复任务上取得新的最先进结果。实验还表明，路径随机性有界，且经验上不影响生成质量，而单一模型通过采样时调节γ即可覆盖多类条件任务。

### 四、结论（Conclusion）
VPD把区域/时间噪声调度从任务特定的手工设计转化为可统一的方差分配问题，证明只需训练一次扩散模型并在采样时控制γ，即可同时支持生成、编辑、修复和运动补间。该框架为条件扩散任务提供了更通用、更简洁的调度接口，并在多个修复与运动补间基准上优于或匹配现有方法。

### 五、方法论与关键技术细节
关键实现包括：以Gamma过程表示累积噪声、将期望钉在名义调度上、用Beta thinning构造TVR以解决共享速率下低噪声区制近乎确定的问题，并保持各时刻边际分布不变；分配参数γ在采样时施加，训练阶段无需为每个任务单独改调度。数据覆盖FFHQ、LSUN Bedroom、ImageNet和HumanML3D；方法的核心是前向方差路径的重参数化与采样控制，具体网络和标准扩散损失沿用基线。局限在于理论性质依赖共享速率与TVR修正，且单一γ的空间/时间分配表达力仍受结构参数化约束，路径随机性虽经验上无质量影响但需依赖有界性分析。
