# Training Deep Networks as Teams of Reinforcement Learning Agents

- 区域：精读区
- 排名：5
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Stephen Chung, Wenyu Du
- 机构：DualverseAI
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41475v1) · [PDF](https://arxiv.org/pdf/2612.41475v1)

## TLDR
This paper introduces Adaptive Noise Control (ANC), a local variance-regulating mechanism that stabilizes Weight Maximization—a backward-phase-free training rule treating each stochastic binary neuron as an RL agent—enabling eight-layer networks to achieve near-backpropagation performance on both reinforcement learning and supervised learning benchmarks.

## Abstract
Backpropagation powers modern deep learning, yet it requires a separate backward pass through differentiable activations, leaving biologically motivated rules behind at scale. Prior work introduced Weight Maximization (WM), a local, backward-phase-free alternative that treats each stochastic binary neuron as a reinforcement-learning (RL) agent rewarded for increasing its outgoing weights. However, it has been shown to work only with two hidden layers on toy RL tasks, and suffers from stability issues when scaling to deeper networks. We propose Adaptive Noise Control (ANC), a local mechanism that stabilizes WM for deep networks by regulating the output variance of each neuron, preventing variance from compounding across layers. Our experiments show that, applied to an eight-layer neural network, WM with ANC reaches 100.8% of backpropagation's return on MinAtar and 97.4% across five raw-pixel Atari games, significantly improving upon vanilla WM. We further evaluate WM with ANC on three supervised learning tasks, showing that it reaches 99.4% of the performance of backpropagation in deep networks. These results suggest that the general idea of neuron-as-agent can scale to train deep neural networks with proper local rewards and stabilizing mechanisms while remaining free of a backward phase.


## 精读解读（中文）
### 一、研究动机
反向传播依赖独立的反向阶段和可微激活，难以满足生物合理的局部学习规则；已有 Weight Maximization（WM）将每个随机二值神经元视为强化学习智能体，用出边权重变化作为局部奖励，但此前仅在两个隐藏层的玩具 RL 任务上有效，扩展到深层网络时因神经元输出方差逐层累积而不稳定。本文要解决的问题是：能否在保持无反向阶段和局部性的前提下，把 WM 稳定扩展到八层网络，并在 RL 与监督学习任务上达到接近反向传播的性能。

### 二、技术方案（Method）
网络由 D 个随机二值隐藏层和线性输出层组成，隐藏神经元按 Bernoulli-sigmoid 采样 ±1，输出层使用目标梯度更新；每个隐藏神经元的局部奖励定义为出边权重变化的内积 r_i = u_i^T Δu_i，并用带奖励基线的 REINFORCE 更新其权重，更新只依赖局部信号。为消除深层方差累积，提出 Adaptive Noise Control：先对每个神经元的预激活做零均值、单位方差归一化再加可学习偏置，并调节温度 T_i，使神经元输出方差在训练中从高到低退火，从而兼顾早期探索与后期稳定。WM 按前向顺序逐层更新，层 l 用局部缓冲区保存过去 D+1-l 步的输入和 score，将延迟到达的出边权重变化与对应历史样本配对后完成更新，因此不需要单独的反向阶段或保存历史权重副本。

### 三、结果（Result）
在八层网络上，WM+ANC 在五个 MinAtar 游戏、200M 帧时达到反向传播回报的 100.8%，在五款原始像素 Atari 游戏上达到 97.4%，显著优于普通 WM；在三个监督学习任务上达到反向传播性能的 99.4%（正文另处报告 99.6%）。结果还表明，WM+ANC 可训练全二值网络，推理速度和内存占用有优势，但性能有适度下降；对比方法包括连续激活反向传播、STE Backprop 和 Plain WM，指标按三个随机种子给出均值与标准误。

### 四、结论（Conclusion）
Adaptive Noise Control 通过局部调节每个神经元的输出方差，解决了 WM 在深层网络中的方差累积和稳定性问题，使“神经元即智能体”的协同智能体网络能够扩展到八层，并在 RL 与监督学习基准上达到与反向传播竞争的性能。该结果说明，只要配合合适的局部奖励和稳定机制，无反向阶段、基于局部信号的训练规则可以用于较深网络，而不必局限于浅层玩具任务。

### 五、方法论与关键技术细节
关键实现包括：隐藏层采用随机二值采样和 Bernoulli-sigmoid 概率参数化；WM 局部奖励仅保留出边权重变化的一阶项；每个神经元有可学习奖励基线 β_i；预激活归一化后加偏置，温度机制使输出方差退火；更新存在 D+1-l 步延迟，需要局部输入与 score 缓冲；训练使用 AdamW，无需像原始 WM 那样为不同隐藏层分别调学习率。实验覆盖八层网络、五个 MinAtar 游戏和五个原始像素 Atari 游戏各 200M 帧、三个监督学习任务，并以三个种子报告均值和标准误；全二值版本展示推理加速和内存节省，但有性能代价。局限性在于仍采用随机二值激活、依赖局部延迟缓冲与温度调度，且验证集中在上述基准，未证明在任意深层架构和更大规模任务上的普适性。
