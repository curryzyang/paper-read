# Online Conformal Risk Control with Regret Guarantees via Constrained Online Optimization

- 区域：精读区
- 排名：4
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Christopher Yeh, Natalia Zhang, Yisong Yue, Adam Wierman
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35662v1) · [PDF](https://arxiv.org/pdf/2612.35662v1)

## TLDR
This paper reframes online conformal risk control as constrained online optimization to simultaneously optimize decision quality—measured by sublinear decision regret—and maintain long-run safety guarantees, extending to monotone/discontinuous losses and CVaR-type risk measures.

## Abstract
We study online decision-making under conformal risk constraints, where decisions must remain safe despite potentially adversarial distribution shift. Existing online conformal prediction and online conformal risk control methods provide long-run guarantees on miscoverage or a safety loss, but generally do not account for the quality of the decisions used to achieve them. We introduce an explicit objective for decision quality and characterize performance by regret on this objective, which we call decision regret. Our key perspective is to optimize decision quality while treating risk control as a constraint, connecting online conformal risk control to constrained online optimization and yielding simultaneous sublinear decision regret and long-run safety guarantees for convex decision and safety losses. We further develop algorithms for monotone, potentially discontinuous safety losses, including indicator-type losses common in conformal prediction, and show that the resulting decision-regret and safety guarantees extend to optimized certainty equivalent risk measures such as conditional value-at-risk (CVaR). Experiments across several online decision-making tasks show that explicitly optimizing decision quality can substantially reduce cost while maintaining long-run risk control.


## 精读解读（中文）
### 一、研究动机
现有在线共形预测与在线共形风险控制方法虽能保证长期误覆盖率或安全损失，但通常只围绕安全反馈调整决策，不显式考虑达到安全所需的决策质量，因此在对抗性分布漂移下可能产生过高的决策成本，甚至出现线性决策遗憾。本文因此研究在长期共形风险约束下同时优化决策质量的问题，目标是相对一个安全的固定事后决策实现次线性遗憾，并保持长期安全风险受控。

### 二、技术方案（Method）
将问题建模为带长期风险约束的在线决策：每轮学习者选择决策λ_t∈Λ，随后环境揭示决策成本ℓ_t与安全损失L_t，目标是在经验安全风险不超过α+o(1)的同时最小化对安全比较器类的静态决策遗憾。方法核心是把在线共形风险控制视为约束在线优化，将安全风险控制作为约束、决策质量作为目标；对凸且Lipschitz的安全损失，归约到带对抗约束的约束在线凸优化并复用相关算法，同时允许比较器在最多v(T)轮违反安全约束；对单调但可能不连续的安全损失（包括共形预测中的指示型0-1损失）设计新的在线算法；进一步通过元算法在更严格可行性假设下消除安全差距，并将保证扩展到优化确定性等价风险度量（如CVaR），其中还包括在线学习OCE变分阈值的元算法。

### 三、结果（Result）
在单调、可能不连续的安全损失下，算法同时取得O(√(T(v(T)+1)))的决策遗憾和O(√((v(T)+1)/T))的安全差距；在凸Lipschitz安全损失下，归约方法取得O(√T(1+v(T)))的决策遗憾和Õ(T^{-1/2})的安全差距，所提元算法在更严格可行性假设下可保持次线性决策遗憾并实现零安全差距。三个在线序列决策任务的实验表明，显式优化决策质量的方法相较仅关注安全的基线可显著降低决策成本，同时维持长期风险控制。

### 四、结论（Conclusion）
论文表明，将在线共形风险控制重新表述为“以风险控制为约束、以决策质量为优化目标”的约束在线优化问题，可以在对抗性决策成本与安全损失下同时获得次线性决策遗憾和长期安全保证。该视角不仅统一并扩展了凸安全损失下的在线共形风险控制，还覆盖单调不连续和指示型安全损失，并可推广到CVaR等风险度量，为安全关键场景中兼顾安全性与决策效率提供了理论与算法基础。

### 五、方法论与关键技术细节
关键设定包括决策域Λ为紧凸集、决策成本与安全损失可逐轮对抗性变化且不依赖分布或可交换性假设、比较器类可限制为安全固定决策，并用v(T)刻画比较器最多违反安全约束的轮数。安全目标以经验风险衡量，平均风险与CVaR等OCE风险度量均可覆盖，且OCE情形需在线学习变分阈值。实现上，凸Lipschitz情形依赖约束在线凸优化及对偶/投影类更新思路，单调不连续情形需专门算法处理指示型损失，元算法用于收紧安全差距；理论结果为次线性遗憾与渐近消失安全差距。局限性在于部分最优保证依赖凸性、Lipschitz性或更严格可行性假设，较一般的非凸/非Lipschitz安全损失未必直接适用，且实验仅覆盖三个任务。
