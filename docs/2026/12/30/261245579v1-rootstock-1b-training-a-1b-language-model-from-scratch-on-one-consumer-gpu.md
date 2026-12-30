# Rootstock-1B: Training a 1B Language Model from Scratch on One Consumer GPU

- 区域：速读区
- 排名：10
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Chad A. Capps
- 机构：Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45579v1) · [PDF](https://arxiv.org/pdf/2612.45579v1)

## TLDR
Rootstock-1B is a 1.084B-parameter English/Python language model trained from scratch on a single RTX 3090 over about six months through 681M pretraining, depth growth, supervised fine-tuning, and verifiable-reward RL, achieving above Pythia-1B and OLMo-1B at matched token counts on 8 of 10 tasks while remaining competitive on function calling and grounded QA but weaker on math, code, and unseen instruction constraints.

## Abstract
We report the complete training of Rootstock-1B, a 1.084B-parameter English and Python language model, on a single RTX 3090 over about six months. A 681M-parameter model was pretrained on 39.8B tokens, grown in depth to 1.084B parameters and trained on 6.8B more, then given supervised fine-tuning and reinforcement learning with verifiable rewards. The whole project, including evaluations, discarded runs and data generation, used 2,689 GPU-hours and about 1,548 kWh. At every stage we tried to select high-quality data sources, and we document what was chosen, what was checked and what was rejected; we ran no data ablations, so we do not claim these choices caused the results. At about 46.6B training tokens the base model scores above Pythia-1B and OLMo-1B checkpoints with the same token count on eight of ten tasks, and a control taken before learning-rate decay shows that part of this lead does not depend on the final decay. The chat model is competitive with 1.5-1.7B open models on function calling and passage-grounded question answering but well behind them on math, code and unseen instruction constraints. We report the failed runs alongside the successful ones, including a reinforcement-learning run that collapsed and another that drifted past our quality gates.
