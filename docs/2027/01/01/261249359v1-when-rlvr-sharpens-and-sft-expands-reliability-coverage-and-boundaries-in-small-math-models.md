# When RLVR Sharpens and SFT Expands: Reliability, Coverage, and Boundaries in Small Math Models

- 区域：速读区
- 排名：3
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Tusher Bhomik, Soumik Bhattacharjee
- 机构：Bangladesh University of Engineering and Technology (BUET)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49359v1) · [PDF](https://arxiv.org/pdf/2612.49359v1)

## TLDR
This paper shows that under a shared plain prompt, RLVR on small math models mainly sharpens reliability (single-answer accuracy) without reliably expanding coverage, whereas SFT with suitable long solutions can expand coverage, though these effects depend on the base model and are comparable in size to seed, hardware, and prompt-induced variance.

## Abstract
When reinforcement learning (RL) raises a language model's math accuracy, has the model learned to solve new problems, or does it only solve familiar ones more often? The answer decides what RL can be trusted to add. We separate the two by sampling up to 64 answers per problem. Reliability is the accuracy of a single answer; coverage is the chance that at least one answer is correct. We compare supervised fine-tuning (SFT), three RL algorithms, and SFT followed by RL on two small Qwen base models, always testing with the same plain prompt. This matters because the chat prompt used in training lowers the Qwen2.5-Math-1.5B base model from 61.5% to 34.8% on MATH-500 and makes RL gains look 25-28 points large. Under the plain prompt, RL on this model raises reliability by 0.7-3.1 points, while coverage stays within 0.6 points of the base model's 93.2%. The gains concentrate on problems that the base model already solves some of the time. SFT depends on its training solutions. Long worked solutions from NuminaMath raise coverage by 2.4 points on MATH-500 and 4.8 points on OlympiadBench, whereas short solutions from MATH cut reliability by 14.9 points without a detected coverage gain. The pattern is not universal: on Qwen3-1.7B-Base, GRPO raises coverage by 2.2 points in two separate runs. Changing only the random seeds or the GPU type moves accuracy by 1-2 points, about as much as changing the RL algorithm. We recommend reporting coverage, a shared test prompt, and repeated runs next to single-answer accuracy.
