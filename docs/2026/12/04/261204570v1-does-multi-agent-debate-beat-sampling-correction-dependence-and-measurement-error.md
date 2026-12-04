# Does Multi-Agent Debate Beat Sampling? Correction, Dependence and Measurement Error

- 区域：速读区
- 排名：15
- 匹配度：2.8/10
- 来源：arxiv
- 作者：Yongsheng Lian
- 机构：University of Louisville
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04570v1) · [PDF](https://arxiv.org/pdf/2612.04570v1)

## TLDR
This paper shows that reported multi-agent debate gains over sampling are largely fragile and often caused by evaluation/parser errors, since in controlled reruns debate rarely beats equal-call sampling or matched private revision—only narrowly for Qwen3.8 on MATH at 4,096 tokens—because peer interaction can improve individual answers but increases dependence and erodes voting benefits, so useful debate requires truth-sensitive peer evidence without premature agreement.

## Abstract
Multi-agent debate lets language models exchange and revise solutions, but studies disagree on whether it beats independent sampling. We re-run four published pipelines and conduct new controlled experiments with six open-weight models on four reasoning benchmarks. We compare debate with equal-call sampling and matched private revision, then decompose each effect into correction of individual answers, loss of voting benefit through convergence, a smaller final vote and scoring error. In our re-runs, evaluation details materially change the conclusions drawn from earlier debate studies. A validated answer-reading procedure removes an apparent Debate-or-Vote decline because the released parser misses answer formats that become more common across rounds, while fixing seed and chat-template errors turns an apparent DMAD gain into a 3.9-point loss. In our controlled experiments, debate beats equal-call sampling only for Qwen3.8 on MATH at a 4,096-token limit, by 3.1 points. It does not beat matched private revision. Doubling Qwen3.8's token limit reduces its debate advantage to 0.5 points. Qwen2.5 loses significantly on MATH, and no detectable gain appears on MMLU-Pro or SuperGPQA. The decomposition explains this mixed pattern: revision can improve individual answers, but interaction makes them more dependent and erodes the value of voting. One-step reviews show that weaker models often adopt correct answers from stronger peers, whereas Qwen3.8 resists wrong weaker peers. A bridge analysis developed after the main experiments finds that generic plurality adoption reproduces convergence in every setting and the full debate effect in five of eight; the main exception is Qwen3.8 on MATH, whose correction occurs largely without a correct peer. Useful debate therefore requires truth-sensitive peer evidence without premature agreement.
