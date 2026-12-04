# ShatterNet: Progress-Dependent Parameter Sharing for Multi-Agent Reinforcement Learning

- 区域：精读区
- 排名：10
- 匹配度：4.5/10
- 来源：arxiv
- 作者：William Stone, Jayanth Mani, Leo Kozachkov
- 机构：Brown University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04531v1) · [PDF](https://arxiv.org/pdf/2612.04531v1)

## TLDR
ShatterNet is a progress-dependent parameter-sharing strategy for multi-agent reinforcement learning that starts with fully shared agents and gradually “shatters” conflicted neurons into independent per-agent networks as training converges, improving specialization while retaining early sharing benefits.

## Abstract
Parameter sharing (PS) is widely used in multi-agent reinforcement learning (MARL) for its sample efficiency and stability, but a fully shared policy cannot express the per-agent specialization that the best joint behaviors require. Existing partial sharing schemes recover some specialization, but fix their sharing structure in advance, overlooking the temporal structure of the tradeoff: sharing pays off most early, when learning is volatile and non-stationarity most acute, while specialization matters most late, once a shared policy nears the limits of what it can learn. To capitalize upon this, we propose \shatternet, a progress-dependent PS strategy that starts fully shared and gradually shatters into independent per-agent networks. A convergence signal, derived from how quickly the shared network is still changing, decides when neurons may split into per-agent copies; a per-agent gradient-conflict signal decides which split first. Splits are permanent, so sharing decreases monotonically as training proceeds. Across a range of PS strategies on MaMuJoCo continuous control benchmarks, \shatternet matches or exceeds every baseline, with its clearest gains in environments of intermediate agent heterogeneity.


## 精读解读（中文）
### 一、研究动机
参数共享在 MARL 中能提升样本效率与训练稳定性，但完全共享策略难以表达最优联合行为所需的个体专门化；现有部分共享方法又预先固定共享结构，忽略了共享收益主要集中在训练早期、专门化需求主要在训练后期的时序权衡。ShatterNet 旨在让智能体早期充分共享、随训练进展逐步分裂为个体网络，从而兼顾稳定收敛与后期专门化。

### 二、技术方案（Method）
ShatterNet 将策略初始化为一组完全共享的智能体网络，并在 MATD3 上训练；每个检查点计算相对参数变化收敛分数 C=k||θ_t−θ_{t−T_C}||/(T_C||θ_t||) 的 EMA，当 C 达到阈值 C_s 后开始允许神经元分裂。对每个智能体-神经元对，计算该智能体梯度与其余智能体留一均值梯度的余弦冲突 ψ，并施加梯度幅值门控得到 ANC 分数 Γ=0.5(1−ψ)·min(1,||φ||/f)，再取 EMA；将 Γ 的 [0,1] 范围线性映射到 [C_e,C_s]，当前 C 决定可分裂门槛，超过门槛的智能体-神经元对按 Γ 从高到低优先分裂，并受每检查点分裂比例上限与总分裂上限约束。分裂产生永久性的按智能体独立副本，不设重组机制，因此共享程度随训练单调下降；推理时各智能体使用已分裂或仍共享的对应网络执行动作。

### 三、结果（Result）
在八环境 MaMuJoCo 连续控制基准上，以 IQM 和 95% 置信区间、20 个随机种子对比 FuPS、NoPS、SePS、Kaleidoscope、GradPS、Prism 六种基线，ShatterNet 在所有测试环境中达到或超过基线性能。其优势在智能体异质性中等的环境中最为明显；在完全同质环境中未能显著拉开差距，低智能体数环境策略间差异较小，高智能体数环境差异更明显。

### 四、结论（Conclusion）
结果表明，按训练进度动态调整参数共享结构能够利用早期共享带来的稳定性和样本效率，并在后期释放个体专门化能力，是一种在连续控制 MARL 中具有竞争力且可解释的参数共享策略。其核心启示是共享与专门化的权衡具有时间结构，分裂时机和分裂对象应数据驱动地决定，而非预先固定。

### 五、方法论与关键技术细节
关键实现点包括基于 Dec-POMDP 的观测到动作策略学习、MATD3 训练框架、窗口化相对参数变化收敛信号、每智能体-神经元留一均值余弦梯度冲突、梯度幅值门控以抑制死亡神经元被误优先分裂，以及 C 与 Γ 的 EMA 平滑。主要超参数含收敛窗口 T_C、检查点周期 T_cp、起始阈值 C_s、映射下界 C_e、每检查点分裂比例上限、总分裂上限和梯度幅值下限 f；分裂永久且不可重组，需额外跟踪梯度与参数变化。局限在于仅在 MaMuJoCo 连续控制与 MATD3 上验证，同质或低智能体数环境收益有限，性能对分裂超参数和异质性程度敏感。
