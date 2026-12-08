# Errata for the AutoLogi English Verifiers: Missing Global Rules, Mis-encoded Constraints, and Unsatisfiable Variants

- 区域：速读区
- 排名：14
- 匹配度：2.7/10
- 来源：arxiv
- 作者：Ziqian Zhang
- 机构：Lehigh University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06329v1) · [PDF](https://arxiv.org/pdf/2612.06329v1)

## TLDR
An audit of AutoLogi’s English program verifiers found missing global rules, mis-encoded constraints, and unsatisfiable task variants, and an independent text-based checker changed 695 of 13,262 Qwen3 output labels for a net −2.68-point pass-rate shift.

## Abstract
AutoLogi grades open-ended logic-puzzle answers with a program verifier for each puzzle. While using the English test set in our own experiments, we found answers that the official verifier accepts although they break a rule stated in the puzzle text, and correct answers that it rejects. We read the official verifier code of the 93 base puzzles behind the 698 tasks we use, without executing it, and wrote an independent checker for each puzzle from its text. 38 of the 93 base puzzles have a demonstrated verifier error, that is, an inconsistency with the text on at least one complete task (39 if we include base puzzle 139, whose official exemption we treat as a relaxation of the printed rule); 43 have a finding under our classification, and in 37 at least one of our labels changes. The findings include global scenario rules that the format check never tests, constraints encoded differently from their text, format checks stricter or looser than the text, and task variants with no solution. On the 13,262 outputs of three Qwen3 models in our experiments, the checker changes 695 labels, a net change of -2.68 points in pass rate; the official labels credit the two smaller models with arrangements our checker rejects and fail some answers of the largest that it accepts. These are effects on our outputs under the current checker, not an AutoLogi-wide error rate. We release the checker, the per-puzzle findings and the corrected labels of our outputs under Apache-2.0, and we thank the AutoLogi authors for a benchmark whose open, program-based design made this audit possible.
