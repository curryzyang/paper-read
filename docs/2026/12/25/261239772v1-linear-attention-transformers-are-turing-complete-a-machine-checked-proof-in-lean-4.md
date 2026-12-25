# Linear-Attention Transformers Are Turing Complete: A Machine-Checked Proof in Lean 4

- 区域：速读区
- 排名：6
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Shaotong Sun
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39772v1) · [PDF](https://arxiv.org/pdf/2612.39772v1)

## TLDR
This paper provides a machine-checked Lean 4 proof that single-layer linear-attention transformers—under vanilla, normalized, and delta-rule variants with exact rational arithmetic and greedy chain-of-thought decoding—are Turing complete, simulating every partial recursive function via counter machines and making halting undecidable, while fixed-precision versions accept only regular languages.

## Abstract
Linear attention replaces the softmax of a transformer with a dot product, so the whole past fits in a fixed-size state matrix. Recent production models use it in most of their layers. We ask whether such a model can carry out any computation, and prove in Lean 4 that it can. For every partial recursive function f, there is one fixed transformer with a single layer that, given the prompt bos a^n and greedy chain-of-thought decoding over exact rational numbers, halts exactly when f(n) is defined and then outputs f(n) in unary. This holds for vanilla linear attention, normalized linear attention and the delta rule, and halting is undecidable for all three. The proof simulates counter machines one token per step: the last token carries the machine's label, and the attention state holds its counters. A Lean proof of Minsky's theorem links counter machines to the partial recursive functions, and all proofs use only Lean's standard axioms. With fixed precision the same models accept only regular languages, so precision is the resource that must grow. Our constructions need O(log t) bits after t tokens for vanilla and normalized attention, and O(t) bits for the delta rule. We compare the model part by part with deployed linear-attention models and with earlier proofs, and we read unbounded precision as an idealization of competence rather than a defect of the result.
