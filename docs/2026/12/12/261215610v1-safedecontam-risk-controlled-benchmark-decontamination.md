# SafeDecontam: Risk-Controlled Benchmark Decontamination

- 区域：速读区
- 排名：14
- 匹配度：2.9/10
- 来源：arxiv
- 作者：Chuhong Xu, Hang Xiao, Zhaoyi Li
- 机构：Sony Corporate of America, Intuit Inc., Fortinet, Inc.
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15610v1) · [PDF](https://arxiv.org/pdf/2612.15610v1)

## TLDR
SafeDecontam is a risk-controlled, source-level benchmark decontamination policy that uses a fixed evidence scorer plus clean-only calibration to delete retrieved candidate documents under an explicit collateral-deletion budget—abstaining when calibration support is insufficient—and achieves 81.71% recall and 100% precision in a blinded MMLU audit, though it requires family-specific calibration and does not establish model training exposure or score inflation.

## Abstract
Benchmark corpus filtering requires an explicit operating point: permissive rules leave leakage in place, whereas aggressive rules delete legitimate related material. SafeDecontam is a source-level deletion rule applied after an upstream retriever returns candidate documents for known benchmark items. Its evidence adapter combines lexical similarity, constraint agreement, answer support, chronology, and page-level pooling; the scorer is fixed before calibration. For each source item, calibration applies an exact one-sided tolerance procedure to the largest score among retain-labeled candidates, and the method abstains when the clean calibration reservoir cannot support the requested collateral-deletion budget. We evaluate SafeDecontam on constructed pairs from public benchmark artifacts and on raw web-search evidence; in a blinded and adjudicated Massive Multitask Language Understanding (MMLU) audit, it achieves 81.71 percent recall, 100 percent precision, and 0.9894 area under the receiver operating characteristic curve (AUROC), with no clean removals among 71 items (one-sided 95 percent exact upper bound 4.13 percent). Recall drops on external benchmark families and a cross-lingual probe, so evidence coverage and calibration data must be established for each family. SafeDecontam is thus a corpus-deletion policy for retrieved candidates with an explicit damage budget and abstention condition; it does not establish model training exposure or score inflation.
