# Large Language Models as Graph Computational Solvers via Topology-aware Residual Attention

- 区域：精读区
- 排名：9
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Wei Zhuo, Siqiang Luo
- 机构：Nanyang Technological University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23088v1) · [PDF](https://arxiv.org/pdf/2612.23088v1)

## TLDR
TRACER is a post-training framework that turns LLMs into reliable native graph computational solvers by combining permutation-invariant graph encoding, topology-aware residual attention, and process-reward reinforcement learning to align internal computation with graph structure and algorithmic traces.

## Abstract
Large language models (LLMs) increasingly serve as general-purpose reasoning engines, yet they remain unreliable on graph computation tasks whose inputs are discrete, permutation-equivalent, and algorithmic. We propose TRACER, a post-training framework that turns LLMs into native graph computational solvers. Our central thesis is that graph computation failures arise from mismatches within the Transformer computation itself: token order obscures graph symmetries, self-attention is biased toward textual proximity instead of graph topology, and autoregressive decoding weakly constrains algorithmic traces. TRACER addresses these challenges at three coupled levels. At the input level, we introduce permutation-invariant graph encoding, which encourages the LLM to map different serialization variants of a graph to a shared internal graph representation, thereby preserving graph symmetries. At the representation level, we enhance self-attention with the Topology-aware Residual Attention mechanism to inject graph topological signals into the attention kernel. At the reasoning level, we employ process-reward RL to encourage faithful execution of graph algorithmic traces. Across linear-time, polynomial-time, and NP-complete graph tasks, TRACER delivers substantial gains over baselines. These results suggest that equipping LLMs with graph-aware internal computation offers a practical path toward reliable neural solvers for structured algorithmic reasoning.


## 精读解读（中文）
### 一、研究动机
大语言模型虽被视为通用推理引擎，但在图计算任务（输入离散、置换等价、算法性强）上表现不可靠，且随图规模增大急剧退化。作者认为失败根源不在接口而在 Transformer 内部计算的三重错配：token 顺序掩盖图对称性、自注意力偏向文本邻近而非图拓扑、自回归解码对算法轨迹施加的约束太弱。现有工作要么把图运算外挂给符号求解器或工具调用，要么只改序列化方式与提示策略，默认 LLM 架构本身无法原生做图计算，本文则主张在模型内部补齐图感知计算能力。

### 二、技术方案（Method）
TRACER 是一个后训练框架，在自回归 Transformer 骨干上按输入、表示、推理三层耦合地改造。输入层采用置换不变图编码，对同一图构造多种序列化变体（节点重标号、边列表顺序、邻接表顺序）并训练模型将其映射到共享的图摘要内部表示，从而保留图对称性；表示层引入 Topology-aware Residual Attention，在自注意力核中注入由图拓扑条件化的可学习残差，使对应相邻节点的 token 即使远离也获得结构相关的注意力权重；推理层使用过程奖励强化学习，对答案正确性、跨等价序列化的轨迹一致性（结构同构）以及过程级轨迹合法性（每步是否为有效状态转移）进行联合奖励。推理时模型在给定序列化与查询下生成推理轨迹与答案，并需满足答案等变性与轨迹同构要求。

### 三、结果（Result）
在覆盖线性时间、多项式时间与 NP 完全的九类图计算任务（如连通性、最短路、环检测等）上，TRACER 相对基线取得显著准确率提升，说明三层干预共同改善了结构化算法推理。论文用六个节点的连通性实例展示 Llama-3.1-8B-Instruct 在三份等价序列化下会给出互相矛盾的答案与不同算法骨架的轨迹，分别暴露输入层、表示层和推理层的失效模式，而 TRACER 针对的正是这三类失败。

### 四、结论（Conclusion）
图计算失败并非 LLM 的固有局限，而是 Transformer 计算与图结构之间的错配所致；通过置换不变编码、拓扑感知残差注意力与过程奖励强化学习协同改造模型内部计算，LLM 可以成为较可靠的图计算求解器。作者据此提出，与其把图推理绕到模型外部，不如为 LLM 装备图感知的内部计算，这是通向结构化算法推理神经求解器的实用路径。

### 五、方法论与关键技术细节
关键实现要点包括：以同一图的多种序列化（节点重标号 π_n、边序列 π_e、邻接表序 π_a）作为等变训练信号，用图摘要表示对齐实现置换不变；注意力层在原有 logits 上叠加拓扑条件残差而非替换注意力，兼容现有 decoder-only 架构（要求可访问自注意力 logits）；RL 奖励由答案匹配、跨序列化轨迹一致性、过程级步骤合法性三部分组成，区别于仅用参考答案监督轨迹。局限与约束：等价类规模随节点数呈阶乘级增长，只能采样有限序列化变体；过程奖励依赖可验证的轨迹或验证器，实现成本较高；NP 完全任务的可扩展性仍受图规模与序列长度限制；论文正文中的具体超参（残差维度、奖励权重、采样变体数等）在可见预览中未给出。
