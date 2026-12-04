# Reactive-priority current limiting for LVRT of synchronverters

- 区域：速读区
- 排名：10
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Alan Valadez, George Weiss
- 机构：Tel Aviv University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04612v1) · [PDF](https://arxiv.org/pdf/2612.04612v1)

## TLDR
The paper proposes a PCC-voltage-attached current limiter for synchronverters that decomposes the virtual current by instantaneous projection onto the measured PCC voltage and its orthogonal direction, then applies sag-dependent active-current de-loading and reactive-priority allocation to guarantee a feasible current reference during LVRT without a PLL or voltage-aligned dq frame.

## Abstract
Virtual synchronous machines (VSMs) enable grid-forming operation of inverter-based resources, but converter overcurrent limits become critical during point of common coupling (PCC) voltage sags, when grid codes require low voltage ride-through (LVRT) with reactive-current support. This paper proposes a PCC-voltage-attached current limiter that maps the synchronverter virtual current to a feasible current reference without a phase-locked loop (PLL) or a PCC-voltage aligned dq frame. The virtual current is decomposed by instantaneous projections onto the measured PCC voltage vector and its orthogonal direction, yielding its active-direction and voltage-support (reactive) components. Sag-dependent schedules de-load the active (voltage-parallel) component and request reactive current in a grid-code-inspired manner. A feasibility stage guarantees that the reference current is less than the limit current via circular scaling in normal operation and reactive priority allocation during LVRT, with deep-sag safeguards. Simulations of a single machine system under balanced three-phase faults demonstrate bounded currents and reactive priority behavior.
