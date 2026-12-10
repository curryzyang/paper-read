# SOPEG: Short-Term Orbit Prediction and Ephemeris Generation for LEO Satellites

- 区域：速读区
- 排名：4
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Selvan Kannan, Basher Abol, Elham Ahmadi, Fabricio S. Prol, Petri Valisuo, Heidi Kuusniemi
- 机构：University of Vaasa, Tampere University, National Land Survey
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11720v1) · [PDF](https://arxiv.org/pdf/2612.11720v1)

## TLDR
SOPEG is a machine-learning/deep-learning framework that predicts LEO satellite orbits from precise ephemeris data and generates a compact 302-bit ephemeris message, achieving sub-millimeter consistency for about five hours under recursive forecasting while reducing reliance on ground-segment updates.

## Abstract
A machine-learning (ML) and deep-learning (DL) framework for high-precision satellite orbit prediction, SOPEG, is proposed. SOPEG aims at enabling autonomous onboard ephemeris generation in low Earth orbit (LEO) satellite systems. Multiple ML/DL models are trained using precise ephemeris data from the SWARM-A satellite to predict the satellite position and velocity. The models are designed to learn state offsets computed under predetermined time intervals. Comparative analysis demonstrates that a third-degree polynomial regression (PR) model under a non-recursive framework outperforms other models in terms of accuracy and robustness. Moreover, SOPEG maintains sub-millimeter level consistency with a reference precise ephemeris for approximately five hours under recursive forecasting. In this study, we also propose a compact 302-bit ephemeris message structure, which encodes the predicted states with millimeter-level precision into a transmission-ready format. The proposed approach minimizes the dependency on the ground segment updates, offering a scalable solution for orbit prediction in LEO satellite missions.
