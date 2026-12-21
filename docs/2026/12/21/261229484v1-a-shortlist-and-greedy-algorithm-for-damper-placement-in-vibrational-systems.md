# A shortlist-and-greedy algorithm for damper placement in vibrational systems

- 区域：速读区
- 排名：6
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Ivica Nakić, Ninoslav Truhar
- 机构：Josip Juraj Strossmayer University of Osijek, University of Zagreb
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29484v1) · [PDF](https://arxiv.org/pdf/2612.29484v1)

## TLDR
The paper proposes a two-phase shortlist-and-greedy algorithm that ranks damper positions using a closed-form marginal Lyapunov-trace reduction and then greedily selects positions and viscosities, achieving near-exhaustive damping reductions at a fraction of the cost and without solving full Lyapunov equations.

## Abstract
We consider the simultaneous optimization of the positions and viscosities of dampers in a vibrational system, minimizing the trace of the solution of an associated Lyapunov equation. The problem combines a combinatorial choice of positions with a continuous optimization of viscosities and is too expensive to solve exhaustively.
  We develop a two-phase algorithm. The first phase builds a shortlist of candidate positions by ranking each position through a closed-form formula for the marginal reduction of the Lyapunov trace under a rank-one damping update, enriched by a cheap amplitude criterion and compactified using the positions' coordinates. The second phase selects dampers from the shortlist by a greedy procedure based on the same formula, together with a trace-free coherence heuristic for strings.
  We verify the near-submodularity of the optimized reduction numerically, which supports the classical $1-1/e$ approximation guarantee of the greedy. Experiments on vibrating strings, a mass--spring truss, and a planar frame with Rayleigh damping show that the pipeline attains essentially the same reductions as a direct exhaustive optimization --- the loss is at most $3$ percentage points on the small systems where exhaustive search is feasible --- and comes within $1.5$ percentage points of the Tambača--Truhar algorithm on strings, at a small fraction of the cost and without ever solving a full Lyapunov equation.
