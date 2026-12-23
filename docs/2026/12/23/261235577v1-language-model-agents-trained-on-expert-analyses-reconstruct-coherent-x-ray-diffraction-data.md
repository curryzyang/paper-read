# Language-model agents trained on expert analyses reconstruct coherent X-ray diffraction data

- 区域：速读区
- 排名：5
- 匹配度：3.5/10
- 来源：arxiv
- 作者：David Simonne, Ewen Bellec, Vincent Favre-Nicolin, Tobias U. Schülli, Ericmoore Jossou, Sayantan Mondal, Steven J. Leake
- 机构：Massachusetts Institute of Technology, ESRF
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35577v1) · [PDF](https://arxiv.org/pdf/2612.35577v1)

## TLDR
Training language-model agents on expert-distilled skills enables them to autonomously reconstruct coherent X-ray diffraction data at expert level—including strongly strained crystals where fixed recipes fail—with a fresh skills-only agent reproducing the analysis blind at a fraction of the computational cost.

## Abstract
Coherent X-ray diffraction imaging techniques map strain inside crystals with nanometer spatial resolution, but analyses rely on expert-guided non-convex phase retrieval procedures, where each dataset requires careful tuning of algorithm chains and candidate solutions. Here we show that training supplies judgement to language-model agents, reaching expert results via skills, robust procedures distilled from supervised analyses. Trained at the ESRF beamline ID01, an agent reconstructs complete coherent diffraction imaging datasets, where the expert's own sequence of algorithms without per-scan decisions solved only a quarter of the strained scans. A fresh agent given only the skills repeated the analysis from scratch and, on the scans it solved, matched the expert's fine-tuned results nearly as closely as the trained agent, with 14.6 GPU-hours against 112 for the whole training analysis. The agent now runs for the beamline's users, and their feedback extends its skills.
