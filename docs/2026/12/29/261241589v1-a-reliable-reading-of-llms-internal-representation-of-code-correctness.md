# A Reliable Reading of LLMs' Internal Representation of Code Correctness

- 区域：速读区
- 排名：12
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Xing Shen, Jing Hu, Yifan Qin, Verena Kantere, Changjian Shui
- 机构：University of Ottawa
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41589v1) · [PDF](https://arxiv.org/pdf/2612.41589v1)

## TLDR
BayesLAT improves how LLMs’ internal code-correctness signals are read from scarce labeled data by modeling each layer probabilistically and combining layers via Bayesian model averaging, yielding more accurate, stable, and confidence-aware predictions than selecting a single best layer.

## Abstract
Large language models (LLMs) encode information about the correctness of code in their hidden states, and this information can be read out along a linear direction. The existing reading method extracts such a direction at every layer and keeps the single layer that performs best on a small set of labeled validation tasks. Because labeled programs are costly, this choice is made from a few dozen tasks, so the selected layer and the resulting reading change with the tasks that happen to be labeled, and the reading gives no indication of this uncertainty. We propose Bayesian Linear Artificial Tomography (BayesLAT), which fits a Bayesian model to the scores of every layer and combines the layers by Bayesian model averaging, yielding a probability distribution over the candidate implementations of a task. We evaluate BayesLAT on HumanEval and BigCodeBench with Qwen2.5-Coder-7B-Instruct and Llama-3.2-3B-Instruct. BayesLAT identifies the correct implementation more often than existing methods in every setting and assigns a higher probability to it. It is also more stable across labeled sets, with the largest advantage when labeled tasks are scarce, and both the evidence-based choice of layers and the averaging over layers contribute to this gain. Ranking tasks by the confidence of BayesLAT leaves fewer errors among the most confident tasks. Accounting for the uncertainty in how the internal representation is read thus makes the correctness signal of an LLM more reliable to read from few labels, which is a prerequisite for using this signal in code assessment tools.
