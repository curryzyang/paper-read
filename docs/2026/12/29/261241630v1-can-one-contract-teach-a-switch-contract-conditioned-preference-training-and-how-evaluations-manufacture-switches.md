# Can One Contract Teach a Switch? Contract-Conditioned Preference Training, and How Evaluations Manufacture Switches

- 区域：速读区
- 排名：10
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Kapil Wanaskar, Gaytri Jena, Vinija Jain, Aman Chadha, Amitava Das
- 机构：Apple, San José State University, UC Berkeley, University of South Carolina, Meta
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41630v1) · [PDF](https://arxiv.org/pdf/2612.41630v1)

## TLDR
**TLDR:** Contract switching in preference-trained models must be trained explicitly as a contrast between contracts—since single-contract training leaves switches between unseen contracts unsupervised—and must be evaluated on the actual shipped checkpoint, because common evaluation errors such as dropping trained adapters and phrase-based refusal scoring can manufacture apparent switches.

## Abstract
A deployer who rewrites a safety contract in the system message expects a contract-conditioned model to change its behavior. We show when preference training can deliver that switch. When each contract has its own parameters, a contract-conditioned preference loss splits into one term per contract. Training on one contract then leaves the switch between two unseen contracts unsupervised: it can move only through parameters the contracts share. On Llama-3.1-8B, two contracts per request open a large switch on the trained contract pair (judge gap +0.51), while one contract at matched steps opens almost none. We then show that our own earlier evaluation itself made most of the switches it reported for one-contract models. Loading each model without the adapters it was trained on and scoring refusal by phrases both inflate the refusal shift, and the errors interact. Our checks find that a prompted instruction-tuned model switches the right way on all five contract pairs it never saw, while the trained switch carries to one to three of them, by seed. Contract switching must be trained as a contrast, and measured on the checkpoint that ships.
