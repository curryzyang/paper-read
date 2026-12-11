# SkewGuard: Lineage-Guided Localization of Silent Feature Inconsistencies in Forecasting Pipelines

- 区域：速读区
- 排名：12
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Lu Yi, Kainan Zhou, Chuhong Xu, Hang Xiao, Janet Sung, Zhaoyi Li
- 机构：Fortinet, Inc., Sony Corporation of America, Intuit Inc., Google LLC
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13786v1) · [PDF](https://arxiv.org/pdf/2612.13786v1)

## TLDR
SkewGuard is a lineage-guided fault-localization method that ranks pipeline operators by the overlap between their declared dependencies and discrepant final feature columns, then verifies candidates against a trusted reference using actual serving inputs, improving single-fault diagnosis under sparse logging but not providing a low-budget advantage for fully localizing fault pairs.

## Abstract
An incorrect feature transformation can leave a forecasting service running while its error propagates through correct operators. SkewGuard ranks operators by the overlap between their declared dependencies and discrepant final feature columns. It then checks candidates against a trusted reference on their actual serving inputs. Unlogged values require replay of deployed code on its original snapshot and state; a check remains unverified when that evidence is unavailable. On one electricity-demand series, we test 150 controlled scenarios and assess forecasting effects with two fixed predictors; validation and testing share the graph and mutations. Four allowed checks verify all 120 single-fault roots, compared with 100 for both residual-ranked verification and lineage-topological scanning. At budget ten, mean total executions are 13.33 for SkewGuard, 15.29 for residual-ranked verification, and 11.00 for first-divergence verification with full logging. No two-fault case is completely localized within four checks. The ordering reduces work for the tested single faults under sparse logging, but offers no low-budget advantage for complete diagnosis of the tested fault pairs.
