# What Clean Demonstrations Cannot Teach: Identifiability, Variance, and Contact Stability in Source-Only Bimanual Manipulation

- 区域：精读区
- 排名：5
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Shaokai Wu, Yong Deng, Zeyu Huang, Yubo Dong, Yue Ding, He Zhang, Hongtao Lu
- 机构：Tencent Robotics X, Shanghai Jiao Tong University, Futian Laboratory
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47340v1) · [PDF](https://arxiv.org/pdf/2612.47340v1)

## TLDR
This paper introduces HY-VLA-Geo, a source-only bimanual flow and control framework that overcomes clean-demonstration failure modes in VLA policies through metric 3D losses, stereo support-height transport, multi-view trajectory distillation, shared-noise cross-chunk alignment, and pre-contact horizon switching, raising RoboTwin 2.0 Clean2Random success from 66.40% to 79.08%.

## Abstract
Vision-language-action (VLA) flow policies trained solely on clean white-table demonstrations degrade sharply under unseen textures, coupled lighting, 3D clutter, and shifted support heights. Adapting a chunked flow policy from clean data alone leaves four failure modes unresolved: constant source height and white tabletops yield zero height-sensitivity gradient or local stereo disparity information; regressing altered views onto uncoupled action targets collapses conditional action variance; independent Gaussian draws across overlapping chunks create seam discrepancies while standardized 6D rotation coordinates penalize redundant Gram-Schmidt directions; and persistent tracking bias contributes quadratically to pre-contact error covariance. We present HY-VLA-Geo, a source-only bimanual flow and control framework that keeps the VLM architecture unchanged. HY-VLA-Geo combines training-only metric 3D losses with minimum-perturbation stereo support-height transport, 10-step Euler trajectory distillation across tabletop appearance and verified 3D clutter, shared-noise cross-chunk alignment, and event-triggered pre-contact horizon switching. On the 50-task RoboTwin 2.0 Clean2Random benchmark (2,500 shared target states, no target-domain demonstrations), HY-VLA-Geo raises success from 66.40% for our aligned baseline (60.40% unaligned) to 79.08% (+12.68 pp, cluster 95% CI [+9.44, +16.24] pp, improving 42/50 tasks). Evaluated with a physical $\mathrm{SE}(3)$ tool-sphere pose metric and shared-state pre-contact replays, the sampled trajectory draw accounts for 43.1% of outcome variance across all 300 states and 73.6% on history-matched forks.


## 精读解读（中文）
### 一、研究动机
仅用干净白桌示范训练的视觉-语言-动作流策略，在未见纹理、耦合光照、3D 杂物和支撑高度偏移下会显著退化；清洁数据还导致高度灵敏度无梯度、立体视差信息缺失、条件动作方差塌缩、跨块接缝不一致及接触前漂移等四类失效模式，因此需要在不引入目标域示教且不改动 VLM 架构的前提下实现源域泛化的双臂操作。

### 二、技术方案（Method）
HY-VLA-Geo 以 4.53B 的 2D 预训练分块流 VLA 为骨干，输入四路 RGB、语言指令和 16 维本体状态并输出 20 维双臂动作块；训练阶段加入仅在训练时使用的度量 3D 损失、Layer-16 对数深度辅助头和竖直等变性损失，并用冻结的干净教师对桌面反射与可见性验证的 3D 杂物增强视图进行 10 步 Euler 多视角反事实轨迹蒸馏，同时采用保持边缘分布且共享噪声的跨块 SO(3) 对齐；推理阶段移除辅助头，通过滤波极线 ZNCC 估计支撑高度差、交叉注意力接触池化预测接触高度，并执行最小扰动支撑平面传输，随后以事件触发式预接触滚动时域控制按接触前事件在 L=30 与 L=10 执行/重规划之间切换。

### 三、结果（Result）
在 RoboTwin 2.0 Clean2Random 的 50 个任务和 2500 个共享目标状态上，无目标域示教时 HY-VLA-Geo 将成功率从对齐基线的 66.40%（未对齐基线 60.40%）提升到 79.08%，绝对提升 12.68 个百分点，聚类 95% 置信区间为 [+9.44,+16.24] 个百分点，并在 42/50 个任务上改进；用物理 SE(3) 工具球位姿指标和共享状态预接触重放评估时，采样轨迹抽取在全部 300 个状态上解释 43.1% 的结果方差，在历史匹配分叉上达到 73.6%。

### 四、结论（Conclusion）
结果表明，清洁示范缺失的是可辨识性、条件方差保持、跨块一致性与接触前闭环稳定性，而非单纯视觉先验；通过训练期几何约束、反事实轨迹蒸馏、共享噪声对齐和事件触发短时域重规划，可在保持 VLM 架构和源域数据不变的情况下显著改善 Clean2Random 迁移，并说明轨迹随机性仍是结果方差的重要来源。

### 五、方法论与关键技术细节
实验使用每任务 50 条、共 2500 条清洁白桌示范，源桌高固定为 H0=0.740 m、无杂物，目标域包含未见纹理与光照、最多 13 个 3D 干扰物及 Δz∈[-3,0] cm 的高度偏移；方法采用工具球 6 点 SE(3) 度量与 proper Energy Score，训练期辅助深度头在推理时移除，SPT 的支撑高度估计耗时小于 5 ms，PE-RHC 的额外步数约为 1.008 倍；CCCA 通过块级 SO(3) 共享噪声保持 N(0,I) 边缘分布且不需额外学生前向，局限性在于评估为无目标域示教的仿真基准，且历史匹配分叉上 73.6% 的高方差表明最终性能仍强烈受采样轨迹抽取影响。
