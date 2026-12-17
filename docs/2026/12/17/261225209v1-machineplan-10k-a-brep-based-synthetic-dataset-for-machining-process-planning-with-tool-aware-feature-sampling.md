# MachinePlan-10K: A BRep-Based Synthetic Dataset for Machining Process Planning with Tool-Aware Feature Sampling

- 区域：速读区
- 排名：14
- 匹配度：2.7/10
- 来源：arxiv
- 作者：Athul Chakkithara Dharmarajan, Elena Arvanitis, Gaurav Ameta
- 机构：Siemens Foundational Technologies, Purdue University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25209v1) · [PDF](https://arxiv.org/pdf/2612.25209v1)

## TLDR
MachinePlan-10K is a publicly available synthetic dataset of 10,000 validated BRep parts generated in Siemens NX, providing tool-aware 2.5-axis machining process plans, simulated in-process workpiece geometries, tool information, machining times, tool paths, and CAD images to support AI research in machining process planning.

## Abstract
We present a dataset developed for machining process planning. The dataset was generated using Siemens Designcenter NX and contains 10,000 unique, validated parts as BRep geometries, along with wireframe and shaded CAD images, associated process plans, in-process workpiece (IPW) geometries, tool information, machining times, and tool paths. The dataset focuses on planar machining operations using 2.5-axis CNC and is intended for research and development in machining process planning. All dimensions are in metric units (mm), and only features that can be machined using tools available in the NX CAM tool library are included. The automated data generation pipeline ensures consistent and accurate labeling, minimizing inter-annotator variability and discrepancies arising from manual annotation. Similarly, leveraging the NX knowledge base ensures that process planning rules are applied consistently and deterministically, eliminating variability due to subjective judgments. The dataset is publicly available at https://doi.org/10.5281/zenodo.21653081
