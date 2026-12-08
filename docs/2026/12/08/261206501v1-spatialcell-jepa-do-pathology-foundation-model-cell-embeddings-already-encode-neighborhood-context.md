# SpatialCell-JEPA: do pathology foundation-model cell embeddings already encode neighborhood context?

- 区域：速读区
- 排名：13
- 匹配度：3.1/10
- 来源：arxiv
- 作者：Sunho Park, Max Van Belkum, Minji Kim, Jean R. Clemenceau, Seock-Jin Chung, Yoon Ho Choi, Sung Hak Lee, Tae Hyun Hwang
- 机构：The Catholic University of Korea, Hallym University, Vanderbilt University, Vanderbilt University Medical Center
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06501v1) · [PDF](https://arxiv.org/pdf/2612.06501v1)

## TLDR
Training a JEPA-style predictor to estimate a cell’s frozen pathology foundation-model embedding from its spatial neighbors does not improve H&E cell typing, indicating that the cell embedding already encodes its neighborhood context, with neighbor-derived information mainly refining local distinctions.

## Abstract
A cell in tissue is best understood in its spatial context. We set out to use that context to improve cell typing in hematoxylin and eosin (H&E) images. Borrowing the prediction objective of joint-embedding predictive architectures (JEPA), we train a predictor to estimate a cell's frozen foundation-model embedding, with a heteroscedastic noise term, from its spatial neighbor cells, and evaluate on patient-held-out cell typing across twelve Visium HD slides. It did not improve typing: the neighbor-derived estimate types cells as well as the cell's own embedding (macro-F1 0.619 vs. 0.616, logistic probe, 56 $μ$m crop); in all eight probe and crop settings their difference stays within $\pm$0.011 at 90% confidence, and a predictor trained on a second foundation model differs by -0.0022. Two measurements on the main foundation model point to why. The predictor's attention is local: it uses about seven of its 36 context cells, at a weighted mean distance within the half-width of the crop the embedding was computed from. A cell-only embedding, with the encoder allowed to see only the patches on and around the cell, types worse and knows little more about its neighbors' types than its own type implies; adding back the neighborhood estimate, computed with the target masked out of its neighbors' crops, restores the typing score. Local differences remain. Grouping cells by how many of their eight nearest neighbors share their reference type (a diagnostic, as it uses reference labels), the estimate types worse than the cell's own embedding where no neighbor shares the type, and better, under a nonlinear probe, where all do. The estimate is thus a reading of the neighborhood, not a copy of the cell. As far as cell types can show, the main foundation model's cell embedding already carries its neighborhood context; a separate reading of the neighbors changes typing locally rather than globally.
