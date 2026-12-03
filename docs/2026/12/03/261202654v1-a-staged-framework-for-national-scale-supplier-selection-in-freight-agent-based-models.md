# A Staged Framework for National-Scale Supplier Selection in Freight Agent-Based Models

- 区域：速读区
- 排名：2
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Abdelrahman Ismael, Taner Cokyasar, Yantao Huang
- 机构：Texas A&M University, Argonne National Laboratory
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02654v1) · [PDF](https://arxiv.org/pdf/2612.02654v1)

## TLDR
This paper presents a five-stage, scalable framework that converts national aggregate freight controls into an establishment-level supplier–receiver trade network for U.S. domestic freight agent-based modeling, and demonstrates its use through stability tests and a nearshoring case study.

## Abstract
Freight agent-based models need establishment-level supplier-receiver relationships, but firm-to-firm shipment data are unavailable at national scale and a unified optimization is computationally intensive. This paper develops a five-stage framework that converts aggregate freight controls into an establishment-level trade network for United States domestic trade. The framework reproduces Freight Analysis Framework county origin-destination commodity flows and fits the Commodity Flow Survey shipping-distance distribution as an objective, assigns the pairs of producer and consumer North American Industry Classification System sectors through linked linear programming models, allocates commodity capacity to establishments while enforcing establishment capacity as a hard upper bound, partitions establishments among plausible lanes with a distance-decay sampler, and constructs final trade pairs using direct allocation or a soft-constrained linear program. Sensitivity and seed variation show highly stable aggregate outcomes. A nearshoring case study reallocates 5%, 10%, and 20% of Southern California manufacturing production (as a proxy for import pattern changes) to Texas by solving per commodity and supplier NAICS subset linear programs. Effects are heterogeneous by commodity: electronics ton-miles fall monotonically because California production already served a diffused national customer base for which Texas is often closer, while metals and machinery ton-miles rise because California production served a heavily local Los Angeles-basin supply chain and the shift breaks that proximity. The framework provides a scalable, reproducible procedure for going from national commodity-flow controls to synthetic establishment flows for freight simulation and sourcing-scenario analysis.
