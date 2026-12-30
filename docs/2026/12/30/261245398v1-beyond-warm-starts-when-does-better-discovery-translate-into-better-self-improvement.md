# Beyond Warm Starts: When Does Better Discovery Translate into Better Self-Improvement?

- 区域：速读区
- 排名：7
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Hang Diao, Fan Zhang
- 机构：Zhejiang University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45398v1) · [PDF](https://arxiv.org/pdf/2612.45398v1)

## TLDR
Under matched expressivity, better candidate discovery by self-improving agents often fails to translate into better deployment or parent selection, whereas a selective three-action gate can substantially cut downside risk while preserving most realized gains.

## Abstract
Evaluating self-improving agents by best-so-far candidates hides whether finite feedback can deploy discoveries or select useful parents. Under exact expressivity parity ($\mathcal{F}_{\mathcal{L}}=\mathcal{F}_0$) across ten multifidelity physics tasks, frozen-weight models (qwen4-max, deepseek-v4-pro) beat a strong classical rule (ARD-Var) in 21/32 two-round pools yet deployed gains in only 14/32 (Qwen, $-.00720$) and 11/32 (DeepSeek, $-.00760$) disjoint-start blocks. Invoking recursive macros in 87.7%-92.0% of later source proposals gave no consistent transfer edge over pooled distillation or no library ($L_0$), including in a $2\times 2$ cross-model PDE study, and 192 randomized parent-edit pairs under shared history showed no discovery gain from editing the feedback winner ($-.00081$, $p=.457$). Over four online PDE/ODE rounds (20 fresh blocks), crossover plus a $60\times 4$ check cut downside by 98% versus greedy search ($p_{\mathrm{Holm}}=.0146$, harm $35\%\to 2.5\%$) without raising mean gain ($-.0176$, $p=.178$), rejecting 17/24 gains alongside 12/13 losses. In a preregistered 64-block online packing and scheduling confirmation where six-instance screens track initial baseline loss (1,152 calls, 97.5% valid slots, 63/64 active blocks), a frozen three-action selective gate beats rate-matched random acceptance by $+.609$ pp ($p=3\times 10^{-5}<α=.025$), cuts raw downside mass by 77% ($p_{\mathrm{Holm}}=4\times 10^{-5}$) while keeping 90% of raw gain, and beats uniform review by $+.331$ pp ($p_{\mathrm{Holm}}=.0314$) with 68.6% fewer reviews.
