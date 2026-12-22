# What goals are ahead? Kerl: Kernel Mean Embedding to scale RL

- 区域：精读区
- 排名：3
- 匹配度：5.1/10
- 来源：arxiv
- 作者：Franki Nguimatsia Tiofack, Theotime Le Hellard, Fabian Schramm, Justin Carpentier
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31531v1) · [PDF](https://arxiv.org/pdf/2612.31531v1)

## TLDR
Kerl formalizes hindsight-relabeled goal-conditioned RL as a posterior-averaged goal occupancy measure and introduces an actor-critic method based on its finite-dimensional kernel mean embedding, which yields longer-horizon goal foresight and scales to outperform baselines on difficult JaxGCRL tasks including humanoid-hardest-maze.

## Abstract
Goal-conditioned reinforcement learning commonly uses hindsight relabeling to connect state-action pairs in a replay buffer with goals reached later in the same trajectory. By mixing experience from different commanded goals, this implicitly samples from a distribution over goals that is rarely made explicit. We formalize it as the posterior-averaged goal occupancy measure and introduce Kerl, an actor-critic method grounded in its kernel mean embedding. Kerl approximates this embedding in finite dimensions by regressing the critic onto random Fourier features of the relabeled goals. These approximations converge uniformly to their true counterparts and preserve the ranking of actions with high probability. Being explicit, the Kerl embedding can be decoded into the goals the critic expects to follow a single state-action pair, showing that deeper networks encode goals farther ahead, along the structure of the environment. This longer-range foresight yields up to $100\times$ gains over shallow Kerl and unlocks new behaviors in deeper Kerl agents. Kerl outperforms scaled baselines on 7 of the 10 hardest JaxGCRL tasks and, unlike all baselines, successfully navigates humanoid-hardest-maze, where it keeps scaling with compute. Code at https://github.com/Simple-Robotics/kerl


## 精读解读（中文）
### 一、研究动机
目标条件强化学习普遍依赖事后重标记（hindsight relabeling），把状态-动作对与同一轨迹中稍后到达的目标关联起来，从而混合来自不同指令目标的经验，实际上隐式地从一个很少被显式刻画的目标分布中采样。该隐式分布使价值函数究竟在追逐哪些目标缺乏理论刻画，也限制了我们对目标条件强化学习能否随规模扩展的理解，因此需要给出显式的目标分布形式，并以此为基础设计算法。

### 二、技术方案（Method）
作者将重标记诱导的目标分布形式化为后验平均目标占用测度，并用核均值嵌入（KME）把它嵌入再生核希尔伯特空间。Kerl 是建立在该嵌入之上的 actor-critic 方法：对重标记目标施加随机傅里叶特征（RFF）映射，把 critic 回归到这些特征上的系数向量（即以 RFF 的线性泛函逼近真实核均值嵌入），指令目标 g 的价值由该嵌入与 φ(g) 的内积给出；训练时 critic 以 TD 目标回归这一嵌入向量，actor 据此更新策略，推理时在动作上取最大内积，并可在目标空间中对嵌入做内积最大化，从而解码出 critic 预期该状态-动作对之后会到达的目标。

### 三、结果（Result）
理论上，有限维 RFF 近似对真实核均值嵌入一致收敛，并以高概率保持动作价值的排序，因此近似不会改变贪心动作选择。实验上，更深的 Kerl 网络能够编码更远的目标，并沿环境结构形成更长程的预见，相比浅层 Kerl 最高带来约 100 倍提升，并在更深的 agent 中引出新行为；在 10 个最难的 JaxGCRL 任务中，Kerl 在 7 个上优于同等算力扩展的基线，并且是唯一成功解出 humanoid-hardest-maze 的方法，性能还随计算量持续提升。

### 四、结论（Conclusion）
把事后重标记中隐含的目标分布显式化为后验平均目标占用测度，并用核均值嵌入加以表示，为目标条件强化学习提供了一个有收敛保证、可解释且可随算力扩展的 actor-critic 框架。嵌入的可解码性揭示了网络深度与预见时间跨度之间的对应关系：更深的网络对应更远的目标预见，这既解释了深度带来的收益，也支撑了算法在困难长程任务上的扩展性。

### 五、方法论与关键技术细节
关键实现是用随机傅里叶特征将目标核嵌入有限维化，特征维数构成容量与算力的调节手段；critic 输出向量而非标量，损失为对该嵌入向量的 TD 回归损失，动作排序保持由近似误差界给出，解码需在目标空间做优化搜索。局限包括 KME 近似误差依赖特征数与核带宽的选择、高维目标空间中解码代价较高、收敛和排序保持本质上是高概率保证而非确定性保证，以及论文摘要未披露核参数、特征维度、网络规模与训练超参等具体实现细节。
