# Superposition and Dilution of Language-Model Watermarks under Multi-Teacher Distillation

- 区域：速读区
- 排名：15
- 匹配度：2.7/10
- 来源：arxiv
- 作者：Jiayu Li
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19098v1) · [PDF](https://arxiv.org/pdf/2612.19098v1)

## TLDR
Independent watermarks from multiple teachers coexist without interference but are diluted by each teacher’s weight in the distilled student—making detection quadratically costly in the number of teachers for soft red–green watermarks, only linearly costly for high-entropy Gumbel watermarks, and easier still for a perfect segregating student, which concentrates full-strength watermarks in a fraction of documents.

## Abstract
Providers watermark the outputs of large language models partly so that a model distilled from those outputs inherits a detectable trace. We ask what happens when a student is distilled from several watermarked teachers, each holding an independent secret key: do the watermarks superpose, and can each still be detected? We give a model in which the question has a sharp answer. Independent keys never interfere: in the student, teacher $i$'s signal is its single-teacher signal scaled by the weight $α_i$ the student gives to teacher $i$. All $K$ watermarks therefore remain detectable, and the only cost is dilution, whose size depends on the watermark and on the student. (i) For red--green watermarks with bias $δ$ and a common base model, a token-mixing student needs $Θ(\log(1/η)/(α_i^2δ^2))$ tokens at false-positive rate $η$ and constant power; with $K$ equal teachers the cost is quadratic in $K$. (ii) For every watermark and every student in our class, $Ω(\log(1/η)/(α_i H))$ tokens are necessary, where $H$ is the per-token entropy; under token mixing, $Ω(\log(1/β)/α_i)$ are also necessary for miss rate $β$. (iii) When the per-token min-entropy is large, a distortion-free watermark (the Gumbel scheme) with a tail-count detector attains these bounds up to constants, so it dilutes linearly, not quadratically. (iv) A perfect student, which reproduces the mixture of the teachers' document distributions, does not superpose the watermarks but segregates them: each document carries one full-strength watermark, no detector finds teacher $i$ in a single document with probability much above $α_i$, and the total cost is linear in $1/α_i$ up to a logarithm. Thus $n$ student tokens can identify $Θ(\sqrt{n})$ equally weighted red--green teachers under token mixing, up to logarithms, against nearly $n$ for Gumbel teachers.
