# When Earlier Updates Change Later Ones: Interactions Among Stored Targets in Test-Time Training

- 区域：速读区
- 排名：10
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Haoran Xu
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29462v1) · [PDF](https://arxiv.org/pdf/2612.29462v1)

## TLDR
The paper shows that Test-Time Training fast states are additive in token targets only when the fast model’s output is linear in its parameters; otherwise earlier updates can alter later ones through target interactions of order at least η^r, with exact coefficients derived and empirically detected in TTT-MLP checkpoints.

## Abstract
Test-Time Training (TTT) fits fast parameters to token targets. We ask when the fast state is additive in the targets and when earlier targets alter later writes. With keys, step sizes, and query held fixed, the state is additive at every step size when the fast model's output is linear in its parameters. Otherwise an earlier update can move the parameters to where the later write differs: the leading effect contracts the later output's parameter Hessian with the earlier write and the gradient of the queried output, so a nonzero Hessian permits an interaction without guaranteeing one. A nonlinear readout mixes targets even when every update is computed independently; mixed-target coefficients of the fast state exclude this readout mixing at every step size, and the forward-minus-reversed difference of the two-write mixed-target output coefficient cancels the readout term at leading order. An interaction among $r$ targets cannot appear before order $η^r$, although its leading coefficient may vanish; we give that coefficient for every ordering of $r$ near-identity writes. A two-factor fast model is solved exactly: interactions generically reach its function at every order, and their strength and visibility follow closed-form laws. Even-order coefficients depend on the initial factors only through the initial predictor; odd-order coefficients depend on them only through the initial tangent kernel, which the initial predictor does not determine. In the official pretrained 125M and 350M TTT-MLP checkpoints, controlled layer-level probes find mixed-target fast-state coefficients with small-step slopes close to the earliest orders the theory permits, absent under independent updates, and order sensitivity that reaches the layer output. Fast-state reset and transplant show that a fine-tuned checkpoint's two-step behavior depends on the state written during reading.
