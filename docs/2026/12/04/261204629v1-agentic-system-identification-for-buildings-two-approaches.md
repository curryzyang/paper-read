# Agentic System Identification for Buildings: Two Approaches

- 区域：速读区
- 排名：3
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Elad Michael, Armando Mendoza Sanchez, Cary A. Faulkner, Himanshu Sharma, Yan Chen, Draguna Vrabie
- 机构：Pacific Northwest National Laboratory
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04629v1) · [PDF](https://arxiv.org/pdf/2612.04629v1)

## TLDR
This paper evaluates two agentic AI strategies for building system identification—an off-the-shelf agent versus an agent equipped with expert tools—and finds that with sufficient reasoning capacity and computation, agents without custom tooling can match or exceed tool-equipped agents while highlighting practical considerations for engineering integration.

## Abstract
System identification and control methods for buildings are well established, yet widespread deployment remains limited due to integration complexity and the need for specialized expertise. Recent advances in agentic artificial intelligence offer a potential pathway to automate the modeling workflow, reducing the effort required to develop high-quality building models from operational data. In this work, we evaluate two such agentic system identification strategies. In the first, we provide the agent with building datasets, a model validation routine, and high-level instructions, and task it with iteratively constructing and refining models over a fixed number of iterations. In the second, we equip the agent with an expert-developed system identification toolkit, guiding it to use established identification methods during model development. We compare the approaches on their produced model accuracy and cost, as well as investigating the influence of prompt design and agent reasoning capability on performance. Our results show that, given sufficient reasoning capacity and computational budget, agentic systems with no custom tools can achieve performance comparable to or exceeding agents with custom tooling. Beyond model accuracy, we evaluate the structure and documentation of agent-generated outputs and identify key considerations for their use in engineering practice. We discuss observed strengths, limitations, and failure modes, and propose recommended practices for integrating agentic workflows into building system modeling and control applications.
