# Geometry Determines Local Acceleration in Griffin-Lim Phase Retrieval

- 区域：速读区
- 排名：5
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Binh T. Nguyen, Khoa D. Nguyen, Thai Bao Huynh
- 机构：AISIA Research Lab, University of Information Technology, University of Science, Vietnam National University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39866v1) · [PDF](https://arxiv.org/pdf/2612.39866v1)

## TLDR
**TLDR:** The local geometry of Griffin–Lim phase retrieval determines the spectrum of its Jacobian, enabling an exact geometry-optimal AGLA acceleration design, but when the spectrum is unknown, online spectral estimation faces fundamental information limits and checkpoint safeguards, with real-audio experiments showing finite-horizon oracle gains alongside robustness–speed trade-offs.

## Abstract
Acceleration in Griffin-Lim phase retrieval is commonly tuned heuristically, despite substantial instance-to-instance variation in local geometry. We show that this geometry determines the local acceleration problem. At a regular feasible solution, the Griffin-Lim Jacobian is self-adjoint positive semidefinite, with eigenvalues equal to the squared cosines of the principal angles between the signal-consistency subspace and the tangent space of the magnitude manifold. This correspondence turns local acceleration into an explicit spectral design problem and forces an unavoidable radial zero mode, so the realizable transverse interval is $[0, L]$. For the three-parameter AGLA family, we derive the exact modal dynamics of the linearization and solve the minimax spectral-radius problem in closed form. The solution is unique, and the geometry-optimal design achieves a strictly smaller worst-case local factor than optimally tuned FGLA, and hence GLA. When the local spectrum is unknown, acceleration becomes an information problem. We characterize exactly how inaccurate an estimated dominant edge may be while preserving this advantage, show that passive trajectory observations cannot identify spectral directions they do not excite, and give conditions under which trajectory-based Ritz estimates recover the dominant edge. A checkpoint safeguard yields local convergence of the online method without requiring a consistent estimator, in exact arithmetic. Real-audio STFT experiments confirm the geometry-spectrum identity and finite-horizon oracle acceleration on 24 geometries, and reveal a robustness-rate separation: under matched projection budgets, online adaptation improves joint convergence success over tuned NAGLA but not over adaptive restart, and trails both at equal wall-clock time; rollback improves success on difficult noisy initializations.
