# A Near-Linear-Time Solver for Bilevel Congestion Network Design via Directed Nonlinear Laplacian Flow

- 区域：精读区
- 排名：1
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Oren E. Livne
- 机构：Pine Birch Analytics
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08015v1) · [PDF](https://arxiv.org/pdf/2612.08015v1)

## TLDR
The paper introduces a near-linear-time solver for bilevel congestion network design by reformulating directed user equilibrium as a nonlinear Laplacian flow whose Newton Jacobian remains a symmetric graph Laplacian, enabling near-linear forward equilibrium and adjoint sensitivity solves via a smoothing homotopy and algebraic multigrid, scaling to large irregular networks and extending to multicommodity logit stochastic user equilibrium.

## Abstract
Bilevel traffic network design-optimizing tolls or capacities over a lower-level user equilibrium-is nonconvex and NP-hard. Every practical method needs, at each outer step, an equilibrium solve plus an equilibrium sensitivity; the sensitivity has been near-linear in the number of design variables since Tobin and Friesz (1988), but computing it requires factorizing the equilibrium Jacobian, which grows superlinearly, capping exact design near a hundred links versus metropolitan-scale forward assignment. We remove that bottleneck. The directed user equilibrium with separable costs is a source-form nonlinear Laplacian flow (NLF) $Bρ(B^\topφ-τ)=d$ whose Newton Jacobian, despite the one-sided rectified edge law, remains a symmetric weighted graph Laplacian on the active subgraph. Both the forward equilibrium and the adjoint design gradient reduce to near-linear-time Laplacian solves via a smoothing homotopy. On Sioux Falls, NLF matches Frank-Wolfe and finite-difference sensitivities, and toll design matches the best marginal-cost toll. Confirmed on $96$ real irregular graphs up to $6\times10^6$ arcs, NLF's wall-clock scales near-linearly while direct factorization scales superlinearly and exhausts memory at scale; NLF wins beyond about $10{,}000$ arcs. The advantage is specific to poorly-separable networks; on near-planar road networks, nested dissection is already near-optimal. We extend the framework to multicommodity logit stochastic user equilibrium, solved by a block-diagonal preconditioner in single- to low-double-digit iterations, with the adjoint returning all toll gradients in one solve; on Sioux Falls and Anaheim, destination-bundled design cuts total system travel time by $7.7$-$13.1\%$.


## 精读解读（中文）
### 一、研究动机
双层交通网络设计（如收费或容量优化）需在每个外层迭代求解下层用户均衡及其灵敏度，问题非凸且NP难；自Tobin–Friesz以来灵敏度对设计变量数近线性，但计算仍需对均衡Jacobian做超线性增长的直接稀疏分解，使精确设计常止步于约百条链路，而前向分配已达都市规模，核心瓶颈是线性代数可扩展性。

### 二、技术方案（Method）
将可分离成本的有向用户均衡写成源形式非线性Laplacian流 Bρ(B^Tφ−τ)=d，其中边律为带死区的整流形式；证明其Newton Jacobian在活跃弧子图上仍是对称半正定加权图Laplacian，有向性只决定哪些弧活跃。采用阻尼弦Newton，每个线性化系统交给近线性Laplacian引擎（LAMG+，可用AC替换）求解，并用softplus死区宽度δ的平滑同态从δ0≈0.5 tbar按0.85几何比降到约8e-9 tbar，每层建一次AMG层次并冻结，最后在精确边律上polish；设计梯度用同一Laplacian算子的伴随一次求解，再做投影梯度下降。多商品logit随机用户均衡扩展为耦合块系统，用块对角预条件子求解，伴随一次返回全部收费梯度。

### 三、结果（Result）
在Sioux Falls上NLF与Frank–Wolfe均衡一致到1e-11，伴随灵敏度与有限差分相符，收费设计与最优缩放边际成本收费接近；在96个真实不规则图、最多6×10^6条弧上，NLF墙钟时间近线性增长，直接分解呈超线性并在大尺度耗尽内存，约10,000条弧以上NLF占优。多商品扩展在Sioux Falls和Anaheim的目的捆绑设计中使总系统出行时间降低7.7%–13.1%，块对角预条件Newton系统在1至低双位数迭代内收敛；但近平面道路网络上嵌套剖分已近最优，NLF优势限于可分性差的网络。

### 四、结论（Conclusion）
该工作把有向用户均衡及伴随灵敏度都归约为近线性Laplacian求解，消除了双层网络设计中内层直接分解的超线性瓶颈，使精确设计可扩展到大规模不规则网络。其贡献是方法论上的可扩展求解器，主要适用于自利路由、覆盖网络等poorly separable拓扑，而非替代近平面道路网络上的直接法；跨设计步复用单一层次、去平坦近零模等仍是开放问题。

### 五、方法论与关键技术细节
实验含Sioux Falls、Anaheim及96个真实不规则图（至6×10^6弧），采用BPR延迟和τ≥0收费，活跃弧ρ'=1/t'>0、非活跃弧为0；用ε=1e-12 max ρ'作地板避免Jacobian奇异但条件数可达约1e12。平滑同态每个δ层一次AMG setup，setup数按图规模有界但与条件数相关；中间层可松解到约1e-3供设计使用，语料中位残差8×10^-5，极端枢纽图约1e-3，精确polish在残差停滞时自适应重建层次。局限包括近平面网络无优势、活跃集deflation和单一层次复用未解决、去平坦模polish留作未来工作。
