# Digital Twins for Manufacturing Machine Tools: Architecture and Validation Principles

- 区域：速读区
- 排名：2
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Abhishek Hanchate, Vaishnavi Garudkar, Alice Queiroz, Pranav Sundar, Satish T. S. Bukkapatnam
- 机构：Texas A&M University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35557v1) · [PDF](https://arxiv.org/pdf/2612.35557v1)

## TLDR
This paper proposes a purpose-dependent cyber-physical architecture and validation framework for manufacturing machine-tool digital twins—distinguishing them from simulations, emulators, and digital shadows and assessing kinematic and electromechanical fidelity—and demonstrates it on an instrumented CNC platform while explicitly defining the resulting credibility envelope.

## Abstract
Digital twins (DTs) are increasingly used for prediction, monitoring, optimization, and risk-aware decision-making in manufacturing, yet machine-level credibility requirements are often implicit. This paper develops a purpose-dependent architecture, derivation pathway, and validation framework for DTs of manufacturing machine tools. DTs are distinguished from simulations, digital emulators, and digital shadows through physical-asset linkage, automated information flow, state updating, and decision consequence. A machine-tool DT is formulated as a cyber-physical system linking the physical counterpart, sensing, heterogeneous virtual representations, decision and control functions, uncertainty, and intended-use-specific credibility requirements. Derivation strategies for closed- and open-architecture controllers are followed by four validation dimensions: kinematic, electromechanical, structural-dynamic, and process-machine interaction fidelity. The framework is demonstrated on an instrumented Langmuir Systems MR-1 computer numerical control platform. Across six trajectory families, mean planar root-mean-square errors range from 0.37 to 1.10 mm, with 63%-88% of samples within 0.10 mm. A modified Fourier Maximum Modulus Test (FMMT), a function-level hypothesis test, rejects the nominal DT for one steady-state kinematic run but does not reject the feedback-corrected and nuisance-aligned DT. Electrical-current comparisons at four feed settings show agreement in one to three dominant spectral peaks, while amplitude, waveform, and broadband discrepancies remain because the DT omits the idle-condition baseline. The results support initial kinematic credibility and partial frequency-domain electromechanical evidence. Structural-dynamic, process-coupled, cybersecurity, and adaptive-control claims remain outside the present credibility envelope.
