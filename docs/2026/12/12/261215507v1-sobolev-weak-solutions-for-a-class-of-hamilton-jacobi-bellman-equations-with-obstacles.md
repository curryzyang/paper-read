# Sobolev Weak Solutions for a Class of Hamilton--Jacobi--Bellman Equations with Obstacles

- 区域：精读区
- 排名：2
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Juan Li, Qingmeng Wei, Qi Zhang
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15507v1) · [PDF](https://arxiv.org/pdf/2612.15507v1)

## TLDR
The paper develops a Sobolev weak-solution theory for HJB obstacle equations arising from reflected stochastic control, characterizing solutions by a Sobolev value function plus a contact Radon measure and proving regularity, probabilistic representation via BSDEs, and uniqueness.

## Abstract
We establish a Sobolev theory for a class of Hamilton--Jacobi--Bellman (HJB) obstacle equations arising from stochastic recursive control problems with reflection. Assuming that the diffusion coefficient is independent of the control variable, we formulate a Sobolev weak solution as a pair $(W,κ)$, where $W$ is a Sobolev function and $κ$ is a positive Radon measure supported on the contact set. The measure $κ$ encodes the effect of the obstacle in the Sobolev formulation.
  Two main issues arise in establishing such a Sobolev characterization.The first is to prove the Sobolev regularity of the value function in the presence of both control optimization and eflection. The second is to identify the positive Radon measure appearing in the Sobolev formulation and to provide its probabilistic interpretation. To address the first issue, we develop a two-step approximation scheme combining penalization of the obstacle with smoothing of the penalized control problem, which yields the Sobolev regularity of the value function. We further construct the associated Radon measure as a weak limit of the penalization measures. To address the second issue, we derive a BSDE representation of the value function and its spatial gradient along stochastic flows. Under open-loop controls, the drift becomes a random field, so the stochastic-flow analysis is carried out for SDEs with random coefficients. The reflection component of the increasing process in the resulting BSDE representation provides a probabilistic characterization of $κ$, thereby identifying the correspondence between reflection in the stochastic control problem and the contact measure in the HJB obstacle equation. Finally, we prove that the solution pair $(W,κ)$ is unique within the class of Sobolev weak solutions satisfying the stochastic-flow representation.


## 精读解读（中文）
### 一、研究动机
该类带障碍的HJB方程来源于带反射的随机递归控制问题，经典解需要过强的系数与数据正则性，而粘性解框架虽自然但缺少Sobolev弱解理论及障碍接触测度的概率刻画，因此需要建立可解释接触项的弱解理论。

### 二、技术方案（Method）
在扩散系数与控制变量无关的假设下，将Sobolev弱解定义为二元组(W,κ)：W为Sobolev函数，κ为支撑于接触集的正Radon测度。技术上先对障碍做惩罚并对惩罚后的控制问题做平滑，构造两步逼近以获得值函数的Sobolev正则性；再取惩罚测度的弱极限构造κ。随后沿随机流推导值函数及其空间梯度的BSDE表示；由于采用开环控制，漂移为随机场，需在随机系数SDE框架下做随机流分析，并用所得BSDE中增过程的反射分量刻画κ。

### 三、结果（Result）
论文证明了带控制优化与反射的值函数具有相应Sobolev正则性，构造出弱解对(W,κ)，其中κ是惩罚测度的弱极限且由RBSDE的反射分量给出概率表示；由此建立随机控制中的反射与HJB障碍方程中接触测度之间的对应，并在满足随机流表示的Sobolev弱解类中证明(W,κ)的唯一性。

### 四、结论（Conclusion）
该工作为带障碍的HJB方程提供了Sobolev弱解框架，把障碍项统一为接触集上的正Radon测度，并给出其反射型BSDE概率解释和唯一性，从而在经典解与粘性解之外建立了可用于随机递归控制问题的弱解理论。

### 五、方法论与关键技术细节
关键假设是扩散系数不依赖控制；弱解需满足Sobolev正则性且κ支撑于接触集。证明依赖障碍惩罚与惩罚问题平滑的两步逼近、惩罚测度的弱极限、开环控制下随机系数SDE的随机流分析及RBSDE表示；唯一性限制在具有随机流表示的弱解类中。该理论主要是存在唯一性与正则性结果，不提供数值误差或收敛率，且其适用范围受扩散系数控制无关及相应可积性/正则性假设约束。
