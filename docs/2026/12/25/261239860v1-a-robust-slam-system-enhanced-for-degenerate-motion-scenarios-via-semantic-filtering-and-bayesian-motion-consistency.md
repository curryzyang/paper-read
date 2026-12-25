# A Robust SLAM System Enhanced for Degenerate Motion Scenarios via Semantic Filtering and Bayesian Motion Consistency

- 区域：速读区
- 排名：7
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Sheng Xu, Jianlong Deng, Rongli He
- 机构：Guangdong University of Technology, Guangdong Provincial Key Laboratory of Sensing Physics and System Integration Applications
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39860v1) · [PDF](https://arxiv.org/pdf/2612.39860v1)

## TLDR
This paper proposes a robust visual SLAM framework that combines lightweight YOLO-FASTEST semantic filtering, multi-frame Bayesian motion consistency for dynamic feature discrimination, and adaptive multi-metric keyframe selection to improve trajectory accuracy and map completeness in degenerate motion scenarios while maintaining real-time performance without inertial measurements.

## Abstract
Dynamic SLAM methods based on epipolar constraints provide a simple and efficient solution for distinguishing dynamic features. However, such constraints tend to fail under geometrically degenerate motion scenarios, such as pure rotation, long-range linear motion, or coplanar scene structures, leading to misclassification of dynamic features, trajectory drift, and inaccurate map reconstruction. To address these challenges, a parallel SLAM framework is proposed, integrating semantic guidance, degeneracy-aware dynamic feature discrimination, and robust keyframe selection to handle degenerate motions. Without requiring inertial measurements, the proposed method relies solely on visual information to enable dynamic feature removal, avoiding IMU drift. Specifically, a lightweight object detection module is introduced using the fast and compact YOLO-FASTEST model, enabling efficient semantic perception to provide prior information for dynamic point removal. Furthermore, a multi-frame Bayesian motion consistency criterion is proposed that jointly considers camera motion priors and observation residuals of feature points to enable dynamic feature discrimination in degenerate scenarios. In addition, an adaptive multi-metric keyframe insertion strategy is designed, jointly considering pose change magnitude, image entropy variation, and the ratio of constrained pixels, to enhance keyframe selection under motion-degenerate scenes. Experimental results demonstrate that the proposed method achieves superior trajectory accuracy and map completeness under various dynamic interference conditions, while maintaining real-time performance.
