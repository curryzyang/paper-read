# Glassbox for a Black Box: Probing Small LLMs' Internal Signals for Better Verification and Reasoning

- 区域：速读区
- 排名：14
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Mingyu Jin, Haoming Wang, Jie Cai, Woody Gan, Hui Shen, Jie Fu, Xi Ye, Mengnan Du, Jesse Thomason, Julian McAuley
- 机构：University of Michigan, University of Alberta, CUHK (SZ), Georgia Institute of Technology, UCSD
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29452v1) · [PDF](https://arxiv.org/pdf/2612.29452v1)

## TLDR
Glassbox is a lightweight verifier that uses linear probes on the internal attention-head or MLP-neuron activations of a frozen open-weight small LLM to predict whether a black-box LLM’s final answer is correct, enabling stronger error detection and correctness-weighted sampling that can match five-solution majority voting with fewer samples.

## Abstract
Large language models (LLMs) can produce convincing reasoning traces that lead to incorrect answers. For black-box LLMs such as GPT, the internal states that may reveal such errors remain inaccessible. This raises a fundamental question: can a smaller open-weight white-box model detect an incorrect final answer by reading the reasoning traces? We introduce Glassbox, a verifier that predicts answer correctness from the internal activations of a frozen open-weight reader. A linear probe uses activations from either the reader's attention heads or its MLP neurons to predict whether the closed model's final answer is correct. Across five benchmarks spanning mathematics, law, and medicine, a probe on Qwen3.5-9B's attention heads achieves a mean AUROC of 0.824 for detecting incorrect GPT answers, compared with 0.789 for the strongest baseline, the same model prompted as a judge. We next ask whether a single MLP neuron or attention head can predict final-answer errors and find individual neurons also carry a strong error signal. Predictive information is accessible even from a small neuron subset: a probe on five MLP neurons in Llama-3.1-8B-Instruct, selected on AIME, achieves 0.765 AUROC on Omni-MATH without retraining. Finally, we use Glassbox to weight answers sampled by DeepSeek-V4-Pro by their estimated probability of correctness. Glassbox can also stop sampling once the leading answer is ahead of the runner-up by a preset margin in weighted votes. This matches the 73.8% accuracy of a five-solution majority vote with just two solutions per problem on average. Code is available at https://github.com/MingyuJ666/InterpReasoning.
