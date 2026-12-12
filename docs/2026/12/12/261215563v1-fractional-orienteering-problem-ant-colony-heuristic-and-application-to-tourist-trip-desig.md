# Fractional Orienteering Problem: Ant Colony Heuristic and Application to Tourist Trip Desig

- 区域：速读区
- 排名：7
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Ondřej Sokol, Vladimír Holý
- 机构：Prague University of Economics and Business
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15563v1) · [PDF](https://arxiv.org/pdf/2612.15563v1)

## TLDR
The paper introduces a fractional orienteering problem that maximizes the ratio of time spent at visited nodes to travel time, formulates it as an integer linear fractional program solvable via the Charnes–Cooper transformation, and develops an ant colony heuristic for larger instances with an application to tourist trip design.

## Abstract
We consider a variant of the orienteering problem that seeks to maximize the ratio of the total time spent at visited nodes to the total travel time. Since the objective function is expressed as a ratio of two linear functions, the problem can be formulated as an integer linear fractional program and subsequently linearized using the Charnes--Cooper transformation. To address larger instances, we develop an algorithm based on the ant colony metaheuristic, which can be applied in practice to efficiently solve the problem. The pheromone-based learning mechanism allows the algorithm to identify beneficial combinations of nodes that may not appear attractive when considered individually, making it particularly well suited to the structure of the problem. Finally, we illustrate the applicability of the model through a real-life example of tourist trip design.
