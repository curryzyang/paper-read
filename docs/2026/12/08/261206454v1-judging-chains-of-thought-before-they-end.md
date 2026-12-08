# Judging chains of thought before they end

- 区域：速读区
- 排名：2
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Akshay Balsubramani
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06454v1) · [PDF](https://arxiv.org/pdf/2612.06454v1)

## TLDR
The paper proves that a calibrated process reward model turns a chain of thought into an evidence ledger whose expected stopping time grows logarithmically with the desired confidence and inversely with per-step informativeness, and uses this law to derive stopping rules, recalibration, difficulty metering, budget allocation, and per-step training rewards.

## Abstract
A reasoning model works through a chain of thought before it answers, and every step it writes costs computation. Serving or training one means deciding when a chain's answer is settled enough to stop, how to split a budget across problems, and how to reward steps. A process reward model, a second model that grades each step, turns a chain into a running tally of evidence on whether its final answer will be right. When the grades are calibrated and, given whether the chain is correct, independent and equally informative, a correct chain needs on average about $\log((1-δ)/δ)/K$ steps to call its outcome with confidence $1-δ$, where $K$ is the evidence one grade adds. So more confidence costs only logarithmically more steps, while a scorer half as sharp doubles them. The paper proves this law, extends it to grades whose sharpness drifts along the chain, and uses it to build a stopping rule, a recalibration fitted on held-out labels, a meter that ranks problems by difficulty from their first steps, and a rule for splitting one budget. It also builds a per-step training reward whose total over a chain is the outcome reward plus a bonus on the scorer's final confidence. A chain's length is the time its evidence takes to become decisive, so a scorer twice as sharp roughly halves the reasoning needed for a confident verdict.
