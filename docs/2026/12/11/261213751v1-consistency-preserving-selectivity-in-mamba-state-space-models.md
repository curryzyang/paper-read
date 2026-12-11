# Consistency-Preserving Selectivity in Mamba State Space Models

- 区域：速读区
- 排名：4
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Haojie Liu, Zihan Lin
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13751v1) · [PDF](https://arxiv.org/pdf/2612.13751v1)

## TLDR
The paper proves an \(O(\Delta)\) consistency–selectivity barrier for one-gate two-endpoint selective state-space recurrences and introduces CPS-Mamba, a consistency-preserving selective discretization that attains the maximal selectivity scale while preserving second-order convergence and matching Mamba-3 in language-modeling experiments.

## Abstract
Selective state space models couple continuous-time dynamics with data-dependent discretization. We show that, for a one-gate two-endpoint selective recurrence, a uniform cubic local defect holds if and only if the endpoint weight remains within \(O(Δ)\) of the midpoint, implying a sharp \(O(Δ)\) consistency--selectivity barrier. We introduce Consistency-Preserving Selective Discretization and CPS-Mamba, whose shared gate attains this maximal selectivity scale while preserving global second-order convergence. The same scalar-gated family cannot achieve uniform local error \(O(Δ^4)\) over a sufficiently rich forcing class. Numerical tests recover the predicted convergence orders and the law \(p(α)=\min\{2,1+α\}\). In controlled language-modeling experiments with approximately 78M parameters and 100M training tokens, CPS-Mamba remains at practical parity with Mamba-3 and outperforms the nonselective fixed-midpoint baseline in all three seeds.
