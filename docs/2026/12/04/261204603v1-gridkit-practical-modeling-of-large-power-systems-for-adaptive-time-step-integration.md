# GridKit: Practical Modeling of Large Power Systems for Adaptive Time Step Integration

- 区域：速读区
- 排名：4
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Luke Lowery, Bart Szymanowski, Jongoh Baek, Nicholson Koukpaizan, Kaleb Brunhoeber, Philip Fackler, Adam Birchfield, Slaven Peles
- 机构：Texas A&M University, Oak Ridge National Laboratory
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04603v1) · [PDF](https://arxiv.org/pdf/2612.04603v1)

## TLDR
GridKit introduces smoothed, solver-agnostic, component-based phasor dynamic models that enable off-the-shelf adaptive time-step integrators such as SUNDIALS IDA to simulate large power systems efficiently, achieving validated results and significant speedups (e.g., ~10× over commercial tools) on cases like WECC240 and ACTIVSg2000.

## Abstract
Transients on the time scale of inverter-based controls are of interest as the grid experiences a rapid growth of large loads. As a consequence, the wider frequency bandwidth in transient simulations exposes a broad range of dynamics that scale poorly with fixed timestep integration methods. In this work, we demonstrate that off-the-shelf numerical integrators, such as IDA from SUNDIALS high performance computing (HPC) library, can accelerate phasor dynamics simulations for large power systems using the proposed methods. We develop a practical, scalable approach to adaptive timestep simulation via smoothed phasor dynamics models compatible with continuous nonlinear numerical integrators. Validation against PowerWorld on synthetic test cases such as WECC240 and ACTIVSg2000 confirms the correctness of the implementation. Using a solver-agnostic system model and an extensible, component-based approach, we demonstrate that the proposed methods achieve significant performance gains compared to commercial tools.
