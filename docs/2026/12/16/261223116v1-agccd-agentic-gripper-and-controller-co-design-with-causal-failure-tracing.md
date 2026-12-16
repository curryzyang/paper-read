# AGCCD: Agentic Gripper and Controller Co-Design with Causal Failure Tracing

- 区域：速读区
- 排名：3
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Uksang Yoo, Anton Kourakin, Alvin Zhu, Kaiyuan Chen, Shuangyu Xie, Cael Magner, Ken Goldberg
- 机构：University of California, Berkeley
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23116v1) · [PDF](https://arxiv.org/pdf/2612.23116v1)

## TLDR
AGCCD is an agentic AI framework that jointly synthesizes multi-part underactuated gripper mechanisms and closed-loop control code, using causal failure tracing and iterative simulation-guided revision to achieve task-specific robot manipulation.

## Abstract
The manipulation capabilities of a robot depend jointly on its gripper design and controller. Task-level performance provides limited information about how to revise either. We propose AGCCD, an agentic AI framework that designs both a gripper and its controller, synthesizing a multi-part underactuated mechanism for a single-actuator parallel-jaw gripper together with the closed-loop control code that operates it. Given a natural language task description, models of the objects and environment, and success criteria, AGCCD uses a design harness comprising a library of 28 parametric mechanisms, reusable CAD components, physics simulation, and mechanical verification tools. Agents specify the desired mechanism motions, forces, and contact events with respect to gripper actuation as a motion program, synthesize mechanisms and executable control code, trace failures in simulated execution to their causes, and iteratively revise the mechanical design and controller. We evaluate AGCCD on six manipulation tasks that require mechanical sequencing, alignment, force amplification, and reach extension. In preliminary simulation experiments, AGCCD completes all six tasks, whereas stock gripper fingers succeed only on Ethernet cable unplugging, for which AGCCD improves throughput by 446%. Revisions guided by finite-element feedback reduce peak stress by a median of 91%. We also demonstrate a synthesized mechanism on a physical robot. Project website: http://agentic-design.github.io/
