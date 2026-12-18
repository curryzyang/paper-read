# Evaluating Foundation Models and Language Reasoning over Explicit and Implicit Command Understanding for Indoor Navigation

- 区域：速读区
- 排名：6
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Wei Liu, Jianyang Tang, Leia Stirling
- 机构：University of Michigan
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27440v1) · [PDF](https://arxiv.org/pdf/2612.27440v1)

## TLDR
This paper presents a two-stage indoor navigation pipeline that combines foundation-model perception (GroundingDINO, SAM, CLIP) with a structured scene graph and LLM/RAG reasoning to handle explicit and implicit natural-language commands, finding that navigation success depends mainly on perception fidelity and scene-graph quality rather than retrieval depth.

## Abstract
Indoor robots typically rely on predefined, region-based navigation, which limits their capability of interpreting natural language commands. This paper presents a two-stage, lightweight pipeline that integrates foundation models including GroundingDINO, Segment Anything Model (SAM), and Contrastive Language-Image Pre-Training (CLIP) with a structured scene graph and LLM-based reasoning with Retrieval-Augmented Generation (RAG) mechanism. The system interprets both object-driven, explicit commands and users' intent-driven, implicit commands. We systematically evaluate four factors: perception backbones, reasoning retrieval depth, command types, and objects' relation attributes. Our experimental results demonstrate that the downstream navigation performance is primarily subject to perception fidelity and scene graph quality rather than retrieval depth. Adding CLIP-embedding did not consistently improve our semantic map quality. Object-wise adjacency relationships led to increased success rates when using explicit commands. Implicit commands achieved higher success rates than explicit ones due to multiple appropriate truth outcomes. As users will have specific goals in mind, these findings suggest that intent-driven navigation systems need to consider methods for achieving goals even with language ambiguity. These observations highlight that robust perception and structured representation serve as critical foundations for natural language-driven indoor navigation.
