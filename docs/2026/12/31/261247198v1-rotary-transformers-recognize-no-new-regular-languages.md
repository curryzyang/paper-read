# Rotary Transformers Recognize No New Regular Languages

- 区域：速读区
- 排名：12
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Xiaoyu Li, Zhizhou Sha, Suozhi Huang, Xu Yang, Zhongzhu Zhou
- 机构：University of New South Wales, FutureMLS, University of Texas at Austin, Princeton University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47198v1) · [PDF](https://arxiv.org/pdf/2612.47198v1)

## TLDR
At fixed precision, rotary position embeddings add no new regular-language recognition power for algebraic or connected-orbit frequencies—contributing at most a modulo-\(q\) counter—whereas at \(\Theta(\log N)\) precision they become immaterial and all such encodings yield exactly \(\mathsf{L}\)-uniform \(\mathsf{TC}^0\), with logarithmic precision also necessary.

## Abstract
We prove that rotary position embeddings do not change the class of regular languages that a causal Transformer of fixed numerical precision can recognize. This holds for every schedule of algebraic frequencies, and therefore for the standard schedule, in which the $d$-th pair of coordinates of queries and keys of even dimension $D$ is rotated at position $n$ by the angle $nβ^{-2(d-1)/D}$, for any algebraic base $β>0$. It holds whether attention sums are rounded once or accumulated from left to right with rounding after every addition, although the class itself grows from the $R$-trivial languages to the star-free languages when the second rule replaces the first. In particular, no such model decides whether its input has even length. For arbitrary real frequencies we give an exact criterion: the class remains unchanged if and only if the orbit of the rotation has a connected closure in the torus. In general, rotations contribute to the regular languages exactly what a counter modulo $q$ contributes, where $q$ is the number of connected components of this closure. For algebraic frequencies the closure is connected because $π$ is transcendental. For left-to-right sums we combine this fact with an ergodic argument, which uses that rounded addition is monotone.
  We complement the collapse with a contrasting result at higher precision. With $Θ(\log N)$ bits for inputs of length $N$ and with polynomial padding, standard rotary and sinusoidal encodings, and under a causal mask also linear biases or no encoding at all, yield exactly $\mathsf{L}$-uniform $\mathsf{TC}^0$. Logarithmic precision is also necessary: for models of constant depth and dimension without padding whose sums are rounded once, recognizing $(ab)^*$ requires $Ω(\log N)$ bits with every fixed schedule of rational frequencies, and also without any encoding.
