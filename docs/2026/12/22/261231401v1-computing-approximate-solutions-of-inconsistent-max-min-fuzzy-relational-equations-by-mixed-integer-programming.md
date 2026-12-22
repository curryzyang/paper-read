# Computing Approximate Solutions of Inconsistent Max-Min Fuzzy Relational Equations by Mixed-Integer Programming

- 区域：速读区
- 排名：5
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Ismaïl Baaj
- 机构：Université Paris--Panthéon--Assas
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31401v1) · [PDF](https://arxiv.org/pdf/2612.31401v1)

## TLDR
The paper characterizes admissible error-bound vectors to derive exact MILP and convex MIQP formulations for \(L_1\) and \(L_2\) approximate solutions of inconsistent max–min fuzzy relational equations, extends the results to min–max systems, and demonstrates improved MIQP performance on synthetic data.

## Abstract
We study how to compute approximate solutions of inconsistent systems of max--min fuzzy relational equations with respect to the $L_1$ and $L_2$ norms using mixed-integer programming. We assign one error bound to each equation and collect these bounds into a vector. We call this error-bound vector admissible if there exists a right-hand side vector that defines a consistent max--min system with the original matrix and satisfies the prescribed componentwise error bounds relative to the original right-hand side vector. We characterize admissibility and, for every admissible error-bound vector, we explicitly construct such a right-hand side vector and a solution of the resulting consistent system. We also identify, for each equation, column indices that can be discarded from the admissibility criterion. This allows us to reformulate the $L_1$ and $L_2$ approximation problems as equivalent optimization problems over the set of admissible error-bound vectors. We show that the set of admissible error-bound vectors is a finite union of non-empty compact polytopes, and we describe their structure. We then derive an exact mixed-integer linear representation of this set, yielding an exact mixed-integer linear program (MILP) for the $L_1$ problem and an exact mixed-integer quadratic program (MIQP) with a convex quadratic objective for the $L_2$ problem. The results extend to min--max systems, and computational experiments on synthetic data show improved performance of the proposed MIQP formulation compared with two existing formulations on the tested instances.
