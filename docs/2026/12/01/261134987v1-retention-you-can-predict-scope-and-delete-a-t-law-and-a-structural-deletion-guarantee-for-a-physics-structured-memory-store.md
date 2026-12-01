# Retention You Can Predict, Scope and Delete: a $(μ,γ,T)$ Law and a Structural Deletion Guarantee for a Physics-Structured Memory Store

- 区域：速读区
- 排名：6
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Pratik Jawahar, Riccardo Maggioni, Jonas Petersen, Matteo Cozzi, Gian-Alessandro Lombardi, Marek Gajewski, Camilla Mazzoleni, Federico Martelli, Maurizio Pierini
- 机构：ETH Zurich, CERN, Forgis AG
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34987v1) · [PDF](https://arxiv.org/pdf/2611.34987v1)

## TLDR
The paper shows that a physics-structured memory store governed by damped Hamiltonian latent dynamics has retention predictably set by spectral mass, damping, and temperature—yielding a non-monotonic V-curve half-life and scoped local “memory vaults”—and supports exact structural deletion that leaves the store byte-identical to one that never held the item.

## Abstract
Deployed memory systems enforce retention with explicit bookkeeping: decay factors, expiry timestamps, or learned forget gates decide when an entry expires. However, these rules do not specify the rate at which a stored value degrades, how tuning a retention parameter changes that rate, or what state the store keeps after an item is removed. In this work, we treat forgetting as a dynamical property of a memory store built as a Latent Dynamics Model, in which a damped symplectic step of a learned Hamiltonian advances the latent state. A computable budget of three variables then sets retention: the stored direction's spectral mass $μ$, the damping $γ$, and the temperature $T$. We show three properties. First, the retention dial has a computable critical point: the half-life is non-monotonic in friction and forms a V-curve minimized near $γ_{\rm crit}\approx2\varepsilonμ$, the small-step limit of the exact critical point; on learned units the measured minima sit at $\approx0.90\,γ_{\rm crit}$. The curve spans approximately 11 orders of magnitude in $μ^2$ and holds for both designed and emergent (learned-MLP) units. Second, retention can be scoped: at $T>0$, friction preserves memory while temperature erases it, so a local friction hole acts as a memory vault, with a $107.77\pm4.78\times$ retention factor on designed units. Third, removal is structural: under canonical \citet{blelloch_strongly_2007} placement, store-level deletion is exact. Under stated operational conditions, the store after deletion is byte-identical to a store that never held the item, on a designed, non-learned 3-dimensional datastore at capacities 8--64.
