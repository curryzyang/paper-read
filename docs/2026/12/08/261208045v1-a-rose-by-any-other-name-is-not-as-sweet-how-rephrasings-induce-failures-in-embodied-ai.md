# A Rose by Any Other Name Is Not as Sweet: How Rephrasings Induce Failures in Embodied AI

- 区域：速读区
- 排名：9
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Soumil Datta, Atharv Belsare, Ali Larian, Guanhong Tao, Daniel S. Brown
- 机构：University of Utah
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08045v1) · [PDF](https://arxiv.org/pdf/2612.08045v1)

## TLDR
Small rephrasings of robot instructions, even meaning-preserving ones, cause embodied AI planners to fail consistently across planner designs and foundation models, with planner architecture mattering as much as the backbone model and about one in eight failures hidden by a correct-looking final scene.

## Abstract
A difference of a few words can sometimes create a large change in meaning, but what if the words change and the meaning remains the same? Embodied AI planners can turn open-ended language instructions into robot plans, and, in foundation model-driven robots, these planners often sit above the policy or skill library that acts. Surprisingly, we show that simply rephrasing an instruction can make these planners consistently fail. We test six kinds of rephrasings, from reordering a request without changing its meaning to adding "but not the red one," "only if the basket is empty," or "never mind," on five planner designs and five foundation models. Even though nearly every setup handles plain instructions well, most fail on more than half of the instructions of at least one kind. Furthermore, we find that how a planner is built matters as much as which LLM or VLM it uses as its backbone: with the same model, one planner might wrongly act on instructions it should not, while another will almost never act on instructions where it should. While stronger models are often better, we find they still frequently fail. Finally, we show that simply inspecting the final scene is insufficient to detect failures: about one in eight plans that break the instruction still end with a correct-looking scene.
