# CrashBoxNet and CrashBoxSim: A Neural Full-Field Surrogate and an Open Dataset for Progressive Crushing

- 区域：速读区
- 排名：3
- 匹配度：3.9/10
- 来源：arxiv
- 作者：R. Sala
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47239v1) · [PDF](https://arxiv.org/pdf/2612.47239v1)

## TLDR
This paper presents CrashBoxSim, an open OpenRadioss simulation model and full-field dataset of progressive axial crushing for 193 thin-walled aluminum tube designs, alongside CrashBoxNet, a lightweight physics-attention transformer baseline that predicts transient stress and plastic-strain fields and trains on a single consumer GPU, all released for benchmarking neural full-field surrogates.

## Abstract
Resource-efficient representation of transient dynamic structural response under axial crushing is challenging for simulations and data-driven models. Nonlinear deformations, progressive folding, and contact are difficult for full-field surrogates, while open, computationally affordable datasets are rare in this domain. This work presents CrashBoxSim, an open simulation model and full-field dataset of the progressive axial crushing of thin-walled aluminum tubes. The simulation model runs on the open-source solver OpenRadioss in minutes per case; its settings are selected on part of the published Langseth--Hopperstad experiments and compared with the remaining, held-out tests. The dataset contains crush trajectories of displacement, stress, and plastic strain for 193 designs with varying wall thickness and impact velocity. As a lightweight baseline, CrashBoxNet is presented, a compact transformer with a Transolver physics-attention backbone that predicts these fields over the response history and trains in under two hours on a single consumer GPU. Two variants are investigated: one with a space-time decoder and one whose readout keeps the plastic strain from decreasing. Reference results for CrashBoxNet, two further neural surrogates (PhysicsNeMo GeoTransolver and a DeepONet), and a classical reduced-order model illustrate the use of the dataset. They show that assessing a surrogate's performance depends on the criterion, the statistic, and the designs considered, and that accurate final-state fields alone do not guarantee a physically consistent trajectory. The simulation models, dataset, evaluator, and baseline model are released as archived records under open licenses and can be used for benchmarking full-field surrogates.
