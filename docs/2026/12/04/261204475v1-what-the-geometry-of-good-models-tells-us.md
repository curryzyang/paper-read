# What the Geometry of Good Models Tells Us

- 区域：速读区
- 排名：8
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Alexis Fox, Samuel Orellana Mateo, Krish Yadav, Yiyang Sun, Zachery Boner, Cynthia Rudin
- 机构：Duke University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04475v1) · [PDF](https://arxiv.org/pdf/2612.04475v1)

## TLDR
This paper geometrically explains how noise makes simpler, interpretable models competitive within the Rashomon set for linear, logistic, and generalized additive models, introducing a “Rashomon reducibility cost” to characterize when model simplification remains near-optimal.

## Abstract
Practitioners using machine learning on noisy tabular data can often find simpler, more interpretable models with the same accuracy as black box models. In some cases, this is because the noise in the data induces a large Rashomon set, that is, a large set of near-optimal models, which then frequently contains simpler models. However, our understanding of this effect from discrete hypothesis classes --- the Rashomon set's size, the diversity of its predictions, and implicit regularization --- leads to seeming contradictions in continuous hypothesis spaces, and thus does not directly establish whether noise should necessarily induce simpler or more diverse models. We reconcile the seemingly conflicting effects by showing geometrically that noise makes simpler models available through separate mechanisms for linear, logistic, and generalized additive models. We introduce the Rashomon reducibility cost to quantify whether a given model simplification is possible within the Rashomon set, and characterize how this cost changes under general data properties such as label noise. For practitioners working with noisy tabular data, our results suggest that simpler, more interpretable models will be included in the Rashomon set, so that black box models will generally not be needed.
