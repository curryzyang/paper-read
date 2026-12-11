# Distributed Unscented Kalman Filter (UKF) based navigation for absolute state estimation in multi-spacecraft formation

- 区域：速读区
- 排名：5
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Mattia Li Vigni, Simone Servadio
- 机构：Iowa State University, Politecnico di Torino
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13722v1) · [PDF](https://arxiv.org/pdf/2612.13722v1)

## TLDR
This paper proposes a distributed Unscented Kalman Filter navigation architecture for a master–slave satellite constellation, where masters estimate their absolute states from absolute measurements and slaves use relative measurements to estimate their absolute states, with Monte Carlo simulations validating consistent, convergent, and accurate state estimation under nonlinear two-body dynamics.

## Abstract
This paper examines navigation techniques in a satellite constellation through Unscented Kalman Filter-based (UKF) state estimation. A master-slave configuration is used, in which master satellites determine their absolute states with absolute measurement, and slaves measure their relative states with respect to masters. The UKF exploits nonlinear two-body dynamics and handles measurement nonlinearities. Monte Carlo simulations with 1,000 samples demonstrate filter consistency and convergence, yielding accurate absolute-state estimates for both master and slave spacecraft
