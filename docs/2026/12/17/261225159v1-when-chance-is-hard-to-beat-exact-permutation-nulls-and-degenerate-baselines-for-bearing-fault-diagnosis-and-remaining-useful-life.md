# When chance is hard to beat: exact permutation nulls and degenerate baselines for bearing fault diagnosis and remaining useful life

- 区域：速读区
- 排名：13
- 匹配度：2.8/10
- 来源：arxiv
- 作者：Md. Mahmudul Hasan
- 机构：Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25159v1) · [PDF](https://arxiv.org/pdf/2612.25159v1)

## TLDR
This paper shows that on small public bearing datasets, exact permutation nulls reveal surprisingly high chance-level diagnostic accuracy and degenerate constant baselines can outperform trained RUL models, so bearing fault diagnosis and remaining-life claims must be judged against study-size-aware nulls and proper baselines rather than raw accuracy or error alone.

## Abstract
Bearing fault diagnosis and remaining-useful-life (RUL) prediction are evaluated largely on public datasets of at most a few dozen bearings. Leakage from window-level splitting is well documented, but less is known about the reference points needed to interpret results from such small datasets. For diagnosis, we compute exact permutation nulls by enumerating all 165 (XJTU-SY) and 462 (Paderborn) class-preserving bearing labellings. With eleven bearings, meaningless labellings reach 69.1-76.4 % accuracy at the 95th percentile, depending on the model and its input. Six of our eleven attribution results fall inside their null; of the five that clear it, only three survive a Benjamini-Hochberg correction. A standard deep baseline stays inside its null on both rigs (p = 0.79, 0.72) yet identifies individual bearings at 99.5 % and 95.8 %, which suggests that it learns the bearings rather than the faults. Study-size analysis shows that detecting our strongest effect reliably takes nine bearings on Paderborn and at most seven on XJTU-SY; below seven, the exact test cannot return p < 0.05. For RUL, we show that on run-to-failure data remaining-life error and total-lifetime error are exactly the same quantity. After the alarm, a constant "no life left" prediction has a lower mean absolute error than every trained estimator. RUL error magnitude alone therefore cannot support a remaining-life claim; what can be defended is a lower bound. We distil five reporting rules and publish a registry checking all 31 of our claims against their comparators.
