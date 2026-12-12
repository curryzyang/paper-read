# Adaptive Estimation Architecture for Behind-the-Meter PV, Thermal, EV, and Battery Resources using Physics-Regularized and Activity-Aware Multi-Task Disaggregation

- 区域：速读区
- 排名：9
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Md Fazley Rafy, Anurag K. Srivastava
- 机构：West Virginia University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15503v1) · [PDF](https://arxiv.org/pdf/2612.15503v1)

## TLDR
The paper proposes a physics-regularized, activity-aware multi-task framework that disaggregates 15-minute residential net-meter measurements into PV, thermal, nonthermal, EV, and battery power using resource-specific physical priors and a validation-frozen selector, improving component-level estimation accuracy—especially for PV and EV—over existing behind-the-meter disaggregation methods.

## Abstract
Residential and commercial buildings within Power distribution system increasingly host rooftop photovoltaic (PV) generation, electric-vehicle (EV), and battery storage operating behind-the-meter (BTM). Electric utilities typically do not have direct visibility into the individual BTM resources, that impacts feeder loading, hosting capacity, voltage, and cold load pickup (CLPU). Existing BTM disaggregation methods separate at most two or three BTM resources, and the aggregate power-balance penalties commonly used to inject physics does not address component presence errors, and meter reconstruction may conceal inaccurate resource estimates. This paper proposes a physics-regularized, activity-aware multi-task framework that disaggregates 15-minute residential net-meter measurements into five possible BTM components: PV generation, thermal load, nonthermal load, EV charging, and battery power. Resource-level physical system information helps the PV estimate bounded by a solar-geometry clear-sky ceiling, the thermal estimate is conditioned on degree-hour and comfort-deadband priors, the battery estimate is coupled across time through a differentiable state-of-charge recurrence with efficiency and complementarity constraints, and sparse EV charging is reformulated as charging-event detection followed by conditional rate regression. A validation-frozen selector assigns the statistical or physics-structured source to each component, and a proposed cancellation-ratio diagnostic separates component fidelity from meter measurement consistency. Using data from Austin, TX, the developed algorithms reduces mean component MAE by 3.7%, PV MAE by 14.8%, and EV active-period MAE by 55.3%, raising charging-event F1 to 0.553 and lowering the EV energy error to 5.9%. Additionally, zero-shot evaluation using data from New York confirms that the PV and EV results are consistent.
