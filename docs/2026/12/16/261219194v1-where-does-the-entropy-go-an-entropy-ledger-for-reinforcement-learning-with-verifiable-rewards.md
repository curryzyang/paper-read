# Where Does the Entropy Go? An Entropy Ledger for Reinforcement Learning with Verifiable Rewards

- 区域：精读区
- 排名：3
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Runguo Li
- 机构：University of Illinois Urbana-Champaign
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19194v1) · [PDF](https://arxiv.org/pdf/2612.19194v1)

## TLDR
The paper introduces an entropy ledger that exactly splits monitored RLVR entropy changes into within-state (W) and selection (S) terms—showing that early entropy collapse and entropy explosions are driven by selection while existing entropy-control methods act on W—and uses this diagnosis to derive WISE, a selection-gated entropy controller that prevents explosions and improves accuracy.

## Abstract
Entropy collapse is the standard warning sign of lost exploration in reinforcement learning with verifiable rewards (RLVR). The theory that explains it, and the methods built to counter it, describe how a policy-gradient step reshapes the next-token distribution at a fixed state. The monitored entropy is averaged over the policy's own rollouts, so it also moves when the policy visits different states. We introduce the entropy ledger, an exact and directly measurable split of the monitored entropy change into a within-state term $W$ and a selection term $S$, each itemized by its source. Across eight training recipes and three models, the ledger yields three findings. (i) Early entropy collapse is selection: $S$ carries over 90% of the drop in the first 100 steps of every three-seed run. (ii) The within-state change is carried by the shared network: a response's own update, the quantity that token-level theories describe, contributes under 2% of $W$. (iii) Existing entropy-control methods act on $W$, whereas entropy explosions enter through $S$. These findings prescribe WISE, a controller that holds $W$ at zero with an adaptive entropy bonus and gates the bonus on $S$. On Qwen2.5-Math-1.5B, WISE attains the highest average accuracy on five mathematics benchmarks among GRPO, KL-Cov, Clip-Cov and SCOPE-RL, and its selection gate removes the entropy explosions that within-state control alone produces in every seed.


## 精读解读（中文）
### 一、研究动机
在可验证奖励强化学习（RLVR）中，策略熵早期骤降通常被视为探索能力丧失的警告信号，但现有解释与控制方法都只描述“固定状态下一次策略梯度更新如何重塑下一个 token 分布”。而训练仪表盘上监控的熵是在策略自身 rollout 上求平均的，因此策略改变所访问的状态、以及共享参数带来的跨状态耦合也会改变它，导致我们无法判断熵变化究竟来自“分布变尖”还是“访问状态变化”。论文因此提出核心问题：监控到的熵变化到底流向了哪里，以及应据此如何设计熵控制器。

### 二、技术方案（Method）
论文构造“熵账本”（entropy ledger）：对任意两个参数检查点，精确分解 ΔH = H(θ',ρ_θ')-H(θ,ρ_θ) 为状态内项 W=[H(θ',ρ_θ)-H(θ,ρ_θ)] 与选择项 S=[H(θ',ρ_θ')-H(θ',ρ_θ)]，其中 W 通过在旧 rollout 上对旧状态做 teacher forcing 估计，S 通过新策略自采样（fresh rollouts）估计。进一步做一阶展开分项：W 由 NTK 内积分项为 T_self（该回答自身梯度，即 token 级理论所描述的量）、T_spill（batch 内其他回答的更新经共享参数外溢）与 T_hist（优化器动量携带的历史更新）；S 分解为 S_comp（回答类别占比变化，如正常、长度截断、乱码超阈值等）与 S_within（类别内选择），并给出一阶选择律 S≈E_x Cov_y(过度熵 ẽ, log-prob 变化 g)/E|y|。基于账本，论文设计 WISE 控制器：用一次前向传播在线测量 W，以自适应熵奖励系数把 W 维持为零，并以累积的选择项 S 作为门控信号，在 S 为正时关闭熵奖励，从而把“状态内控制”和“选择门控”分离。

### 三、结果（Result）
在 8 种训练配方、3 个模型（Qwen2.5-Math-1.5B、Qwen2.5-Math-7B、Llama-3.2-3B-Instruct，含 3 个随机种子）上，账本给出一致结论：前 100 步的熵下降中 S 占比达 91–97%（所有配方均超过 90%），即早期坍塌主要是选择效应；W 中每个回答自身更新（self 项）仅贡献不到 2%，同一 prompt 内选择被网络共享参数外溢与动量主导；稳定训练后期 W 承担约 79% 的变化；Clip-Higher、KL-Cov、Clip-Cov 等现有方法主要作用于 W，其早期 S 项几乎相同，而熵爆炸则经由 S 进入。作为控制验证，WISE 在 Qwen2.5-Math-1.5B 上按公开协议在五个数学基准取得最高平均 accuracy：第 700 步 avg@16 为 42.9，对比 GRPO 的 42.0 与最强基线 Clip-Cov 的 42.4；而仅做状态内控制的版本在第 500 步后于所有种子均出现熵爆炸，WISE 的选择门控在所有种子下都消除了爆炸。

### 四、结论（Conclusion）
监控熵的早期坍塌本质上是策略在 rollout 分布上“筛选掉退化回答”的选择效应，而非 token 级理论所刻画的状态内锐化；状态内变化主要由共享参数引起的跨状态耦合与优化器动量驱动，token 级协方差律只是账本中的表格化 self 项。因此现有熵控制方法作用于 W 却看不见经由 S 进入的熵爆炸，必须同时控制 W 并对 S 做门控。WISE 在保持熵有界的同时取得最优精度，说明“按来源分水岭、按测量值控制”是 RLVR 熵调控的正确路径。

### 五、方法论与关键技术细节
关键实现与约束：分项为任意步数窗口（50/100 步）上的账本，并用 5 步窗口与反向分解顺序验证占比稳健性；Adam 下将更新按固定该步预条件子线性化后分解，一阶项与实测 W 在全部 60 个测量步上通过闭合性检验；类别划分依据截断长度、乱码 token 占比等可复现规则，回答级熵按 token 均值归一；S 的估计依赖 prompt 内协方差，因此受每次采样组大小与采样噪声影响，且窗口内“先在窗内被访问再被锐化”的状态会计入 S；熵奖励系数由在线实测 W 自适应调整、门控由累积 S 的正负触发，额外开销为每步一次前向传播；实验限于数学可验证任务与上述三个模型族，Qwen 系存在伪奖励与数据污染风险，故引入 Llama 作第二模型族但泛化到其他域与更大规模仍未验证。
