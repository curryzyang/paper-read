# Weighing the World: How Physical Systems Can Hold Knowledge and Know

- 区域：速读区
- 排名：6
- 匹配度：3.9/10
- 来源：arxiv
- 作者：David Balduzzi
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02590v1) · [PDF](https://arxiv.org/pdf/2612.02590v1)

## TLDR
The paper proposes that a physical system holds knowledge when predictions from its state track causes in the world, defining knowing via intrinsic predictions and weights (frames) measured as derivatives of the system’s responses, and applies this framework to gradient descent, attention heads, transformers, explanation/understanding, and hallucination detection.

## Abstract
What is it for a physical system to know about the world? We propose that knowledge is tracking, and knowing is intrinsic knowledge. A system holds knowledge of the world to the extent that predictions taken from its state track, that is, move as its input does when the world is perturbed. Its intrinsic predictions are reference points fixed by its responses, the inputs it weighs each new item against; the system knows a cause insofar as one of them tracks it. In gradient descent the intrinsic prediction is the network's output, the one target for which the parameter update is zero. At inference, attention heads and gated recurrent units have intrinsic predictions built in, their centres. Training decides which centres track: a head's centre comes to track a cause when the head weighs several items of evidence about it. At the phase change where induction heads arise, a head comes to attend to a token's earlier continuations and its centre to track the continuation. Knowledge composes along causal paths: knowledge that runs through the path a cause takes is an explanation, and knowing that does is understanding. Transformers that answer two-hop questions through the intermediate statement hold an explanation; given a shortcut, they hold the same knowledge without one; when the statements repeat, the heads that hop weigh the copies, and the networks understand the chain. Trained gains are close to optimal, and when a pretrained language model answers from a document, answers that contradict it are marked by how little the document counts. Knowledge, knowing, explanation and understanding thus become derivatives measured from a system's responses.
