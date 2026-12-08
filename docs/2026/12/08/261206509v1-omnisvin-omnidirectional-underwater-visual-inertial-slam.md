# OmniSVIn: Omnidirectional Underwater Visual-Inertial SLAM

- 区域：速读区
- 排名：7
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Jinyuan Guo, Ioannis Rekleitis
- 机构：University of Delaware
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06509v1) · [PDF](https://arxiv.org/pdf/2612.06509v1)

## TLDR
OmniSVIn is the first fully omnidirectional underwater visual–inertial SLAM system, using raw dual-opposing fisheye imagery with a double-sphere model and cross-camera tracking/loop closure to achieve robust 360° tracking and globally consistent mapping from a compact action camera, validated on the new OmniAqua cave and shipwreck dataset.

## Abstract
Underwater visual--inertial SLAM (VI-SLAM) is challenged by low visibility, turbidity, color distortion, dynamic illumination, and insufficient texture. We present OmniSVIn, to our knowledge the first fully omnidirectional underwater VI-SLAM system. It processes raw images from a dual-opposing-fisheye action camera using the double-sphere model, preserving 360 degree coverage without remapping or field-of-view loss. Deferred landmark promotion and finite-landmark retention improve landmark persistence and robustness in spite of uncertain underwater observations. Opposing-fisheye tracking and keyframe selection policy, together with cross-camera loop closure, exploit complementary views for steady tracking and full surround revisits to improve global map consistency. We also introduce OmniAqua, the first underwater omnidirectional VI-SLAM dataset, of hours-long challenging cave and shipwreck visual--inertial sequences. On OmniAqua, OmniSVIn maintained uninterrupted tracking and produced globally consistent trajectory estimates and landmark maps. These results demonstrate that robust underwater SLAM is achievable with one compact, lightweight, affordable, omnidirectional action camera.
