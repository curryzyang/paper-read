# Decoupled Multi-Kernel Correntropy-Based Invariant Extended Kalman Filter for IMUs

- 区域：速读区
- 排名：8
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Yichen Liang, Shilei Li, Lisheng Kuang, Chongyi Zhong, Dawei Shi, Ling Shi
- 机构：Beijing Institute of Technology, The Hong Kong University of Science and Technology, Scuola Superiore Sant'Anna
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.07990v1) · [PDF](https://arxiv.org/pdf/2612.07990v1)

## TLDR
The paper proposes a Decoupled Multi-Kernel Correntropy-Based Invariant Extended Kalman Filter (DMKCIEKF) that combines Lie-group invariant filtering with multi-kernel correntropy and a decoupled, time-separated magnetometer update to achieve robust IMU orientation estimation under unknown accelerometer disturbances, magnetic interference, and multi-rate sensor measurements.

## Abstract
Inertial Measurement Units (IMUs) are widely utilized in state estimation applications. However, their performance can deteriorate significantly in the presence of unknown disturbances. This paper proposes a Decoupled Multi-Kernel Correntropy-Based Invariant Extended Kalman Filter (DMKCIEKF) for robust IMU orientation estimation. By integrating a multi-kernel correntropy-based filtering mechanism with Lie group theory, the proposed method effectively suppresses disturbances in accelerometer and magnetometer measurements. Moreover, the magnetic vector is projected onto the horizontal plane such that magnetometer measurements contribute exclusively to yaw estimation, while their influence on roll and pitch is eliminated. Combined with a time-separated measurement update scheme, the proposed approach accommodates the rate mismatch between accelerometer and magnetometer measurements. Experiments were conducted to evaluate the orientation estimation performance of the DMKCIEKF under both static and dynamic conditions, with and without magnetic interference. The experimental results demonstrate that the proposed DMKCIEKF consistently outperforms existing estimators in both static and dynamic scenarios. In particular, the root mean square error (RMSE) is kept below $\textbf{0.709}^\circ$ for roll and pitch angles, even under severe magnetic interference.
