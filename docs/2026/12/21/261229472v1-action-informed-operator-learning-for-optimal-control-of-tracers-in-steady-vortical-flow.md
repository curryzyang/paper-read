# Action-Informed Operator Learning for Optimal Control of Tracers in Steady Vortical Flow

- 区域：精读区
- 排名：1
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Qian Serena Hou, Zecheng Gan
- 机构：The Hong Kong University of Science and Technology, The Hong Kong University of Science and Technology (Guangzhou)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29472v1) · [PDF](https://arxiv.org/pdf/2612.29472v1)

## TLDR
This paper develops an action-informed operator-learning method—using an attention- and random-Fourier-feature-based forward operator plus a forward–reverse hybrid refinement solver—to rapidly solve nonconvex minimum-action optimal control of passive tracers in steady vortical flow across varying endpoints and travel times, achieving millisecond predictions and 8.2–11.4× faster mean online runtime than a multistart numerical baseline.

## Abstract
Optimal control of passive tracers in steady vortical flow poses a challenging nonconvex optimization problem, making repeated numerical solutions very costly. We develop an action-informed operator-learning method to solve this optimal control problem for varying initial and terminal positions at a prescribed travel time T. We first construct a forward operator using attention and random Fourier features, and train it to predict trajectories by minimizing the control action. For more challenging long-time optimal control problems, we develop a hybrid solver that stitches and refines predictions from sequentially trained forward and reverse operators. Numerical experiments in a two-dimensional Stuart flow over T$\in$[0.01,64] show that the forward operator predicts trajectories in only a few milliseconds. The hybrid solver refines these predictions in a few seconds, yet reduces mean online runtime by a factor of 8.2-11.4 compared with a multistart numerical baseline with candidate screening. A short-time expansion predicts the initial quadratic increase in path length between neighboring vortex centers, in agreement with the numerical results. Unexpectedly, the fraction of total control cost spent along streamlines varies nonmonotonically with T, suggesting a changing balance between crossing streamlines and adjusting speed to meet the prescribed arrival time.


## 精读解读（中文）
### 一、研究动机
稳态涡流中被动示踪剂的最优控制是非凸优化问题，长时情形存在绕涡多次的多重局部极小，重复数值求解成本很高。作者希望针对给定旅行时间和变化的初始、终端位置，学习可快速查询的最优控制轨迹算子。

### 二、技术方案（Method）
将控制作用定义为示踪剂速度与背景流速度之差的平方时间积分，并在均匀时间网格上用中点漂移差分构造离散作用量。前向算子以初始位置、终端位置和归一化时间s为输入，采用随机傅里叶特征编码时间、双端点编码器、多头注意力和前馈块，并通过在直线路径上叠加4s(s-1)修正项精确满足端点约束；训练直接最小化离散作用量。长时问题采用前向-反向混合求解：反向算子从最佳前向检查点初始化，交换端点并以反向漂移训练；推理时在相邻涡间鞍点附近拼接前向与反向预测，选取离散作用量最低的候选，再用Adam和L-BFGS固定端点优化内点。

### 三、结果（Result）
在二维Stuart流且T∈[0.01,64]的对称与非对称端点实验中，前向算子仅需几毫秒预测轨迹，混合求解器需几秒完成细化，但平均在线运行时间相较带候选筛选的多起点数值基线降低8.2至11.4倍。短时展开预测相邻涡心间路径长度先呈二次增长，与数值结果一致；沿流线的控制成本占总成本比例随T非单调变化。

### 四、结论（Conclusion）
作用量信息驱动的算子学习能够高效近似重复最优控制查询，前向-反向拼接与局部细化可在长时多极小情形下获得低作用量轨迹并显著加速在线求解。成本分量随T的非单调变化表明，穿越流线与调整速度以满足到达时间之间的平衡会随旅行时间改变。

### 五、方法论与关键技术细节
关键实现包括二维稳态Stuart流、T∈[0.01,64]、每个T单独训练模型；均匀时间网格离散作用量同时用于训练、候选筛选、局部细化和最终评价；随机傅里叶特征频率一次采样后固定并由σ_RFF控制展宽；端点通过4s(s-1)修正精确满足而不使用边界惩罚；反向训练利用L_T[R X;-b]=L_T[X;b]的时间反演恒等式；混合候选在鞍点(π,0)附近拼接并重采样，选最低离散作用量后用Adam加L-BFGS和强Wolfe线搜索优化内点；基线为多起点数值优化加候选筛选。局限在于模型依赖固定T且长时需混合拼接与细化，RFF核宽、检查点选择和拼接策略会影响结果。
