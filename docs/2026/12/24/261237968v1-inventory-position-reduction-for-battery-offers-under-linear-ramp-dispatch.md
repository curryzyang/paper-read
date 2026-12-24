# Inventory-Position Reduction for Battery Offers Under Linear-Ramp Dispatch

- 区域：速读区
- 排名：14
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Fanxing Ning, Jianguo Zhu
- 机构：The University of Sydney
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37968v1) · [PDF](https://arxiv.org/pdf/2612.37968v1)

## TLDR
The paper proposes an inventory-position reduction that collapses battery offer optimization under linear-ramp settlement to a single state based on stored energy after a hypothetical ramp to zero, pricing ramp-settled energy using current and next expected prices; it is exact under specified conditions and, in a 1004-day NEM simulation, earns 7.0% more profit than step valuation while matching two-dimensional dynamic programming with a median 81% reduction in computing time.

## Abstract
A battery in Australia's National Electricity Market ramps linearly to a new power target every 5 min and is settled on the energy under the ramp, so half of each target's energy settles at the next interval's price. Step valuation treats each target as constant power over its interval and prices this energy at the current price; dynamic programming needs the present power as a second state variable to price it correctly. This paper proposes the inventory-position reduction, which replaces both state variables by the stored energy left after a hypothetical linear ramp to zero and prices each target at a weighted mean of its own price and the next expected price. The reduction is exact when no feasible ramp crosses zero and the feasible targets depend on power only through this position. Otherwise, on a fixed price path, a linear program plus a dual-based reversal premium bounds the physical optimum. Closed-form switching prices show how the next price shifts the offer threshold between targets. In a 1004-day simulation, the reduction earns 7.0% more profit than step valuation in the four mainland regions and is noninferior to two-dimensional dynamic programming with a median of 81% less computing time.
