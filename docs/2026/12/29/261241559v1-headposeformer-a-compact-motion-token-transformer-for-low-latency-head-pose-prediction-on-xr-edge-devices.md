# HeadPoseFormer: A Compact Motion-Token Transformer for Low-Latency Head-Pose Prediction on XR Edge Devices

- 区域：速读区
- 排名：14
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Chaitanya Peshin, Upendra Yanamandra Seetharaman, Aakash Namboodiri, Devansh Jain
- 机构：Carnegie Mellon University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41559v1) · [PDF](https://arxiv.org/pdf/2612.41559v1)

## TLDR
HeadPoseFormer is a compact, low-latency transformer that predicts 200 ms-ahead head orientation for unseen XR users using yaw-invariant motion features and 50 ms motion tokens, achieving 4.52° test error (4.65° on hidden data at 1.2 ms/window on an NPU) and ranking second overall in the ABC Challenge.

## Abstract
Extended-reality (XR) headsets must predict head orientation to hide motion-to-photon latency. We present HeadPoseFormer, a compact transformer that predicts orientation 200 ms ahead for unseen users in the 9th Activity and Behavior Computing (ABC) Challenge. The challenge gives up to 400 past quaternions at 100 Hz, and HeadPoseFormer uses only the latest 100 (1 s). We propose motion features comprising head-frame angular velocity and tilt, which do not depend on the user's facing direction (yaw). In the 200-sample variant, these features reduce error by 11.1% compared with raw quaternions. A convolution block then groups the features into 19 tokens of 50 ms each, which a transformer encodes. Rather than predicting future poses directly, the decoder extrapolates the current angular velocity with learned per-step gains and predicts only a residual correction. With 121,892 parameters, HeadPoseFormer reaches $4.52^\circ$ error at 200 ms on 1,330 BOXRR-23 test users, 19.1% below tuned damped velocity. On the organisers' hidden test data, it scored $4.65^\circ$ at 1.2 ms per window on a Qualcomm neural processing unit (NPU), ranking second overall and joint first for innovation.
