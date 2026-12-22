# On the Existence of Uniformly Optimal Policies for MDPs under Epistemic Uncertainty

- 区域：精读区
- 排名：5
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Axel Benyamine, Julien Grand-Clément, Marek Petrik, Michael I. Jordan, Alain Durmus
- 机构：CNRS, Inria Paris, Ecole Normale Supérieure, University of New Hampshire, Ecole Polytechnique, HEC Paris, UC Berkeley
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31397v1) · [PDF](https://arxiv.org/pdf/2612.31397v1)

## TLDR
This paper shows that uniformly optimal stationary policies under epistemic uncertainty exist essentially only for s- and sa-rectangular robust MDPs (for randomized and deterministic policies, respectively) and for ambiguity-averse MDPs whose law-invariant risk measure is the essential supremum or essential infimum, implying that broader models must move beyond uniformly optimal stationary policies.

## Abstract
We investigate the existence of uniformly optimal stationary policies in Markov Decision Processes (MDPs) under epistemic (parameter) uncertainty that are optimal for any initial distribution. Our study is conducted within two complementary frameworks. For robust MDPs, we establish that (s- and sa-) rectangular models are equivalent to the existence of uniformly optimal stationary policies and provide several interesting counterexamples, including a simple r-rectangular instance with only history-dependent optimal policies. For ambiguity-averse MDPs where the uncertain transition kernel is a random variable, and the return is evaluated via a law-invariant risk measure, we show that uniformly optimal stationary policies can exist only for the essential supremum or essential infimum (under mild monotone continuity assumptions), thus excluding other risk measures such as CVaR, VaR, and the Entropic Risk Measure. We conclude our work by relating dynamic programming and the existence of uniformly optimal policies. One of the main takeaways of our impossibility results is the need for new models to go beyond uniformly optimal stationary policies.


## 精读解读（中文）
### 一、研究动机
在标称MDP中，对任意初始分布都存在一致最优的平稳确定性策略，这一性质支撑了策略的简洁部署、学习与可解释性；但当转移核存在认知不确定性（参数不确定性）时，该性质是否仍成立尚不清楚。已有工作分别提出稳健MDP的各类矩形不确定集与模糊厌恶MDP的风险度量框架，但缺乏对“哪些模型能保证一致最优平稳策略存在”的完整刻画。本文旨在给出这一存在性的充要条件，并揭示动态规划原理与一致最优性之间的关系。

### 二、技术方案（Method）
论文在两个互补框架下展开理论分析：一是稳健MDP，把不确定转移核限制在紧凸不确定集𝒫⊆Δ(S)^{S×A}中，以最坏情形期望折扣回报为目标，采用反证构造法证明若𝒫非s-矩形（或非sa-矩形），则可构造某个奖励函数与折扣因子使得不存在一致最优平稳（随机/确定性）策略，从而与Wiesemann等的充分性结果合并为等价定理，并辅以r-矩形等反例以及逐分量/逐轨迹s-矩形等新类别；二是模糊厌恶MDP，将不确定转移核视为随机变量，用满足律不变性的风险度量评价随机回报，在温和单调连续性假设下证明若风险度量允许一致最优平稳策略存在，则它只能是本质上确界或本质下确界，并通过与动态规划算子的关系说明其余风险度量为何失效。

### 三、结果（Result）
证明了对任意紧凸不确定集与|A|≥2：对所有奖励函数和折扣因子都存在一致最优平稳（随机）策略，当且仅当𝒫是s-矩形的；都存在一致最优平稳确定性策略，当且仅当𝒫是sa-矩形的。反例方面，给出了一个简单的r-矩形实例，其最优策略必须依赖历史而不能平稳；在模糊厌恶框架下，CVaR、VaR、熵风险度量等常用准则以及多模型、软稳健MDP均被排除，只有在纯悲观（本质上确界）或纯乐观（本质下确界）情形下才可能获得一致最优平稳策略。

### 四、结论（Conclusion）
论文完整刻画了保证一致最优平稳策略存在的不确定集类别与风险度量类别，即矩形不确定集配合完全悲观/乐观准则构成该性质成立的边界；超出这一边界后，必须放弃“对所有初始分布同时最优的平稳策略”这一要求。可行的替代方向包括允许最优平稳策略依赖初始分布，或采用基于充分统计量、通过状态增广实现的非平稳一致最优策略，这意味着需要新模型与新求解技术。

### 五、方法论与关键技术细节
关键设定包括有限状态与动作空间、折扣因子γ∈[0,1)、凸紧不确定集、|A|≥2，且等价性中的充分条件要求结论对任意奖励函数r(s,a,s′)与折扣因子同时成立以避免平凡情形；一致最优性定义为对任意初始分布μ均达到sup_π inf_P μᵀV^{π,P}，定理区分随机平稳（s-矩形）与确定性平稳（sa-矩形）。必要性方向的证明依赖对任意非矩形不确定集构造特定奖励来制造非平稳最优的实例，属存在性反例而非显式算法；若将奖励限制为仅依赖(s,a)（不依赖s′），r-矩形、sr-矩形等非s-矩形类也可充分，但此时难以得到必要条件。局限性还包括未给出近似意义下的稳定性保证、未涉及基于样本的估计误差与求解复杂度，且模糊厌恶部分依赖律不变性与温和单调连续性假设。
