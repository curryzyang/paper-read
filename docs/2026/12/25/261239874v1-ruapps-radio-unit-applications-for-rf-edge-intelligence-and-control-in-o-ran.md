# ruApps: Radio Unit Applications for RF-Edge Intelligence and Control in O-RAN

- 区域：速读区
- 排名：14
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Azuka Chiejina, Xiaowen Tian, Kevin Chuang, Suresh Venkatesh, Vijay K. Shah
- 机构：North Carolina State University, Analog Devices
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39874v1) · [PDF](https://arxiv.org/pdf/2612.39874v1)

## TLDR
This paper proposes ruApps—governed applications executing on the O-RAN Radio Unit—as a way to enable RF-edge intelligence and bounded control using radio-internal observations and actuators, supported by use cases, a reference architecture, and a digital predistortion case study quantifying when RU-local processing is necessary.

## Abstract
Open RAN has steadily moved programmability toward the radio: rApps and xApps optimize the network from the RAN Intelligent Controllers, and dApps bring real-time inference into the Distributed Unit (DU). One tier remains closed. The Radio Unit (RU) is where radio-frequency (RF) signals are generated and observed, where the power amplifier accounts for a substantial share of radio power consumption, and where calibration, linearization, and spectrum state originate; yet its internal capabilities remain largely inaccessible to third-party applications. In this article, we develop \emph{Radio Unit applications (ruApps)}, a concept introduced by the Open Compute Project, into a governed application model for intelligence at the RF edge. A ruApp executes in a managed environment on the O-RU, using approved platform services to observe RF state, process it locally, and request bounded radio actions. We examine the data, control, and timing boundaries that motivate RU-local execution, present several ruApp use cases spanning energy efficiency, RF situational awareness, calibration, sensing, and massive-MIMO processing, and propose a reference architecture comprising governing principles, three logical planes, and embedded and accelerated compute profiles. An analytical digital predistortion case study shows that exporting the oversampled transmit waveform at 16-bit I/Q precision would require 15.7~Gb/s per transmit chain, compared with 6.85~Gb/s for four compressed downlink streams. It further illustrates how feedback-transfer and iterative-control overhead influence the placement of DPD adaptation between the RU and DU. We conclude with implementation challenges and a roadmap for ruApps adoption.
