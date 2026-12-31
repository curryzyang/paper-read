# Sketched Influence Is Damped Influence Plus Sketch Noise: What Averaging Projections Can and Cannot Fix

- 区域：速读区
- 排名：1
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Agastya Seth, Sehej Jain, Yash Tomar
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47336v1) · [PDF](https://arxiv.org/pdf/2612.47336v1)

## TLDR
This paper shows that random projection in sketched influence/attribution methods creates both an implicit damping shift and sketch noise, so averaging multiple projections of one model can reduce noise and improve fidelity but cannot fully recover nominal-ridge influence, because the average converges to influence at an induced damping level rather than removing the damping effect.

## Abstract
Training-data attribution methods such as TRAK, LoGra and TrackStar compress per-example gradients by random projection before inverting a curvature matrix. We split the projection's effect on influence scores into a damping shift and sketch noise and test how far averaging projections of one model recovers. First, the projection supplies damping: under a 64x64 Kronecker projection at LoGra's sizes and ridge, the measured trace rho (the projected curvature's effective dimension per sketch coordinate) has median 0.589-0.799 over modules on Pythia-14M to 160M; under the dense damping law the projection would supply most of the effective damping. Two-sided sketches do not follow that law: for Kronecker-product curvature they factorise exactly at zero ridge, but scalar readings of their damping disagree, so we report the measured trace. Second, at zero ridge, with the training-gradient Gram as curvature and a dense i.i.d. sketch, the mean squared error of one sketch's scores over the training set, against influence at the law's damping mu, differs from mu||(F+mu I)^{-1} g_q||^2 by a term that vanishes under the hypotheses of LeJeune et al.'s first-order theorem; it is an aggregate, not a per-pair variance. Third, averaging sketches of one model converges to the score's mean when it exists; for dense sketches, given control of expectations that the cited theorem does not supply, that mean is influence at mu to first order, not at the nominal ridge. On retrained held-out targets (six CPU testbeds and a CNN) and exact influence on Pythia-14M, averaging raises fidelity and LDS; where the extra damping costs LDS, the average trails exact influence at the nominal ridge. A sketch-only forecast of the gain, adapted from prior work, is calibrated on the CPU testbeds and Pythia-14M's split-half comparison but misses its preset tolerance on the CNN, where we claim only that averaging helps.
