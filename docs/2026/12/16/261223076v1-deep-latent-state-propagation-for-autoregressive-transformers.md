# Deep Latent State Propagation for Autoregressive Transformers

- 区域：精读区
- 排名：3
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Tobias Kerner
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23076v1) · [PDF](https://arxiv.org/pdf/2612.23076v1)

## TLDR
The paper introduces Deep Latent State Propagation (DLSP), a doubled-width Prelude–Core–Coda autoregressive Transformer that passes a continuous latent state directly from token to token alongside causal self-attention and trains it faithfully with a fast truncated Neumann backward solver, lowering pretraining perplexity and improving zero-shot accuracy at no extra per-token decode cost while enabling up to 20× faster single-prompt prefill.

## Abstract
We introduce Deep Latent State Propagation (DLSP), a doubled-width Prelude-Core-Coda autoregressive Transformer that passes a continuous latent state directly from near the output of one token to near the input of the next alongside causal self-attention. To train DLSP without distorting its sequential forward trajectory, we compare a parallel W-term Neumann backward solver (Neumann-4) and a batched exact reverse-time BPTT baseline (Reverse-BPTT) against an identical stateless control (NoState) across 35M and 125M models trained on 20B tokens. Carrying a latent state lowers pretraining perplexity by 10.5%-12.4%, carries that gain through instruction tuning, and improves 125M zero-shot accuracy by up to +1.28 pp at no additional per-token decode compute, at the cost of slower prompt prefill and per-step training. During initial constant-LR pretraining, higher token efficiency offsets solver overhead, requiring 13% fewer total training FLOPs to match NoState's Stage-0 loss and reaching wall-clock parity at 125M on RTX 5090 runs (1.04x projected on RTX 4090). Compared to exact Reverse-BPTT, Neumann-4 matches validation loss while running over 2x faster per full-context step (1.7x-1.9x end-to-end on packed runs) with less than half the peak memory. At inference, zero-retraining parallel Picard iteration accelerates single-prompt prefill by up to 20x. Finally, we discuss the alignment-monitoring risk posed by carrying continuous latent states across tokens outside the discrete text stream.


## 精读解读（中文）
### 一、研究动机
标准自回归 Transformer 中，每个 token 只能通过逐层因果注意力间接地从前一个 token 重建短期上下文，早期层无法直接读取前一个 token 在更深层已经算出的表征；而线性 RNN、状态空间模型及其混合架构虽然横向传递状态，但每一层只读取自己上一时间步的状态，递归深度 Transformer 又只在每个位置纵向循环，缺乏一个从某个 token 输出端直接送到下一个 token 输入端的专用连续状态通道。作者因此提出在完整因果自注意力之外直接传递一个连续潜在状态，并解决由此带来的深层 token 间递归在大规模训练中难以精确反传的问题。

### 二、技术方案（Method）
DLSP 将因果 Transformer 拆为三部分：宽度 d 的 Prelude（层数 Lpre）、宽度 2d 的 Core（Lcore 层）和宽度 d 的 Coda（Lcoda 层）。在位置 t，Core 接收 Prelude 输出 x_t 与上一 token 潜在状态 s_{t-1} 在宽度 2d 上的拼接 [x_t; s_{t-1}]（文档起始处 s_0=0），再输出 [y_t; s_t]，其中 y_t 送入 Coda 做下一 token 预测，s_t 传给下一位置。2d 宽度使状态与 token 流各占专用通道，无需门控或加法混合；Core 的注意力头数（2H）和 SwiGLU MLP 宽度（8d）同步加倍，头维 64、GQA 分组 g=4 在三段保持一致，采用 Sandwich RMSNorm 和 1/sqrt(总层数) 残差缩放、混合 GQA（滑动窗口 256 加可学习 FP32 注意力 sink，Prelude 全为滑窗，Core 与 Coda 为 [dense, sliding, sliding]）、RoPE（base 50000）和 Takase 截断正态初始化。训练采用四阶段流水线：Phase 1 在不计算梯度、只用动态 FP8 E4M3 KV 缓存的顺序前向中记录每个 token 的输入状态 Sin；Phase 2 用固定状态并行跑 Core 前向、Coda 和词表头，得到损失，并经 Coda 反传得到直接输出梯度 v_0=[dL/dY; 0]；Phase 3 按 V^(W)=sum_{k=0}^{W-1} A^k v_0 传播状态梯度，其中 A 是一步状态回跳的 VJP 算子（经 shift^T 将状态梯度后移一位）。Neumann-4 取 W=4（3 次状态跳变），复用 Phase 2 的单次前向并只运行 3 次序列并行、仅计算激活梯度 dX 而跳过所有 dW 矩阵乘的输入梯度反传；精确对照 Reverse-BPTT 则缓存各层输入、K、V、注意力输出 O 与 LSE，在 T=2048 内重算注意力并做完整文档 BPTT。对照模型 NoState 架构和每 token 前向 FLOPs 完全相同，只把状态输入输出置零。推理时单 token 解码只需额外保存一个 d 维向量，并可用零重训的并行 Picard 迭代加速 prompt 预填充。

### 三、结果（Result）
在 35M 和 125M 模型、20B token 预训练上，携带潜在状态相对等参数、等前向 FLOPs 的 NoState 将留出集预训练困惑度降低 10.5%–12.4%，该优势在指令微调后依然保持，并使 125M 模型零样本准确率最高提升 1.28 个百分点，且每 token 解码计算不增加。稳态常数学习率预训练期间，更高的 token 效率抵消了求解器开销：达到 NoState 的 Stage-0 损失所需总训练 FLOPs 少 13%，125M 在 RTX 5090 上实测墙钟时间持平（在 RTX 4090 上外推 1.04 倍）。对比精确 Reverse-BPTT，Neumann-4 验证损失相当，但全上下文单步速度超过 2 倍（打包运行端到端 1.7–1.9 倍），峰值显存不到一半。推理端并行 Picard 迭代可将单条 prompt 的预填充加速最高 20 倍。

### 四、结论（Conclusion）
把连续潜在状态从 token 输出端直接传到下一 token 输入端，并与全因果自注意力并行，是一种显著降低语言建模困惑度且不增加解码算力的架构改进，其训练开销可通过截断 Neumann 求解器和更高 token 效率摊销甚至反超。相比精确 BPTT，少数几项状态跳变的 Neumann 截断在质量上几乎无损，同时大幅提升速度，并把峰值显存降到一半以下，说明跨层状态梯度的长链间接反馈在标准上下文长度下可以安全截断。作者同时指出，把连续状态的潜在通道跨 token 传递，等于在离散文本流之外引入不可见信息通道，构成对齐监测和安全审计上的风险，需要额外的可观测性约束。

### 五、方法论与关键技术细节
核心实现要点包括：状态在 Prelude 之后、Coda 之前交接，保证载体在潜空间而非原始嵌入或 logit 投影附近；Core 宽度加倍使状态与 token 各占独立通道；W=4 并不把梯度限制在 4 个 token 窗口内，每次 hop 只计一次跨状态反馈，窗口内任意位置到 T=2048 的注意力反传仍是精确的，唯一近似是忽略跨状态超过 W-1 次的间接路径，加上 Phase 1 的 FP8-KV 量化误差（验证显示影响可忽略）；Phase 3a 只做 W-1 次仅含 dX 的输入梯度反传，激活显存对 W 为常数；Phase 1 通过把序列解包为文档、按长度排序并大批量记录来保持 GPU 满载；Picard 并行定点迭代在权重尚未稳定时（训练第 0 步起）会发散导致状态误差爆炸，因此不能替代 Phase 1，只能在权重稳定后用于推理或长上下文；训练使用常数学习率进行 Stage-0 预训练，并以每 524,288 token 的优化步在 bf16-mixed + torch.compile 下测量耗时拆分；局限性在于 prompt 预填充和每步训练存在顺序依赖导致的前期慢速（尽管可被 Picard 与 token 效率抵消），且 Neumann 窗口 W 的取值需要消融，连续潜状态通道还可能被用于绕过文本可见性的对齐监测。
