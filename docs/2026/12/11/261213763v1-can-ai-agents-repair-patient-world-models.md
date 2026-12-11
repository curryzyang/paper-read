# Can AI Agents Repair Patient World Models?

- 区域：速读区
- 排名：10
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Xinye Yang, Yuli Wang, Harrison Bai
- 机构：University of Colorado Anschutz School of Medicine, Johns Hopkins University School of Medicine
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13763v1) · [PDF](https://arxiv.org/pdf/2612.13763v1)

## TLDR
AI agents can sometimes edit a patient world model’s weights to correct a queried drug effect, but they leave the model wrong on unasked doses and can worsen overall outputs, so such repairs should be evaluated against known truth on questions the corrector was not asked to address.

## Abstract
AI agents that edit a patient world model's weights, an instance of weight-space programming, can repair its drug effect on the question asked, yet leave it wrong where no one asked. In simulated intensive care units with known drug effects, Claude and Codex edited trained models, without gradients or the truth, to correct their predicted effects of doubling and halving insulin and norepinephrine. We scored every edit on the questions asked, unasked doses, and every model output. On doubled insulin, 2 of 23 submissions came within a tenth of the true effect by 95% interval, both Claude's on the first model. Even these fail where no one asked: every correction, our reference script included, fails when insulin is stopped, and 19 of the 20 insulin edits fall short when it is tripled. On unchecked outputs, 6 of the 17 submissions on other models pass the fit check yet raise total log loss beyond the spread between training seeds. Replaying the agents' estimation code shows three of the four misses on the first model had the right estimate but an edit falling short. Clinical world-model corrections should be scored with known truth, where the corrector was not asked to look.
