# MPMMine Leaderboard: a platform for systematic evaluation of Mathematical Programming model mining algorithms

- 区域：速读区
- 排名：5
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Tomasz P. Pawlak, Rafał Stachowiak
- 机构：Poznan University of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23039v1) · [PDF](https://arxiv.org/pdf/2612.23039v1)

## TLDR
The paper introduces the MPMMine Leaderboard, a containerized benchmarking and reporting platform that enables fair, reproducible, statistically grounded comparison of Mathematical Programming model mining algorithms on the standardized MPMMine dataset, with MiniZinc-based model translation, k-fold cross-validation, aggregated metrics, and an interactive dashboard.

## Abstract
Constraint Acquisition and Mathematical Programming (MP) model mining from domain knowledge artifacts have been reported in ways that are hard to compare and reproduce. This is due to the absence of broadly accepted experimental protocols, the use of bespoke benchmarks, ad-hoc quality measures, incompatible data formats, and differing MP model representations. This paper presents the MPMMine Leaderboard, a benchmarking and reporting platform that supports fair, reproducible, and statistically grounded comparisons of MP model-discovery approaches based on a common experimental basis. It runs each algorithm inside an isolated container, using a lightweight adapter to map standardized training data into implementation-specific input formats and to translate the mined MP models back into MiniZinc. Benchmarks come from the MPMMine dataset and can be executed either locally or on distributed clusters via Slurm. Evaluation uses k-fold cross validation over multiple ground-truth formulations, parameter instances, and training-set sizes, yielding informative measures along with aggregated means and confidence intervals. The platform enables researchers to study how much MP model structure can be recovered from different types of domain knowledge, such as solutions, non-solutions, natural-language descriptions, and combinations of these artifacts. It also provides an evaluation infrastructure for testing new methods against established results, supporting regression testing, ablation studies, and reproducibility. It allows controlled comparisons of otherwise incompatible implementations of entirely different approaches, including symbolic methods, evolutionary search, formal techniques, and generative AI.
