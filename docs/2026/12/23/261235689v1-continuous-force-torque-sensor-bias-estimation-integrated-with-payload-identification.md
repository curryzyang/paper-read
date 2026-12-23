# Continuous Force-Torque Sensor Bias Estimation Integrated With Payload Identification

- 区域：速读区
- 排名：3
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Philippe Nadeau, Miguel Angel Rogel Garcia, Jonathan Kelly
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35689v1) · [PDF](https://arxiv.org/pdf/2612.35689v1)

## TLDR
This paper proposes a framework that continuously estimates force-torque sensor bias, its drift, and the inertial parameters of the gripper and grasped payload from estimated sensor motion, validated in simulation and on real robots with open-source ROS 2 packages.

## Abstract
Force-torque (FT) sensing is critical for precise, contact-rich robotic applications. Six-axis FT sensors are commonly attached to the wrist of robot manipulators to measure the external wrenches acting on the robot end-effector. However, FT sensors exhibit a bias that drifts over time due to thermal and mechanical stresses, among other factors. The bias is commonly modelled as a constant offset, although this assumption does not hold for long-duration tasks. We propose a framework that continuously estimates the FT sensor bias, its drift, and the payload inertial parameters from estimated sensor motion. We validate our framework in simulation and on real hardware, including two real robots and three FT data sources. Our experimental results demonstrate that the gripper and object inertial parameters can be identified simultaneously, with both the sensor kinematics estimator and the bias-payload estimator being essential for accurate identification. We provide open-source ROS 2 packages of our framework's implementation at http://tiny.cc/ft_unbias.
