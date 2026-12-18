# LeShell: Planning on the Gaussian Shell of LeWorldModel

- 区域：精读区
- 排名：9
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Kai Lv, Heng Fan, Xingping Dong
- 机构：University of North Texas, Wuhan University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27309v1) · [PDF](https://arxiv.org/pdf/2612.27309v1)

## TLDR
LeShell is an offline latent planner for frozen single-step LeWorldModel that exploits goal-directed temporal progress still recoverable on the saturated Gaussian-shell embedding plateau, combining goal-conditioned Gaussian-mixture action-proposal beam search with progress-aware guidance to achieve 14.6–38.3 percentage-point higher closed-loop success and a 49.3× planning speedup over LeWM+CEM without world-model retraining, rewards, or online interaction.

## Abstract
LeWorldModel (LeWM) uses SIGReg to regularize visual embeddings toward a standard isotropic Gaussian, stabilizing latent dynamics. In high dimensions, embeddings concentrate on a thin Gaussian shell of radius $\sqrt{d_z}$. Distant states are nearly orthogonal, so ambient $\ell_2$ distances plateau near $\sqrt{2d_z}$ and static angular distances saturate. We find that temporal progress remains recoverable from frozen embeddings even on this plateau. Building on this finding, we introduce LeShell, an offline latent planner for frozen single-step LeWM that requires no world-model retraining, rewards, or online interaction. LeShell leverages the goal-directed information retained in frozen embeddings to learn both action proposals and progress estimates from the same offline trajectories. Action-Proposal Beam Search uses a goal-conditioned Gaussian mixture $π_θ$ to expand candidate trajectories in groups under a fixed budget. Progress-Aware Guidance uses a remaining-step estimator $V_φ$ for far-field pruning and ambient $\ell_2$ distance for terminal alignment. Across all four LeWM benchmarks, LeShell improves mean closed-loop success over LeWM + CEM by 14.6-38.3 percentage points and achieves a $49.3\times$ planning speedup (7.0 ms). As goal offsets increase, LeShell maintains high success rates and widens its lead over recent learned planners.


## 精读解读（中文）
### 一、研究动机
LeWorldModel 通过 SIGReg 将视觉嵌入正则到标准各向同性高斯，但高维高斯测度集中使状态落在半径约 sqrt(d_z) 的薄壳上；远离目标的状态近似正交，环境 l2 距离在 sqrt(2d_z) 附近平台化，余弦等静态角度距离也饱和。论文发现即使在该平台区，冻结 LeWM 嵌入仍保留可恢复的时间进度信息，因此需要一种不重训世界模型、不依赖奖励或在线交互的离线潜空间规划方法。

### 二、技术方案（Method）
LeShell 面向冻结的单步 LeWM，仅利用离线轨迹构造 hindsight 状态—目标对：已执行动作监督一个以当前与目标嵌入为条件的高斯混合动作提议 πθ（M 个分量、一次预测一段原始动作并建模子动作相关性，用维度归一化负对数似然训练），剩余步数监督轻量回归器 Vφ。规划时采用固定预算分组束搜索：从当前潜变量用 πθ 采样候选动作并由冻结 LeWM 预测后继，根部按 Vφ 估计剩余步数选最低的若干后继各建一组，后续深度在组内独立扩展并保留 Vφ 最小者，以固定扩展 schedule 将每轮预测器调用控制在 116 次并保持无分支固定张量形状；进度感知引导在远场用 Vφ 剪枝，当端点进入由独立高斯球冠几何导出的无参数距离阈值邻域时切换为环境 l2 距离做终端对齐。

### 三、结果（Result）
在 TwoRoom、Push-T、Reacher、OGBench-Cube 四个 LeWM 基准上，标准 25 步目标偏移下 LeShell 达到 98.4±1.1% 闭环成功率，每决策仅 116 次预测器调用、平均规划耗时 7.0 ms，相对 LeWM+CEM 实现 49.3 倍加速并将平均成功率提高 14.6–38.3 个百分点。在不重训且保持 25 步规划视野与固定搜索预算下，50 步和 75 步扩展偏移仍分别保持 94.1±0.9% 和 91.8±1.7% 成功率，所有偏移均取得最高平均成功率且领先幅度随目标偏移增大而扩大；75 步偏移下平均比最强基线高 6.1 个百分点，并平均使用最少环境步数。消融显示两个模块在 75 步偏移下分别比 CEM 提升 35.7 和 21.0 个百分点，组合最佳；搜索超参在 30–464 次调用范围内平均成功率波动不超过 2.1 个百分点，而 K=1 约下降 4 个百分点。

### 四、结论（Conclusion）
论文从高斯壳几何说明远场中环境距离与静态角度距离会饱和，但冻结 LeWM 嵌入仍保留了可用于目标导向规划的动作与进度信息。LeShell 通过离线学习目标条件动作提议和时间进度估计，在远场用进度估计指导分组束搜索、在近目标邻域切回环境距离做终端对齐，从而在不修改世界模型、无需奖励和在线交互的条件下同时提升闭环成功率与规划效率，并在更大目标偏移下保持优势。

### 五、方法论与关键技术细节
关键细节包括：训练数据仅来自离线轨迹的 hindsight 状态—目标对，动作提议使用条件高斯混合并预测多步原始动作以保留子动作相关性，进度回归器预测到目标的剩余环境步数；终端切换阈值由独立高斯球冠的保守尾部概率导出，无需任务特定调参；分组束搜索按首个动作分组并独立剪枝，避免过早收敛到单一初始动作，同时固定扩展调度使每轮恰好 116 次预测器调用且保持静态形状；实验使用官方冻结 LeWM 检查点、四个任务、五个随机种子并在 25/50/75 步偏移下测试，扩展偏移不重训；局限是固定 25 步规划视野和每轮原始动作数，难以自适应调整前瞻深度，未来可引入自适应视野或分层子目标选择。
