# Topological Root Isolation on Spherical Polygons for Exact Circular, Elliptical, and Oblique Cylinder Reconstruction

- 区域：速读区
- 排名：13
- 匹配度：3.1/10
- 来源：arxiv
- 作者：Tolga Özaslan
- 机构：Ankara Yıldırım Beyazıt University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47388v1) · [PDF](https://arxiv.org/pdf/2612.47388v1)

## TLDR
This paper presents a unified, purely geometric and topological framework for exact circular, elliptical, and oblique cylinder reconstruction that confines candidate axes to convex spherical polygons via silhouette convex-hull admissibility, isolates multiple real solutions using Brouwer-degree contour integration with adaptive partitioning, and refines the feasible axis space through multi-point spherical polygon intersection.

## Abstract
Fitting cylindrical surfaces to three-dimensional point sets is a fundamental problem in computational geometry, computer-aided reverse engineering, and solid modeling. Because the unknown axis orientation introduces non-linearity into the surface constraints, existing approaches rely on iterative nonlinear optimization, high-degree polynomial solvers that obscure the underlying geometric structure and incur high computational cost, or geometric heuristics that are valid only in special cases. In this study, we formulate a unified, solely geometric and topological framework for exact minimal and multi-point reconstruction of circular, elliptical, and oblique cylinders. For a minimal five-point set, we first establish a necessary and sufficient convex hull test for silhouette admissibility, which confines all candidate cylinder axes to six interior-disjoint antipodal pairs of convex spherical polygons covering part of the unit sphere. For right circular cylinders, we further show that each feasible spherical region may contain zero, one, or multiple real cylinder solutions, which are detected and isolated through boundary contour integration (Brouwer degree) coupled with adaptive spatial partitioning. Incorporating additional points beyond the minimal set via spherical polygon intersection prunes spurious branches and monotonically contracts the feasible axis search space while always retaining the true axis. Furthermore, because silhouette convexity is invariant under invertible planar affine transformations, the convex hull admissibility criterion and multi-point spherical polygon intersection extend directly to right elliptical cylinders and, by cross-sectional geometric duality, to oblique circular and elliptical cylinders. Finally, we analyze the geometric conditioning and perturbation sensitivity of sampled point sets under slight coordinate noise.
