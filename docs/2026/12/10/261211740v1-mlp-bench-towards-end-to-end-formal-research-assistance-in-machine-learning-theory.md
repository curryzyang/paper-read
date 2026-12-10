# MLP-Bench: Towards End-to-End Formal Research Assistance in Machine Learning Theory

- 区域：速读区
- 排名：2
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Yaowenqi Liu, Ruida Wang, Rui Pan, Yuxing Liu, Yifan Hao, Tong Zhang
- 机构：University of Illinois Urbana-Champaign
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11740v1) · [PDF](https://arxiv.org/pdf/2612.11740v1)

## TLDR
The paper introduces MLP-Bench, a 360-problem Lean benchmark spanning 16 ML-theory topics to evaluate LLMs on forward construction (autoformalization and theorem proving) and backward verification (proof checking and first-error localization), finding that autoformalization remains a major bottleneck (best 27.5% bidirectional-equivalence pass rate), specialized provers solve 0% of theorem-proving problems, and Lean-checked refutations enable more reliable error localization.

## Abstract
Large language models (LLMs) have demonstrated strong mathematical reasoning and autonomous research abilities, yet whether they can assist the rigorous construction and verification of machine learning (ML) theory remains underexplored. Since ML theory rests on precise assumptions and derivations, we ground our study in Lean, which mechanically checks every derivation against its stated assumptions. Mirroring how theory is actually developed and refereed, we frame formal ML theory research as two complementary capabilities: forward construction, which assists theory derivation, and backward verification, which assists reviewing. We instantiate this framework in the Machine Learning Lean Proof Benchmark (MLP-Bench), a 360-problem benchmark spanning 16 topics. Forward construction is realized by two tasks, formalizing natural-language (NL) theorems into Lean statements and proving given Lean statements. Backward verification is realized by a third task, judging whether a proof is correct and, if not, localizing the first erroneous step with Lean-checked evidence. Evaluating 11 models, forward construction remains challenging. Auto-formalization reaches at most a 27.5% bidirectional equivalence (BEq) pass rate against gold Lean statements, with omitted implicit assumptions a major failure mode, and specialized provers solve 0.0% of theorem-proving problems. In backward verification, models localize errors more reliably by constructing Lean-checked refutation than by attempting to prove each step. To our knowledge, MLP-Bench is the first Lean benchmark for end-to-end LLM assistance in ML theory research.
