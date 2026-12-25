# Numerical integration of geodesic shooting equations for invariant Sobolev metrics on curve and surface spaces

- 区域：速读区
- 排名：3
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Samundra Regmi, Emmanuel Hartman, Andreas Mang, Nicolas Charon
- 机构：University of Houston, Tufts University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39879v1) · [PDF](https://arxiv.org/pdf/2612.39879v1)

## TLDR
This paper proposes a unified, mesh-based numerical framework for computing geodesics under invariant Sobolev metrics on curve and surface spaces by discretizing the Hamiltonian geodesic equations, solving the initial value problem with suitable time integrators, deriving a geodesic shooting scheme for the boundary value problem, and extending these methods to approximate parallel transport.

## Abstract
In this work, we address the issue of numerically computing geodesics in the shape space of parametrized curves and surfaces when equipped with an invariant Sobolev metric. This family of Riemannian metrics has a long standing history, notably in the field of shape analysis, and has played an important role in multiple applications to areas such as computer vision, computational anatomy or shape optimization. Despite significant advances on the mathematical study of these metrics' properties and of their corresponding geodesics, there has been comparatively less work on numerical aspects. Most of the proposed approaches for integrating the initial value problem associated to the geodesic equations have been derived from the principles of discrete geodesic calculus. They typically require solving high-dimensional nonlinear systems of equations at each time step, which can become computationally expensive and possibly unstable in high sampling regimes. While parametric representations (Fourier, splines, ...) have been considered to alleviate this issue, it limits generality and flexibility. The approach we propose instead directly operates over curve or surface meshes, by relying on the discrete Hamiltonian geodesic equations, whose solutions can then be obtained via adequate time integrators. Beyond solving the initial value problem, we derive a geodesic shooting scheme for the boundary value problem. We also illustrate how these methods can further be used to approximate parallel transport in shape spaces. Extensive numerical experiments on curve and surface data are provided as empirical validation for each of the proposed schemes.
