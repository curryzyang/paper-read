# OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements

- 区域：速读区
- 排名：9
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Junshan Huang, Xiyu Ke, Jintong Li, Litao Liu, Duo Zhang, Jingjin Yu
- 机构：Rutgers University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04581v1) · [PDF](https://arxiv.org/pdf/2612.04581v1)

## TLDR
OrganizeIt converts an underspecified “organize it” request into a tidy tabletop arrangement by generating a tidy preview image and then compiling its relational structure and metric details into jointly constrained, executable object poses, validated against baselines with VLM/human judgments and real-robot trials.

## Abstract
We present OrganizeIt, a framework that uses visual and commonsense priors for open-ended tabletop organization. Given an RGB-D observation of a cluttered scene and a brief instruction (e.g., "organize it"), a vision-language model (VLM) infers the intent as an object-wise organization plan, which an image generator renders as a tidy preview; OrganizeIt then carries out the arrangement. The preview, however, commits in pixels rather than in directly usable poses. A key insight we establish is that tidiness is a joint function of object-object spatial relationships and each object's individual placement and pose: registering objects independently recovers only the latter, and the uncoupled errors leave the depicted rows and alignments ragged. We parse the preview through two channels. The VLM channel compiles the depicted relational structure into an arrangement program with open metric parameters; the perception channel fills them by registering reconstructed meshes against the preview, supplying the spacings, offsets, and off-axis orientations language cannot state precisely. Evaluating the completed program derives all target poses jointly, so placements and relations hold by construction, and the same program drives execution. For validation, we build the OrganizeIt dataset: 1,000 human-verified messy-tidy pairs spanning 74 daily activities, 100 object categories, and 766 assets, with an open-ended pairwise evaluation protocol. Three independent VLM judges all directionally prefer OrganizeIt over SG-Bot on its own 90-scene benchmark, by at least 17.8 tidiness points, and a human study confirms these verdicts track human judgment. Across 1,000 scenes, the full system's tidiness win rate exceeds its loss rate against either single-channel ablation by at least 32.9 points, and real-robot trials in four tabletop domains demonstrate physical execution.
