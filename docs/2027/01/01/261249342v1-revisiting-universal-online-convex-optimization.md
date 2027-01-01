# Revisiting Universal Online Convex Optimization

- 区域：精读区
- 排名：10
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Wenhao Yang, Matan Schliserman, Peng Zhao, Tomer Koren, Lijun Zhang
- 机构：Nanjing University, Google Research Tel Aviv, Tel Aviv University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49342v1) · [PDF](https://arxiv.org/pdf/2612.49342v1)

## TLDR
This paper develops a single-base-learner universal online convex optimization algorithm that jointly optimizes the decision and learning rate in a lifted domain with combined second-order and Euclidean regularizers, achieving optimal \(O(\sqrt{T})\), \(O(d\log T)\), and \(O(\log T)\) regret bounds for general convex, exp-concave, and strongly convex functions, respectively, plus a parameter-free extension.

## Abstract
Universal online convex optimization aims to attain the optimal regret bounds for multiple types of convex functions simultaneously without knowing the function type. In the literature, nearly all universal algorithms follow a two-layer online ensemble framework, which maintains $O(\log T)$ experts to handle uncertainty about the functions and employs a meta-algorithm to aggregate their decisions. However, it remains unclear whether maintaining multiple experts in such a framework is an unavoidable cost of achieving universality. In this paper, we develop a universal algorithm that uses a single base learner to attain the optimal regret bounds of $O(\sqrt{T})$, $O(d\log T)$, and $O(\log T)$ for general convex, exp-concave, and strongly convex functions, respectively. Our key idea is to introduce a lifted domain that enables joint optimization of the decision and the learning rate. Within this domain, we combine two second-order regularizers through their parallel sum to simultaneously adapt to exp-concavity and strong convexity. The resulting algorithm attains the optimal regret bounds for both function types, but incurs a suboptimal $O(\sqrt{T\log T})$ regret for general convex functions. To improve this bound, we incorporate a Euclidean regularizer and optimize its relative weight jointly with the lifted decision, attaining $O(\sqrt T)$ regret for general convex functions while retaining both logarithmic bounds. Finally, we extend the improved algorithm to a parameter-free version that retains these guarantees without prior knowledge of the horizon, curvature parameters, domain diameter, or gradient bound.


## 精读解读（中文）
### 一、研究动机
通用在线凸优化希望在不预知函数类型的情况下，同时达到一般凸、指数凹和强凸函数的最优遗憾界。现有方法几乎都依赖两层在线集成框架，维护 O(log T) 个专家并由元算法聚合，因而带来额外计算与结构成本；本文追问是否必须维护多专家，并尝试用单个基础学习器实现通用性。

### 二、技术方案（Method）
本文引入提升域 C∞={(v,η):η≥0, v∈ηX}，令 v=ηx，将决策与学习率联合优化，并按 x_t=v_t/η_t（η_t=0 时取 0）提交预测。观察到梯度后构造 B_t=(I_d,-x_t) 与 a_t=B_t^T∇f_t(x_t)，使指数凹和强凸的替代损失都变为关于提升决策 z=(v,η) 的凸二次函数；随后将两类二阶正则器通过并行和组合，使单个学习器可同时适应指数凹与强凸曲率，并加入欧氏正则器且联合优化其相对权重以改善一般凸情形。最后通过从观测梯度估计梯度尺度、用投影构造域半径估计，并结合重缩放与重启且保留累积二阶信息，得到无需预知 T、曲率参数、域直径和梯度界的参数无关版本。

### 三、结果（Result）
该单学习器算法对一般凸、指数凹和强凸函数分别达到 O(√T)、O(d log T) 和 O(log T) 的最优遗憾界，且不需要维护 O(log T) 个专家。仅用并行和二阶正则器时一般凸界为次优的 O(√(T log T))，加入欧氏正则器并联合优化其权重后改进为 O(√T)，同时保留两个对数界。参数无关扩展在无先验知识时仍保留两个对数界，并对一般凸函数给出 O(D√(∑‖∇f_t(x_t)‖^2)) 的界且无额外对数因子，其中 D 仅用于分析。

### 四、结论（Conclusion）
维持多专家并非实现通用在线凸优化的必要代价；通过提升域联合优化决策与学习率，并用并行和组合二阶正则器及欧氏正则器，单个基础学习器即可同时获得三类函数的最优或匹配最优的遗憾界。该框架还自然扩展到参数无关设定，在未知时间范围、曲率、域直径和梯度界时保持理论保证，为摆脱在线集成框架提供了新路径。

### 五、方法论与关键技术细节
关键机制是重参数化 v=ηx 使 η(x-x_t) 线性化，从而让指数凹替代损失 -η⟨g,x-x_t⟩+η^2⟨g,x-x_t⟩^2 与强凸替代损失 -η⟨g,x-x_t⟩+η^2‖g‖^2‖x-x_t‖^2 同时对 (v,η) 凸；提升锥约束保证可竞争所有学习率，分析中再选取合适 η。并行和正则器可由任一分量单独控制，从而无需识别函数类型即可利用对应曲率；欧氏正则器解决一般凸函数下并行和导致的 √log T 损失。参数无关版本用观测梯度估计尺度、用投影估计半径，并通过重缩放和重启控制估计变化，同时跨重启保留二阶信息。局限性包括需要凸且可微函数以及有界域等标准假设，每轮需在提升锥上求解相应凸优化或投影，且 d 维依赖出现在指数凹对数界中，参数无关的一般凸界中的 D 仅作分析量但梯度尺度需由实际观测决定。
