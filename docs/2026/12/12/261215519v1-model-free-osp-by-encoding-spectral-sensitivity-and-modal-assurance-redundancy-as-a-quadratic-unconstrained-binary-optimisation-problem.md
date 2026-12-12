# Model-Free OSP by Encoding Spectral Sensitivity and Modal Assurance Redundancy as a Quadratic Unconstrained Binary Optimisation Problem

- 区域：速读区
- 排名：6
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Pranjal Tamuly, Enrique Garcia Macias, Filippo Ubertini, Stefano Ubertini
- 机构：University of Granada, University of Tuscia, University of Perugia
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15519v1) · [PDF](https://arxiv.org/pdf/2612.15519v1)

## TLDR
The paper proposes a model-free, data-driven optimal sensor placement framework that encodes spectral sensitivity (integrated Welch PSD) and spectral redundancy (Spectral Modal Assurance Criterion) into a single QUBO solved by simulated annealing, eliminating finite-element models and mode-shape extraction while matching exhaustive optima on benchmark cases.

## Abstract
Optimal sensor placement (OSP) for structural health monitoring requires selecting a small subset of measurement locations from a large candidate pool, yielding a combinatorial task whose number of possible configurations grows exponentially with pool size. Many established methods rely on greedy, non-backtracking selection strategies that may converge to local optima and may require a calibrated finite-element model. To alleviate these limitations, this paper formulates OSP as a Quadratic Unconstrained Binary Optimisation (QUBO) problem encoding two complementary data-driven objectives into a single symmetric matrix: spectral sensitivity, quantified by the integrated Welch power spectral density, and spectral redundancy, measured via a Spectral Modal Assurance Criterion (SMAC). The resulting QUBO is solved by classical Simulated Annealing (SA) with swap-based cardinality enforcement. The framework is tested on a planar truss, a three-dimensional shear building, and experimental data from a grandstand testbed. The results show that the proposed QUBO+SA matches the exhaustive optimum on the two benchmarks where brute-force verification is feasible and attains the lowest QUBO cost among all competing methods on the shear building, where exhaustive search is intractable. Furthermore, the proposed formulation is successfully validated using non-synchronous roving measurements, relaxing the need for a fully simultaneous sensor acquisition array, which is often impractical in large-scale civil structures. Overall, the proposed framework eliminates the need for finite-element models and mode-shape extraction, offering a unified data-driven methodology for identifying high-quality sensor configurations across large candidate sensor pools.
