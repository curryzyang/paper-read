# Cannot Forget, Cannot Stop: Rounding to Nearest Stalls the Recurrent State of Hybrid Reasoning Models

- 区域：速读区
- 排名：11
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Yingzhe Qin, Ming Shao
- 机构：University of Massachusetts Lowell
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29580v1) · [PDF](https://arxiv.org/pdf/2612.29580v1)

## TLDR
Storing the recurrent state of hybrid reasoning models in bf16 causes round-to-nearest to stall slow decay and small writes, making the models fail to stop before the token limit and lose up to 20 accuracy points—an issue that bf16 stochastic rounding (or an fp32-scale format for Gated DeltaNet) eliminates, matching fp32.

## Abstract
Serving engines such as vLLM often store the recurrent state of hybrid language models in bf16 to save memory. On problems from recent math competitions, all ten reasoning models we test hit the token limit more often with bf16 than with fp32. At budgets up to 32K tokens, accuracy drops by up to 9.2 points where vLLM defaults to bf16 and 20 points when bf16 is chosen manually or via deployment recipes. The cause is rounding to nearest, which stalls updates smaller than half a unit in the last place (0.5 ULP). The Gated DeltaNet models we study lose state decay in their slowest heads, while Nemotron's Mamba-2 models lose small writes. We reproduce the failure in fp32 by skipping only the stalled updates and reverse it in bf16 by rounding only those updates stochastically. In our main experiments, bf16 with stochastic rounding matches fp32, as does our deterministic fp32-scale format on Gated DeltaNet. In practice, heavy load can mask the failure because vLLM rebuilds the state from tokens after preemption.
