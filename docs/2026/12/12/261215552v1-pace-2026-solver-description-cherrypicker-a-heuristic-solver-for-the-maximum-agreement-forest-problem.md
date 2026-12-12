# PACE 2026 Solver Description: CherryPicker, a Heuristic Solver for the Maximum Agreement Forest Problem

- 区域：速读区
- 排名：15
- 匹配度：2.8/10
- 来源：arxiv
- 作者：Jakub Dziura, Tomáš Masařík
- 机构：University of Warsaw
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15552v1) · [PDF](https://arxiv.org/pdf/2612.15552v1)

## TLDR
CherryPicker is a Maximum Agreement Forest solver that combines reduction rules with iterated local search for heuristic solutions and column generation for lower-bound certificates, placing second in the lower-bound track and fourth in the heuristic track at PACE 2026.

## Abstract
This document contains a short description of the solver CherryPicker for the Maximum Agreement Forest (MAF) problem, submitted to the heuristic and lower-bound tracks of the PACE Challenge 2026. The solver placed second in the lower-bound track and fourth in the heuristic track. The heuristic solver combines a small set of standard reduction rules---singleton elimination, common-cherry reduction, and a forced-pendant-cut rule---with an iterated local search (ILS). For the lower-bound track, the solver uses a column generation method.
