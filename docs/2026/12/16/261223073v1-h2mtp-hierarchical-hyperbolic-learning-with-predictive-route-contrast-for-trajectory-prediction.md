# H2MTP: Hierarchical Hyperbolic Learning with Predictive Route Contrast for Trajectory Prediction

- 区域：精读区
- 排名：1
- 匹配度：5.3/10
- 来源：arxiv
- 作者：Jiayang Wu, Yonghao Wu, Wensheng Gan, Philip S. Yu
- 机构：Jinan University, South China Normal University, University of Illinois Chicago, Westlake University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23073v1) · [PDF](https://arxiv.org/pdf/2612.23073v1)

## TLDR
TLDR: H2MTP is a dual-geometry trajectory prediction framework that keeps continuous motion and road topology in Euclidean space while embedding nested multi-scale spatial grids in hyperbolic space, using gated parent-to-child scale transmission and training-only predictive route contrast to improve prediction under sparse observations and ambiguous branching routes.

## Abstract
Predicting future trajectories from GPS traces underpins intelligent routing, fleet dispatch, and traffic control. Real-world urban mobility observations, however, are highly unevenly distributed in space: major arterials are densely sampled, whereas residential streets and infrequent turns have few observations. Single-resolution encoders face a granularity tradeoff: fine grids capture street-level detail but yield unreliable estimates under sparsity, while coarse grids stabilize estimation at the cost of obscuring local route distinctions. Existing multi-scale methods process resolutions in parallel or merge them via flat concatenation, overlooking strict parent-child containment among regional, neighborhood, and local grids and struggling to separate trajectories that share a corridor before diverging. We propose Hierarchical Hyperbolic Learning for Multi-Scale Trajectory Prediction (H2MTP), a dual-geometry framework aligning each modality with its native manifold. Continuous kinematics and road topology stay in Euclidean space, while nested three-scale grids are embedded in a Poincare ball ($κ=-1$) whose exponential volume growth accommodates hierarchical branching. Hierarchical Scale Transmission (HST) cascades dense parent states downward via learned gates to reinforce sparse local cells without erasing local dynamics, while training-only Hyperbolic Multi-Scale Predictive Contrast (HMPC) aligns observed states with recorded continuations and repels feasible Dijkstra route alternatives across all three scales with zero inference overhead. Across six real-world datasets, H2MTP ranks first on 23 of 24 prediction metrics (reducing MAE by up to 21.9%) and all 12 masked recovery metrics, with the largest gains under sparse observations and winding routes. Code is available at https://github.com/csjywu1/H2MTP.


## 精读解读（中文）
### 一、研究动机
真实城市GPS轨迹在空间上高度不均匀，主干道采样密集而支路和低频转向观测稀疏，单一分辨率编码器因此面临粒度权衡：细网格保留街道细节但在稀疏条件下估计不可靠，粗网格稳定却模糊局部路径差异。现有方法并行处理多尺度或以扁平拼接融合，忽视了区域—邻域—局部网格之间严格的父子包含关系，难以区分共享走廊后分叉的轨迹。进一步地，嵌套空间包含呈树状指数分支，而欧氏空间难以低失真嵌入这种层级，同时点式回归缺乏对可行竞争路径的排斥信号，导致跨尺度分支歧义。

### 二、技术方案（Method）
H2MTP采用双几何框架：连续运动学量与道路拓扑保留在欧氏空间，由运动—道路骨干编码位移、时间戳和图传播的道路嵌入；嵌套的三尺度区域、邻域、局部网格嵌入曲率κ=-1的Poincare球中以刻画层级分支。层次尺度传输HST按由粗到细顺序编码三尺度网格，并在每个更细层级通过可学习sigmoid门注入对齐的父单元嵌入与父轨迹状态，从而用稠密父尺度上下文增强稀疏局部单元且不抹除局部动态。训练阶段使用双曲多尺度预测对比HMPC，在三个尺度上将观测状态拉向其记录的未来网格序列目标，并推离由Dijkstra算法生成的可行道路约束替代路线；目标编码与替代路线构造均为仅训练使用，推理时仅需观测前缀和道路图，执行前馈计算，复杂度为O(od^2+Hd)，对序列长度线性且无二次注意力或图搜索。

### 三、结果（Result）
在覆盖不同城市、路网拓扑、采样间隔和出行方式的六个真实世界城市轨迹数据集上，H2MTP在24项预测指标中的23项排名第一，平均绝对误差MAE最多降低21.9%，并在全部12项掩码恢复指标上取得最佳结果。增益在稀疏观测和蜿蜒路线上最为显著，验证了层次双曲表示与预测路线对比对稀疏局部单元和跨尺度分支歧义的有效性。

### 四、结论（Conclusion）
H2MTP通过将连续运动学与道路拓扑置于欧氏空间、将嵌套多尺度网格置于双曲空间，实现了数据几何与表示空间的对齐。HST以门控自顶向下传递稠密父尺度信息来稳定稀疏局部表示，HMPC以道路可行替代路线作为难负样本监督三个尺度的分支判别，且不增加推理开销。六个真实数据集的预测与恢复任务结果表明该框架在稀疏和不均匀城市轨迹场景下具有一致且显著的优越性。

### 五、方法论与关键技术细节
关键实现包括：输入为观测轨迹前缀、时间戳、图传播道路嵌入以及区域—邻域—局部三层严格嵌套网格；双曲部分采用κ=-1的Poincare球及原点处指数/对数映射；HMPC使用温度τ和对比损失权重λ_con，总目标结合预测损失L_pred与对比损失L_con；负样本由Dijkstra在道路图上生成，目标编码器P_phi^h和替代路线仅训练时使用。推理复杂度O(od^2+Hd)，线性于序列长度，无二次注意力和图搜索；约束与局限包括依赖地图匹配和可用道路图，对比信号受替代路线生成策略影响，且训练目标编码器与Dijkstra构造会增加训练阶段开销。
