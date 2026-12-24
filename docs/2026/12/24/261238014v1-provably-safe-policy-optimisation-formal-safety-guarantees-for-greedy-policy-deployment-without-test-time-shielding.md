# Provably Safe Policy Optimisation: Formal Safety Guarantees for Greedy Policy Deployment without Test-Time Shielding

- 区域：精读区
- 排名：1
- 匹配度：5.5/10
- 来源：arxiv
- 作者：Maksim Anisimov, Matthew Wicker, Francesco Belardinelli
- 机构：Imperial College London
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.38014v1) · [PDF](https://arxiv.org/pdf/2612.38014v1)

## TLDR
PSPO is a safe reinforcement learning framework that internalizes a training-time shield into the policy parameters, providing a formal safety guarantee for greedy deployment without test-time shielding and lower deployment latency than shielding-based methods.

## Abstract
In safety-critical tasks, reinforcement learning (RL) agents must achieve a trade-off between reward maximisation and safety at test time. Lagrangian and constrained policy optimisation approaches are aimed at solving this problem but do not provide a formal guarantee of safe deployment. Shielding methods override the policy's unsafe action proposals at exploration and deployment and provide a provable safety guarantee. The learned policy itself may be unsafe, so shielding is essential at test time and incurs the cost of extra latency. We introduce Provably Safe Policy Optimisation (PSPO), a framework that provides a formal guarantee that the learned policy is safe at greedy deployment without test-time shielding. The method uses a shield only during training in order to guarantee safe exploration and safe policy updates. The core idea of PSPO is to internalise the shield in the policy parameters, which in turn provides a safety certificate for the policy. Across six safe RL benchmarks, PSPO is the only method that does not rely on a test-time shield while providing a formal safety guarantee and competitive total reward. Also, our method provides lower test-time latency than shielding methods since it does not rely on a shield during deployment.


## 精读解读（中文）
### 一、研究动机
在安全关键任务中，强化学习智能体需要在回报最大化与测试时安全之间取得平衡，但拉格朗日法和约束策略优化只能“鼓励”安全更新，既不给出部署时的形式化安全保证，又存在约束滞后。屏蔽（shielding）方法虽能在训练与部署阶段提供可证明的安全保证，可它的保证只针对“被屏蔽后的策略”，名义策略本身仍可能持续提出不安全动作，而且部署时屏蔽层还会带来额外推理延迟。因此遗留的关键问题是：能否给出一种证书，证明学习到的策略在没有测试时屏蔽、直接按贪心方式部署时同样是安全的。

### 二、技术方案（Method）
PSPO 在训练时借助屏蔽，把屏蔽转化为策略参数的约束，从而在部署时不依赖屏蔽。流程如下：首先基于可用的安全抽象 MDP 计算最优风险值 V*_risk 与屏蔽 H(s)，再构造屏蔽诱导数据集 D_sh={(s,H(s)): s∈S_crit}（S_crit 为安全关键状态），用增强行为克隆拟合出安全的初始策略 θ_0，并把它记作最新的安全检查点；训练循环中，每一步都用屏蔽执行 rollout 来保证探索安全，再由任意 RL 更新器（如 PPO）产生候选参数 θ̃；每 ν 次迭代以及最后一次迭代都会触发 SafePolicyUpdate：用局部不变域（LID）框架在参数空间中计算安全参数区域，并把候选更新投影或约束在该区域内，使该检查点在所有安全关键状态下的贪心动作仍落在 H(s) 中；其余迭代允许未认证的中间更新，并保留上一个安全检查点；训练结束后，直接部署不带屏蔽的贪心策略 μ_θ。

### 三、结果（Result）
在六个安全 RL 基准上，PSPO 是唯一一个既不依赖测试时屏蔽、又提供形式化安全保证、同时总回报具有竞争力的方法；由于部署阶段不再需要屏蔽层，其测试时延迟低于各类屏蔽方法。与 Lagrangian、CPO、RL-SGF 相比，PSPO 的安全保证针对的是贪心部署的策略本身（不安全状态可达性规格），而不是随机策略的期望代价，并且是形式化保证，不是解析上界或高概率保证。论文同时给出了 PSPO 的严格证明：凡满足安全参数区域约束的策略，其贪心动作在任意安全关键状态下都属于 H(s)。

### 四、结论（Conclusion）
PSPO 表明，可以在训练阶段利用屏蔽与 LID 证书对参数空间施加约束，从而将其内部化为安全策略参数，使贪心部署无需测试时屏蔽即可获得形式化安全保障。这解决了屏蔽方法中“保证归属于被屏蔽后的策略”的缺陷，也补上了约束类方法缺乏部署安全证明的不足，在较低部署延迟下实现了回报与安全的兼得。代价是需要安全抽象与屏蔽综合，并只在安全强制检查点提供证书。

### 五、方法论与关键技术细节
关键假设与约束：采用有限离散状态-动作 MDP，要求提供足够做安全推理的安全抽象 MDP 与屏蔽（风险值可由动态规划、线性规划或可靠值迭代求得），安全规格为在初始分布下以不超过 δ 的概率到达不安全状态，且只在安全关键状态 S_crit 要求策略贪心动作与 H(s) 一致。数据层面只使用屏蔽诱导数据集 D_sh 做安全初始化（增强行为克隆），训练过程始终保持屏蔽探索；关键超参是安全强制频率 ν，它决定奖励优化与安全认证之间的权衡；证书仅在强制检查点和最终检查点成立，检查点之间的中间参数未被认证，且安全结论仅针对贪心（确定性）执行而不覆盖随机策略。实现细节与证明见附录，代码与实验配置已开源；训练时额外 LID 计算带来开销，以换取部署阶段零屏蔽延迟。
