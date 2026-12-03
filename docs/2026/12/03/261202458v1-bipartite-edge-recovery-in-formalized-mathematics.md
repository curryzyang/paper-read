# Bipartite Edge Recovery in Formalized Mathematics

- 区域：速读区
- 排名：12
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Bockman Cheung, Ryan Divan, Eli Perman, Justin M. Baker, Matthew Sottile, Andrea L. Bertozzi
- 机构：University of California, Los Angeles, Princeton University, Lawrence Livermore National Laboratory
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02458v1) · [PDF](https://arxiv.org/pdf/2612.02458v1)

## TLDR
The paper models natural-language–to–formal-language correspondence as bipartite knowledge-graph link prediction and proposes a pipeline combining gradient-boosted edge scoring, global assignment permitting unmatched statements, and LLM deferral for uncertain edges, which improves edge precision and F1 over an LLM-only baseline at less than half the API cost across six projects and transfers to research mathematics formalization.

## Abstract
Several major recent breakthroughs in mathematics were enabled by machine-driven, large-scale autoformalization of mathematics, with the translation of whole papers and textbooks into machine-checked libraries. However, there remains an open problem of verifying that the two representations, a natural-language (NL) source and a formal-language (FL) library, are equivalent. We model the pairing as a bipartite knowledge graph (KG) whose cross-edges, labeled \emph{formalizes}, link NL statement(s) to the corresponding FL declaration(s). We study the recovery and generation of these cross-edges as a link-prediction problem. Recovery predicts human-labeled cross-edges between existing NL-FL corpora; generation is autoformalization of NL that produces these cross-edges together with the formal declarations. These problems are particularly challenging as they may be sparse and many-to-many: a statement may be split into several declarations, a declaration may serve several statements, and many vertices may have no counterpart. We leverage community-developed projects with labeled \LaTeX{} (NL) and Lean (FL) cross-edges to train a model combining gradient-boosted edge scores, a global assignment that may leave a statement unmatched, and deferral of uncertain edges to an LLM. Across six projects, our pipeline improves edge precision and $F_1$ over an LLM-only baseline at less than half of its API cost, and it transfers to improved formalization of research mathematics.
