# The Agent Amendments: Repairing exams for trustworthy evaluation

- 区域：速读区
- 排名：13
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Matthew Hull, Alex Greenhalgh, Jonathan Bodea, Aeree Cho, ShengYun Peng, Ali Payani, Duen Horng Chau
- 机构：Cisco Systems Inc., Georgia Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04609v1) · [PDF](https://arxiv.org/pdf/2612.04609v1)

## TLDR
The paper introduces **Agent Amendments**, a multi-component repair framework for agentic benchmark pipelines such as Agents’ Last Exam that fixes hidden flaws across graders, environments, and harnesses to make evaluations trustworthy—substantially raising model scores (e.g., Qwen3.8-27B gains 8.4 points) and reshaping perceptions of model capabilities.

## Abstract
Rapid LLM releases have created an urgent need for specialized benchmarks to outpace model capabilities that have saturated older tests. To meet this need, recent benchmarks such as Agents' Last Exam (ALE) test multi-step reasoning, agentic tool use, long-context windows, and real-world coding and safety constraints within complex self-contained task completion pipelines. While existing benchmark audits typically target single pipeline components (e.g., only grader, or environment), we discover that pipeline flaws can span multiple components. We introduce the Agent Amendments, repairing hidden flaws uncovered on all components in the task pipeline that skew benchmark results and undermine trust, such as errors erasing context during compaction, causing agents to forget progress; and allowing agents to access the internet when a task disallows it. These repairs lift models' ALE benchmark scores, and significantly boosted some smaller models'. Qwen3.8-27B sees a dramatic 8.4 percentage points gain (scoring 67.4\\%) for Linux tasks run on the ALE-Claw harness, reaching the GPT-6.1 Terra frontier model's (67.8\\%). Consequently, our discoveries and results reshape perceptions of model capabilities.
