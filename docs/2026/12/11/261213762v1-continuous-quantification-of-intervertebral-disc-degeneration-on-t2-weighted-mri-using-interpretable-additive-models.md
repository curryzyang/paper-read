# Continuous Quantification of Intervertebral Disc Degeneration on T2-Weighted MRI Using Interpretable Additive Models

- 区域：速读区
- 排名：14
- 匹配度：2.6/10
- 来源：arxiv
- 作者：Shichen Shangguan, Junyi Hu, Fuan Zhi, Jie Zhao, Han Qiao, Yimin Wei
- 机构：Shanghai Jiao Tong University School of Medicine, Fudan University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13762v1) · [PDF](https://arxiv.org/pdf/2612.13762v1)

## TLDR
This study introduces an interpretable additive ordinal model that converts single-sequence T2-weighted MRI features into a continuous, perturbation-stable Pfirrmann degeneration score with explicit feature contributions and strong agreement with reference grades across hospital and public datasets.

## Abstract
Pfirrmann grades summarize lumbar disc degeneration in five categories. We evaluated the interpretability of a continuous score derived from sagittal T2-weighted magnetic resonance imaging and its stability under image perturbation and across data sources. This retrospective study included 774 patients and 2,322 discs from a hospital cohort and two public datasets. An additive ordinal model combined clinical measurements, radiomic features, deep features and tensor descriptors from a single sequence. Feature contributions sum to a latent score that maps to an expected Pfirrmann grade. Across five repeated patient-grouped five-fold evaluations, mean quadratic-weighted kappa was 0.870 and mean absolute grade error was 0.240. In the original analysis, the original images and eight controlled perturbations yielded intraclass correlation coefficients of 0.949 for the continuous score and 0.902 for its decoded grade; mean absolute score drift was 0.232 grade units. Leaving one source out reduced pooled accuracy to 0.519. Refitting decision cutpoints using 20 labelled target patients increased accuracy on two sources but decreased it on the hospital cohort. In retrospective selective prediction, accuracy among retained discs was 0.839 at approximately 80\% coverage. The model linked grading to explicit feature contributions and produced a continuous score with greater perturbation stability than its decoded grade.
