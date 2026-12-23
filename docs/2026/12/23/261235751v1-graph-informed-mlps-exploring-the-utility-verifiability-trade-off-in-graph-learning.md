# Graph-Informed MLPs: Exploring the Utility-Verifiability Trade-off in Graph Learning

- 区域：精读区
- 排名：9
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Qinwen Ge, Ping He, Anne Tumlin, Soheil Kolouri, Taylor Johnson, Tyler Derr
- 机构：Vanderbilt University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35751v1) · [PDF](https://arxiv.org/pdf/2612.35751v1)

## TLDR
This paper investigates graph-informed MLPs using GNN-to-MLP knowledge distillation and graph feature precomputation to balance predictive utility with formal verifiability, finding that precomputed graph features can improve utility while preserving efficient verification under localized perturbations, though the trade-off depends on how relational information is incorporated and the perturbation scope.

## Abstract
Many real-world systems are inherently relational. Graph neural networks (GNNs) exploit these relationships to improve predictive utility, but their message-passing operations introduce dependencies that make formal verification computationally expensive or even infeasible. Conversely, conventional multilayer perceptrons (MLPs) are generally easier to verify but sacrifice predictive utility by ignoring graph structure. In this work, we investigate whether graph-informed MLPs can provide a favorable balance by retaining relational information without requiring message passing in the learned prediction architecture. We examine two complementary approaches: (i) GNN-to-MLP knowledge distillation, which transfers graph-informed knowledge through training, and (ii) graph feature precomputation, which decouples graph aggregation from learned nonlinear transformations. For the latter, we develop an exact projection-composition formulation that enables formal verification against perturbations of the original node features. Using CORA, we systematically evaluate predictive utility, certified robustness, and verification efficiency across five graph-learning benchmarks. Graph feature precomputation can substantially improve predictive utility while retaining efficient verification under localized perturbations. On CiteSeer, for example, SIGN achieves 71.8\% accuracy with a 96.0\% certified rate, compared with 55.2\% accuracy for a conventional MLP. However, knowledge distillation provides substantial predictive improvements on four of the five benchmarks but yields lower certified rates than conventional MLPs at $\varepsilon=0.01$, while all-node perturbations reveal significant verification challenges for SIGN arising from input dimensionality. These findings demonstrate that the benefits depend on how relational information is incorporated and the perturbations being verified.


## 精读解读（中文）
### 一、研究动机
真实系统具有关系结构，GNN通过消息传递提升预测效用，但聚合依赖使形式化验证代价高昂甚至不可行；传统MLP易于验证却忽略图结构而损失效用。本文因此考察图信息MLP能否在不保留推理期消息传递的前提下，兼顾图感知预测效用与接近MLP的可验证性。

### 二、技术方案（Method）
研究两条互补路线：其一，GNN到MLP知识蒸馏，用图感知GCN教师训练仅接收节点或图级特征的MLP学生，学生损失为监督损失与温度缩放KL蒸馏项的加权组合，验证只作用于学生；其二，SIGN式图特征预计算，预先用归一化邻接、个性化PageRank和三角邻接的幂构造多分支算子库并拼接为输入，再交给MLP。为验证原始节点特征扰动，作者将选择并拼接预计算特征的线性投影P_i折入SIGN首层权重，形成作用于vec(X)的标准前馈网络，并使用CORA验证框架检查单标签和多标签预测保持规格。

### 三、结果（Result）
在CiteSeer上，SIGN取得71.8%准确率和96.0%认证率，而传统MLP准确率为55.2%，表明局部扰动下图特征预计算可显著提升效用并保持高效验证。知识蒸馏在五个基准中的四个显著提升预测性能，但在ε=0.01时认证率低于传统MLP；全节点扰动下SIGN因输入维度高而出现明显验证挑战。

### 四、结论（Conclusion）
图信息MLP是平衡预测效用与形式化验证成本的可行方向，但收益取决于关系信息的引入方式以及被验证扰动的范围：预计算图特征在局部扰动下较有优势，知识蒸馏更偏重预测提升却未必改善认证率，全节点扰动会暴露维度带来的验证瓶颈。

### 五、方法论与关键技术细节
实验覆盖ENZYMES、MalNet-Tiny、CiteSeer、ogbn-products和PPI，区分全节点与目标节点ℓ∞扰动，并对GCN考察结构扰动，使用参数匹配MLP控制模型容量并扫描SIGN的124种(p,s,t)配置；PPR参数α=0.05，SIGN拼接邻接、PPR和三角算子的幂。投影组合在数学上无损，但首层变为hidden×Nd，CiteSeer原始d=3703时约3GB，因此采用PCA降维；验证成本随原始特征维度和扰动范围增长，全节点扰动最多涉及Nd维，是主要局限。
