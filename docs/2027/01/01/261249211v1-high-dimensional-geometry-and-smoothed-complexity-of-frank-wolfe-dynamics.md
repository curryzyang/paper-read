# High-Dimensional Geometry and Smoothed Complexity of Frank--Wolfe Dynamics

- 区域：速读区
- 排名：10
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Tobias Harks, Joscha Prochno
- 机构：University of Passau
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49211v1) · [PDF](https://arxiv.org/pdf/2612.49211v1)

## TLDR
This paper shows that while the Frank–Wolfe convergence constant can be arbitrarily large in the worst case, small independent Gaussian perturbations of the generating points yield polynomial smoothed complexity in \(d,m,1/\sigma,1/\delta\), and for random Gaussian polytopes with \(m=\lceil\lambda d\rceil\) this constant is of order \(\sqrt d\) and connects Frank–Wolfe dynamics to random sections of the crosspolytope and Gelfand numbers.

## Abstract
Let $K$ be the convex hull of $m$ points in $\mathbb{R}^d$. For a variational inequality on $K$, each call to the Frank-Wolfe linear minimization oracle can be implemented by comparing $m$ inner products. How many calls suffice to attain a prescribed accuracy? For a strongly monotone linear operator $x\mapsto Ax$ and step sizes $1/(k+1)$, the distance of the $k$th iterate to the solution is at most $C/k$, uniformly in the starting point and the choice of linear minimizers. The least such $C$ can be arbitrarily large even for triangles of diameter one.
  Motivated by this worst-case behavior, we study the smoothed complexity of Frank-Wolfe dynamics. To this end, we fix $A$ before sampling and perturb $m\ge d+1$ arbitrary points in the Euclidean unit ball by independent $N(0,σ^2\mathrm{id}_d/d)$ vectors, where $0<σ\le1$. For fixed operator bounds and every deterministic choice of the original points, with probability at least $1-δ$ the least such $C$ is bounded by a polynomial in $d,m,1/σ,1/δ$ that is independent of these points. For symmetric $A$ the bound is also polynomial in its condition number.
  For the convex hull of the $m=\lceilλd\rceil$ independent $N(0,\mathrm{id}_d/d)$ columns of a matrix $X$, $λ>2$, we relate $C$ to a classical problem in asymptotic geometric analysis. With probability at least $1-e^{-cd}$, $C$ has order $\sqrt d$ and is comparable to the reciprocal of the Euclidean radius of the random section $\mathbb{B}_1^m\cap\ker X$ of the crosspolytope. This radius is comparable to the Gelfand number $c_{d+1}(\mathrm{id}:\ell_1^m\to\ell_2^m)$, the minimum over central sections of codimension $d$.
  On the same event every vertex oracle gives error of order $1/\sqrt k$ for $1\le k\le d$ and returns $Θ(\min\{k,d\})$ distinct vertices in every block of $k$ consecutive calls, for all $k\ge1$.
