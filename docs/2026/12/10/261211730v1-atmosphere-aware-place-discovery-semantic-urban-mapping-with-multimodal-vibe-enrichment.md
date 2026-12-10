# Atmosphere-Aware Place Discovery: Semantic Urban Mapping with Multimodal Vibe Enrichment

- 区域：速读区
- 排名：10
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Mikhail Aizinov, Wanyun Ling, Evgenii Kniazev, Chenxi Liu, Ziyue Li
- 机构：Technical University of Munich, Chinese Academy of Sciences, University of Lille
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11730v1) · [PDF](https://arxiv.org/pdf/2612.11730v1)

## TLDR
**TLDR:** VibeMap is an atmosphere-aware urban mapping system that fuses reviews, place photographs, and geographic context into multimodal, vibe-enriched place representations and an interactive discovery plane to enable intent-driven POI retrieval that better captures the experiential “vibe” of urban places than categorical or text-only baselines.

## Abstract
Current geographic information systems rely on rigid, categorical metadata, failing to capture the atmospheric nuances that drive urban exploration. People navigate cities not by administrative labels, but by the alignment between ephemeral intent, a specific vibe or mood, and the experiential quality of a place. To bridge this semantic gap, we present VibeMap, an urban mapping system that centers retrieval on human intent. VibeMap fuses user-generated reviews, place photographs, and geographic context into a unified vector framework. It constructs atmosphere-oriented place representations via two-level Leiden community detection, enriches these with visual attributes from a vision-language model, and optimizes neighbourhood-level coherence through contrastive spatial learning. Users explore high-dimensional embeddings via an interactive Discovery Plane with automatically derived semantic axes. Evaluated on a 320-case adversarial benchmark over a 1,333-POI London corpus, VibeMap improves neighbourhood coherence from 0.621 to 0.758 and outperforms all baselines, including BM25 with hit rate at 10 of 10.6 percent versus 8.8 percent, and state-of-the-art dense retrievers, multilingual-e5-large and BGE-M3. Visual enrichment yields selective gains for visually distinctive categories, with Forest improving by 21 percentage points in hit rate at 10, while text-assigned vibe labels remain more robust for text-rich categories, including Historical, Active, and Relax.
