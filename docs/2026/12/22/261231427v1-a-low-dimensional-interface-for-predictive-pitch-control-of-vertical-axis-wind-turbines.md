# A Low-Dimensional Interface for Predictive Pitch Control of Vertical-Axis Wind Turbines

- 区域：速读区
- 排名：8
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Fawei He, William Melek, Fue-Sang Lien
- 机构：University of Waterloo
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31427v1) · [PDF](https://arxiv.org/pdf/2612.31427v1)

## TLDR
The paper proposes a low-dimensional trajectory-library interface that converts predicted future normalized power deviation into a scalar adjustment of an azimuth-dependent pitch command for vertical-axis wind turbines, enabling predictive pitch control without high-dimensional trajectory optimization and reducing power standard deviation by 20.5% while maintaining rated power and lowering pitch actuator activity under turbulent inflow.

## Abstract
Above-rated power regulation of vertical-axis wind turbines (VAWTs) requires complete azimuth-dependent pitch trajectories, making direct predictive control of the trajectory high dimensional. This study develops a low-dimensional trajectory library interface in which a scalar wind speed input continuously adjusts the azimuth-dependent pitch command through a preoptimized trajectory library. Predicted future normalized power deviation is converted into a scalar adjustment to this input, allowing future information to modify pitch action while the complete azimuth-dependent structure remains encoded offline. A recurrent sequence model is developed using one rotor period of history and control-relevant inflow, power, and compensation states. For the three-bladed rotor, the recurrence of equivalent aerodynamic configurations at 120deg defines a limiting prediction horizon, while the 60deg midpoint defines the upper boundary of the effective prediction window. Within this window, prediction horizon and predictive compensation strength exhibit a complementary relationship, with longer prediction horizons requiring weaker predictive compensation. Properly matched predictive compensation advances trajectory adjustment and reduces delayed, concentrated feedback corrections. Across 50 independent 600 s turbulent wind realizations spanning instantaneous inflow velocities of approximately 13-29 m/s, power standard deviation decreases by 20.5%, while the fractions of time above 1.05 and 1.10 rated power decrease by 45% and 72%, respectively. Mean power remains near rated and pitch actuator activity also decreases. The proposed interface provides an implementable low-dimensional architecture for introducing predictive information into complete azimuth-dependent pitch control while retaining periodicity and actuator feasibility.
