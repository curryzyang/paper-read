# Power Grid Representation for Large Language Models: A Case Study on Voltage Control

- 区域：速读区
- 排名：5
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Juliane Meyer zu Köcker, Jonas Augustin, Rico Schrage, Astrid Nieße
- 机构：OFFIS - Institute for Information Technology, Carl von Ossietzky Universität Oldenburg
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29486v1) · [PDF](https://arxiv.org/pdf/2612.29486v1)

## TLDR
This paper evaluates how different representations of power-grid topology and measurement data affect LLM-based voltage control, finding that representation format and model choice significantly influence solution quality and runtime, with JSON structural representations consistently outperforming plain text.

## Abstract
Power system operation requires handling complex physical constraints and responding to unexpected events, where optimization-based tools may not always provide practical guidance. Large language models (LLMs) offer a new way to reason about such situations using natural-language descriptions of system states. In this paper, we explore different ways to represent power grid data (measurements and topology) as a basis for solving an operational task, here voltage control, using LLMs. We compare the results with a baseline solution obtained with a conventional optimal power flow solver. In our study, we include two differently sized power grids, seven data representation choices, and two large language models. Our experiments indicate that both representation format and model selection significantly affect solution quality and runtime. In particular, using JSON as the grids' structural representation consistently outperforms plain text.
