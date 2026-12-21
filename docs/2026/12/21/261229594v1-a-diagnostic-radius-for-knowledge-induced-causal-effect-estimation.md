# A Diagnostic Radius for Knowledge-Induced Causal Effect Estimation

- 区域：速读区
- 排名：15
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Seong Woo Ahn, José Lucas De Melo Costa, Alessandro Leite, Raphaël Minato, Fabrice Popineau, Arpad Rimmel, Bich-Liên Doan
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29594v1) · [PDF](https://arxiv.org/pdf/2612.29594v1)

## TLDR
The paper introduces a query-specific breakdown radius—the fewest closure orientations that must be contradicted before a fixed adjustment set fails—computed exactly by retractions and shown to predict robustness to corrupted expert knowledge better than structural Hamming distance, so it can be reported alongside knowledge-informed causal effect estimates.

## Abstract
Observational causal discovery usually identifies an equivalence class of causal graphs rather than a unique graph. In applied settings, background or expert knowledge can further constrain uncertain edge orientations, after which sound orientation rules propagate their logical consequences. We give a query-specific certificate: the fewest closure orientations that must be contradicted before a fixed adjustment set can fail, conditional on a correct equivalence class, computed exactly by retractions without enumerating the space of knowledge states. On synthetic graphs whose generator spreads instances across radius levels by targeting the treatment's separation from the adjustment set, this breakdown radius tracks survival to corrupted knowledge at a rank correlation of 0.75 to 0.81 under three- and four-tier corruption, against at most 0.14 for structural Hamming distance to the true graph. When the query is instead drawn without targeting separation, the radius ranks survival at 0.29 and the structural proxy separation at 0.34, both well above SHD, with the radius still leading SHD by about 0.3. On published networks, with knowledge scenarios constructed by large language model elicitation, it ranks survival within fixed knowledge states, where knowledge counts are constant. We release code and benchmarks so that a breakdown radius can be reported alongside any causal estimate that relies on an adjustment set.
