# Diagnosing Outer Step Computation in Tiny Recursive Models

- 区域：速读区
- 排名：2
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Christopher Banner, Yousef Nijim
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19236v1) · [PDF](https://arxiv.org/pdf/2612.19236v1)

## TLDR
Swapping carried prediction and latent states between inputs shows that Tiny Recursive Models with identical answer timing can depend on their outer-step state in fundamentally different ways, so final accuracy and the step at which an answer emerges do not reveal how the model computed it.

## Abstract
Final accuracy and the step at which an answer first appears do not establish how a recurrent model computed it. We train Tiny Recursive Model (TRM) variants to compose four random permutations with all input maps visible, then exchange their carried prediction and latent states between inputs. Evaluation uses a held-out test set that training never touched, with 20 donors per recipient and bootstrap intervals. In a post-normalization, detached-training fit, replacing both states immediately before the first accurate outer step preserved the recipient answer (100.0%, 95% CI 99.9-100.0). In two pre-normalization, full-backpropagation fits whose accurate answers likewise first appeared at step 2, replacing the prediction state at that boundary instead produced the donor answer on 98.8% and 96.9% of swaps. One of these fits received no final-answer or halt loss before step 3. After the answer appeared, every fit we tested behaved alike: the prediction state decided the output, and the latent state could be exchanged freely. The same signature appears in a publicly released TRM trained by others on Sudoku-Extreme, where swapping the prediction state left 0.0% of recipient puzzles solved while swapping the latent state cost almost nothing. Identical answer timing can therefore accompany quite different dependence on the carried state. We do not identify which training difference produces each pattern.
