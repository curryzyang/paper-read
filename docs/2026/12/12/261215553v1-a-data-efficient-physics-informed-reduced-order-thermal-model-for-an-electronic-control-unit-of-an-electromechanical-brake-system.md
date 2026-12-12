# A Data-Efficient Physics-Informed Reduced Order Thermal Model for an Electronic Control Unit of an Electromechanical Brake System

- 区域：速读区
- 排名：4
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Neelakantan Padmanabhan, John Neely
- 机构：ZF
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15553v1) · [PDF](https://arxiv.org/pdf/2612.15553v1)

## TLDR
The paper develops a data-efficient, physics-informed lumped-parameter linear-superposition reduced-order thermal model that uses a physics-based MOSFET power-loss model and single-shot parameter estimation from transient experimental data to accurately and rapidly predict inverter MOSFET and PCBA temperatures in an electromechanical brake ECU, achieving mean absolute percentage errors below 6.1%.

## Abstract
A physics-informed reduced-order thermal model (ROM) for the electronic control unit (ECU) of an electromechanical braking (EMB) system is developed. The model predicts the case temperatures of the inverter MOSFETs as well as the surface temperatures of the printed circuit board assembly (PCBA). The proposed ROM is based on the Lumped Parameter Linear Superposition (LPLSP) methodology. Previous implementations of the LPLSP framework were primarily developed for simulation-based systems exhibiting linear or piecewise-linear behavior. In contrast, the present work extends the methodology to experimentally measured systems in which both the inputs and outputs are affected by inherent nonlinearities, including sensor noise, switching-induced power fluctuations, motor dithering, and other operational effects. A physics-informed power dissipation model and a single-shot parameter estimation framework are introduced to enable direct model development from transient experimental measurements. The resulting ROM predicts temperatures with mean absolute percentages errors below 6.1 % of measured test data across a wide range of operating conditions. The time required for model development is on the order of $O(10^1)$ s, while temperature prediction for previously unseen operating profiles requires only $O(10^0)$ s. The proposed approach provides a computationally efficient and accurate thermal modeling framework for experimentally measured systems and is well suited for reliability assessment, durability studies, life-cycle analysis, and accelerated product development.
