# Algorithms for Parking and Dispatching Electric Buses

- 区域：速读区
- 排名：3
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Michelle Döring, Lara Kursawe, Jurek Sander, George Skretas
- 机构：University of Potsdam
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15533v1) · [PDF](https://arxiv.org/pdf/2612.15533v1)

## TLDR
The paper formulates the Electric Bus Dispatching Problem, develops modular heuristic algorithms plus an ILP benchmark, and shows on real German depot data that these methods achieve optimal or near-optimal real-time parking and dispatching, with remaining failures driven mainly by arrival–departure mismatches rather than charging or parking capacity limits.

## Abstract
Efficient depot management is essential for reliable public transport operations. It requires the assignment of arriving vehicles to parking positions in real time so that they can later be dispatched to scheduled trips. The transition to electric bus fleets introduces additional operational challenges, as parking decisions must also account for charging infrastructure, battery state of charge, and charging time. Existing approaches address these constraints only partially and have mostly been evaluated only on artificial or relatively small datasets. In this paper, we study the Electric Bus Dispatching Problem (EBDP), whose objective is to minimise the number of scheduled departures that cannot be served by a suitable vehicle. We develop a modular heuristic framework, along with an integer linear programming formulation, to provide benchmark solutions for evaluating heuristic performance. Our algorithms are assessed using real-world operational data from a German public transport company. The proposed heuristics consistently produce optimal or near-optimal solutions. Furthermore, a small number of failures persist even when key resource constraints, such as depot parking capacity and charging rates, are substantially relaxed. Our analysis shows that these failures arise primarily from structural mismatches between vehicle arrivals and departure requirements rather than from physical depot limitations. These findings demonstrate that efficient real-time dispatching algorithms can maintain high service levels in electric bus depots while also providing new insights into the operational factors that limit depot performance.
