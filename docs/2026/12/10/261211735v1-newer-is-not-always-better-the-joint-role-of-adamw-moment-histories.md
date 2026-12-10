# Newer Is Not Always Better: The Joint Role of AdamW Moment Histories

- 区域：速读区
- 排名：7
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Mingyu Gao, Changhong Cai, Yijun Liu, Qingfu Zhu, Wanxiang Che
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11735v1) · [PDF](https://arxiv.org/pdf/2612.11735v1)

## TLDR
This paper shows that AdamW moment histories must remain coherent—mismatching a newer first moment with an older second can be far more disruptive than restoring an older paired state—and proposes retaining the second moment while reconstructing the first, which cuts checkpoint payload by one-third while preserving near-full validation quality across model scales from 34M to 7B parameters.

## Abstract
Controlled AdamW moment transplants reveal a recurring asymmetry across model families and scales from 34M to 7B parameters: pairing a newer first moment with an older second moment can be far more disruptive than restoring an older, coherently paired state. We explain this pattern through history coverage: when the second moment covers the gradients represented in the first, a weighted Cauchy-Schwarz bound controls their ratio. The bound predicts how $q=β_1^2/β_2$ changes sensitivity within the covered region, supported by two controlled parameter paths and an external-model test. Equal-radius interventions in a 70M output head show that mismatch-induced directions produce much larger validation-loss responses than covered and random directions, revealing an effect that update magnitude alone cannot explain. Extended continuations reveal trajectory displacement that outlasts inherited moment differences. This leads to a coherent-moment envelope and a practical recovery policy: retain the second moment and reconstruct the first. At four native OLMo recovery states, this policy reduces checkpoint payload by one third while maintaining near-FULL late validation quality. An envelope-based reconstruction from the first moment greatly improves on zeroing the second, yet retaining its actual history gives better recovery at the same payload. The one-third saving also composes with BF16 checkpoint storage while preserving near-FULL late quality.
