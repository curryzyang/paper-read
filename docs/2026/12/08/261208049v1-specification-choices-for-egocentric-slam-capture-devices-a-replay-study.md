# Specification Choices for Egocentric SLAM Capture Devices: A Replay Study

- 区域：速读区
- 排名：7
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Shubhanshu Khatana, Senthil Palanisamy, Abhishek Anand, Satpal Singh Rathore, Pratyush Patnaik, Nishant Chandna
- 机构：FPV Labs
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08049v1) · [PDF](https://arxiv.org/pdf/2612.08049v1)

## TLDR
This replay study varies egocentric SLAM device specifications across over 1,700 runs and three trackers, finding that adding cameras consistently reduces error and synchronization errors consistently degrade tracking, while other specification choices depend on the estimator and must be co-designed with the software.

## Abstract
Head-worn egocentric capture devices track the wearer with visual-inertial odometry, the accuracy of which depends on the device's specification: camera count and placement, field of view, resolution, frame rate, inertial sensor quality, and synchronisation. We study these specification choices by replaying recorded data from the four-camera head-worn rig of the Monado SLAM Dataset, varying one specification entry at a time (holding the physical optics and sensor fixed) so that scene and motion stay fixed, and we repeat every entry but camera count on a second device, the Aria glasses of the Aria Digital Twin dataset. In all, the study rests on more than 1700 replay runs over the three rigs of the two datasets and seven specification entries. We evaluate with three trackers of different design (OKVIS2, Basalt, and OpenVINS) as a robustness check, which separates entries whose effect is the same under every estimator from entries whose effect depends on it. The contribution is methodological, not a new estimator: a replay protocol in which each tracker is checked against a published number and a deliberately broken calibration before use, and we report where it falls short. We find that camera count and synchronisation behave the same under every estimator: adding this rig's side cameras lowers error, while synchronisation errors, whether a few milliseconds of camera-to-IMU offset or a one-frame camera-to-camera offset, increase the error or cause tracking loss. The remaining entries, overlapping views, usable frame rate, inertial-noise tolerance, resolution, and the cheapest way to save compute, depend on the estimator, so the best choice must be co-designed with the software. Replay bounds the estimator-visible effect of a choice, the change in the information reaching the tracker, not the full effect of physically different hardware.
