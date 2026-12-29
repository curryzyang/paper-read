# HippoMapping: A Hippocampal-Inspired Cognitive Mapping

- 区域：速读区
- 排名：6
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Duc Pham, Anh Nguyen, Tuan Dang
- 机构：University of Arkansas
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41645v1) · [PDF](https://arxiv.org/pdf/2612.41645v1)

## TLDR
HippoMapping is a training-free, hippocampal-inspired architecture that combines grid, head-direction, boundary, and visual place cells to build stable topological cognitive maps from monocular RGB images, enabling localization and loop closure without IMUs, GPS, or offline training even under appearance changes and limited sensing.

## Abstract
Autonomous navigation in novel environments remains challenging for conventional SLAM systems, especially when vision is partially observed and appearance changes over time. Motivated by the hippocampal navigation system, we propose HippoMapping, a training-free architecture that builds topological cognitive maps from monocular RGB images. The system combines grid cells for path integration, head-direction cells for allocentric orientation, boundary cells for scene geometry, and visual place cells for associating observations with locations. Together, these components support localization and loop closure without IMUs, GPS, or offline training. HippoMapping binds visual, boundary, and heading cues at each map node, adjusts the contribution of odometry and memory using heading confidence, and uses both visual and spatial novelty to decide when a new node should be created. A centroid-preserving graph relaxation step corrects accumulated drift while preserving the map structure. We evaluate the method in AI2-THOR environments and on real-world KITTI Odometry sequences. The results show that HippoMapping can maintain stable topological maps under appearance changes and limited sensing. We plan to release the implementation publicly to support reproducibility.
