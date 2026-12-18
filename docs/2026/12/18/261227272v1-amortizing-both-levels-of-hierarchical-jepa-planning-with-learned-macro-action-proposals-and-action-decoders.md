# Amortizing Both Levels of Hierarchical JEPA Planning with Learned Macro-Action Proposals and Action Decoders

- 区域：精读区
- 排名：10
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Junjie Li, Jiong Lou, Jie Li
- 机构：Shanghai Jiao Tong University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27272v1) · [PDF](https://arxiv.org/pdf/2612.27272v1)

## TLDR
This paper amortizes both planning levels of a frozen two-level H-JEPA world model using offline-trained residual MLP proposal and action-decoder networks that replace slow nested gradient-based MPC, yielding substantially faster inference and higher closed-loop success.

## Abstract
Two-level H-JEPA (Zhang et al., 2026) learns a separate latent space per level and pla ns via top-down gradient-based MPC. However, iterative gradient search at both levels is slow (25 s/task on an H200 GPU for Push-T s42, 68% in level-2 search) and can explo it world-model errors. To our knowledge (literature checked Oct 2026), prior hierarchi cal amortization replaces only upper-level subgoal generation on shared-latent models while keeping low-level gradient search, and neither a low-level action decoder nor du al-level amortization has been tested on H-JEPA. We amortize both levels of a frozen t wo-level H-JEPA model with two residual MLPs trained offline on the training split wit hout environment interaction: (1) an upper proposal network (~10.1 M parameters) mappi ng start/goal level-2 latents and horizon to 32 macro-action plans, scored with a shif ted warm-start plan by the planner's exact level-2 cost (0 gradient steps); and (2) a lower action decoder (~9.5 M parameters) mapping level-1/2 latents, subgoal, and macro -action to 16 primitive-action plans scored by the exact level-1 cost. Both are traine d via relaxed winner-take-all on the planner's costs plus imitation in 1.1-2.5 h/model on one H200 GPU including cache build. PRELIMINARY RESULTS (6 of 12 retrained models e valuated in closed loop; preregistered analysis in v2): Over 300 paired official episo des (Push-T, FourRoom, Cube, AntMaze), Proposal+Decoder reaches 73.0% pooled success v s. 52.7% for the released gradient planner (+20.3 pp, 95% CI [+13.6, +26.7]) and 56.7% for Decoder (+16.3 pp [+9.7, +22.7]). On 400 extra Push-T tasks (seeds 42, 43), ours r eaches 54.8% vs. 41.8% (+13.0 pp [+7.0, +18.9]), running 17.7x, 16.3x, 15.1x, and 2.9x faster on Push-T, FourRoom, AntMaze, and Cube.


## 精读解读（中文）
### 一、研究动机
两级H-JEPA在每一级使用独立潜空间并通过自上而下的梯度MPC规划，但两级迭代搜索非常慢，例如Push-T s42在单张H200上约25秒/任务且68%耗时来自二级搜索，同时无约束梯度优化容易利用冻结世界模型的近似误差。现有分层摊销工作通常只在共享潜空间模型上替换上层子目标生成，仍保留下层梯度搜索，尚未在H-JEPA上验证低层动作解码器或双级摊销。因此本文要同时摊销两级规划，在冻结世界模型上实现更快且更贴近训练分布的规划。

### 二、技术方案（Method）
在冻结的两级H-JEPA上训练两个多输出残差MLP，完全离线使用世界模型训练集且不与环境交互。上层宏动作提议网络约10.1M参数，以LayerNorm归一化的当前z2、目标z2、二者差值和当前horizon的one-hot为输入，经4块pre-LayerNorm残差MLP和sigmoid裁剪输出32个宏动作序列；推理时再并入上一时刻获胜宏序列平移一位的热启动候选，用规划器精确的level-2代价单次前向评分并零梯度选优。下层动作解码器约9.5M参数，以归一化的z1、z2、上层子目标、子目标减z2及先验归一化宏动作为输入，输出16个原始动作序列（Push-T中2个动作块共10个原始步），同样用规划器精确的level-1代价单次前向评分；仅h=1时保留10步梯度下降。两网络均训练30,000步AdamW，损失为规划器rollout代价上的松弛winner-take-all（0.95×最小+0.05×均值）加min-over-heads模仿正则（二级在专家节奏样本上权重0.05，一级权重1.0），并通过替换部分训练宏动作提升下层对任意上层提议的泛化。

### 三、结果（Result）
在6个已完成闭环评估的重新训练模型、300个配对官方episode上，Proposal+Decoder合并成功率为73.0%，显著高于发布梯度规划器的52.7%（+20.3个百分点，95% CI [+13.6,+26.7]）和仅Decoder的56.7%（+16.3个百分点，CI [+9.7,+22.7]）。额外400个Push-T任务（seeds 42、43）上达到54.8%对41.8%（+13.0个百分点，CI [+7.0,+18.9]）。推理加速在Push-T、FourRoom、AntMaze和Cube上分别为17.7×、16.3×、15.1×和2.9×。

### 四、结论（Conclusion）
结果表明，对冻结两级H-JEPA同时进行上层宏动作提议摊销和下层原始动作解码摊销是可行的，可在不与环境交互的情况下显著提高闭环成功率并大幅降低规划延迟，同时避免迭代梯度搜索对世界模型误差的利用。但当前v1仅为初步结果，仅覆盖12个重训模型中的6个，结论仍需完整模型与预注册分析确认。

### 五、方法论与关键技术细节
关键实现细节包括：两个网络均为4块pre-LayerNorm残差MLP，上层约10.1M、下层约9.5M参数；上层32个候选加1个平移热启动，下层16个候选，均以规划器完全一致的代价函数单次前向选出，避免梯度迭代；训练不依赖环境交互，使用规划器rollout代价的松弛WTA目标并结合数据集动作的多头最小模仿损失；训练约1.1–2.5小时/模型（含缓存构建，单张H200）。局限性是v1只评估6/12模型（Push-T seeds 42、43，FourRoom seed 42，Cube seed 42，AntMaze seeds 42、43），主要结果为描述性配对比较，额外Push-T验证仅限两个种子，Cube因任务较短加速较小，且方法依赖冻结世界模型及其代价函数的准确性。
