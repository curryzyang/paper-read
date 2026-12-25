# Dynamic Bid Pricing Approach for Parcel Admission and Capacity Management in Smart Locker Networks

- 区域：速读区
- 排名：10
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Shahryar Moradi, Antoine Sauré, Jonathan Patrick
- 机构：University of Ottawa
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39948v1) · [PDF](https://arxiv.org/pdf/2612.39948v1)

## TLDR
This paper develops a scalable dynamic bid-price policy, derived from a fluid relaxation and distilled into interpretable decision rules, for parcel admission, locker placement, and intra-locker relocation in smart locker networks under stochastic demand and pickups, outperforming benchmark policies while scaling to realistic urban networks.

## Abstract
Parcel lockers can reduce last-mile delivery costs, but their effectiveness depends on managing limited, reusable compartment capacity under stochastic demand and uncertain pickup behavior. We study a dynamic parcel-locker capacity-management problem where a delivery company decides which requests to accept, where and when to place accepted parcels, and whether to relocate placed parcels between compatible compartments within the same locker. Requests differ by service class, parcel size, and customer preference profile (first-choice and backup lockers), with hard delivery deadlines. We formulate this as an infinite-horizon discounted Markov decision process with stochastic pickups. For scalability, we develop a dynamic bid-price policy (DBP) derived from a finite-horizon deterministic fluid relaxation, whose dual values guide admission, placement, and relocation decisions. We also develop an approximate linear programming (ALP) approach, using its approximate optimal policy (AOP) as a benchmark and its adjusted coefficients to build an AOP-inspired heuristic (H-AOP). In a small base instance, DBP outperforms AOP, H-AOP, myopic optimization, and rule-based heuristics, achieving profit within 5.2% of an upper bound. To improve interpretability, we distill DBP into shallow decision-tree rules trained on one million simulated days; these agree with DBP on 98%, 93%, and 99% of admission, relocation, and placement decisions, respectively, achieving statistically indistinguishable profit at base demand. Sensitivity analyses highlight backup-locker flexibility as the main profit driver. Finally, on a realistic urban network modeled after NYC LockerNYC (GoLocker) data where ALP is intractable, DBP scales effectively and earns the highest average profit.
