# PiVLA: Physical-Interaction-aware Vision-Language-Action Policy for Force-Sensitive Manipulation

- 区域：速读区
- 排名：5
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Hongyu Lan, Chengxiao Dong, Alessio Caporali, Lei Zhang, Xingbang Tang, Qian Chen, Lisha Huang, Fabio Tosi, Stefano Mattoccia, Jianwei Zhang, Gianluca Palli, Claudio Melchiorri, Matteo Poggi, Ziren Gong
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49205v1) · [PDF](https://arxiv.org/pdf/2612.49205v1)

## TLDR
PiVLA is a force-sensitive vision-language-action policy that learns an intermediate physical-interaction token fusing vision, language, and contact—supervised by safe demonstrated interaction distributions and recurring prototypes—to directly guide a flow-matching action expert, improving safe, load-adaptive manipulation over force-agnostic and conventional force-aware baselines.

## Abstract
Vision-Language-Action (VLA) models produce semantically and geometrically correct motions, yet the same motion can crush or drop an object depending on grasp force. Recent force-aware VLAs treat force as an input or control target but do not represent what interaction a given context calls for. We present PiVLA, a VLA that learns an intermediate physical interaction representation: a dedicated token fusing vision, language, and contact, supervised by per-group distributions of safe demonstrated interaction and recurring interaction prototypes, and used to directly guide a flow-matching action expert. We validate on two real-robot tasks: i) six damage-prone produce categories, each with its own grasp, and ii) appearance-identical cartons with disjoint safe grasp intervals, where the grasp can only be resolved through contact. PiVLA reaches the highest safe success on both tasks against force-agnostic and equal-input force-aware baselines, delivers more cartons of unseen intermediate loads than every baseline, and its readout separates the hidden loads once the object is lifted. Ablations support the combined contribution of physical supervision and direct action guidance to load-adaptive manipulation. Code will be released upon acceptance.
