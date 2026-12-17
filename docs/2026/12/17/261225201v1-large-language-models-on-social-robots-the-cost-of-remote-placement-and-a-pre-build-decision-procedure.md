# Large Language Models on Social Robots: The Cost of Remote Placement and a Pre-Build Decision Procedure

- 区域：速读区
- 排名：12
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Zhiwu Yin, Jianbiao Dai
- 机构：Netclass Technology Inc., Shanghai Jiao Tong University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25201v1) · [PDF](https://arxiv.org/pdf/2612.25201v1)

## TLDR
This critical review argues that social robots’ widespread reliance on remotely hosted LLMs makes responsiveness a chain-level deployment cost and leaves affective and relational claims under-evidenced, and it proposes a pre-build decision framework and evaluation contract that assign each capability to a deployment tier with explicit costs and reporting obligations.

## Abstract
Between 2023 and 2026, social robotics adopted large language models by placing them off the device; this critical review asks what that placement cost in deployment, interaction, and evidence. It reads the literature for four things: where computation runs, how interaction fails, what affect is claimed against what is measured, and how strong the evidence is. The corpus converged on one architecture: speech recognition, a language model, and speech synthesis chained through remote calls. Response time is therefore a chain property, and reported failures concern timing, not comprehension. Affect is claimed as a competence but evidenced predominantly in how users perceive the robot. Computation splits by function, with perception typically on the robot and cognition off it. Relational claims rest on single-session evidence. None of this is hidden; prior reviews say so. Yet no system paper in this corpus acts on it. On-device components are published, including a quantized 13-billion-parameter model answering in about one second on one GPU. Missing is not capability but the decision that places each part and reports its spending. The review offers a deployment framework assigning each capability a tier with costs, and an evaluation contract stating what each allocation owes readers. Adopting the contract needs nothing new but the vocabulary and form supplied here.
