# ERIBench: A Comprehensive Benchmark for Embodied Reference Interaction in Human-Robot Scenarios

- 区域：速读区
- 排名：11
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Huayu Gu, Menghan Xia, Shaoli Huang, Wenjie Xuan, Juhua Liu, Bo Du
- 机构：Wuhan University, Huazhong University of Science and Technology, AgiBot
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08034v1) · [PDF](https://arxiv.org/pdf/2612.08034v1)

## TLDR
ERIBench is a comprehensive benchmark for evaluating multimodal LLMs on embodied reference interaction—where users combine language and pointing gestures—across five dimensions and 10 tasks (6,535 QA pairs), revealing critical weaknesses in multimodal grounding, spatial reasoning, and safety-aware task planning for reliable human-robot deployment.

## Abstract
With the remarkable advancements in Multimodal Large Language Models (MLLMs) in perception and generation, utilizing them as the central "brain" for embodied agents has emerged as a promising paradigm toward General Artificial Intelligence. While existing evaluation frameworks demonstrate the robust performance of MLLMs across non-interactive embodied tasks, they overlook the critical scenario of Embodied Reference Interaction (ERI). In real-world interactions, users naturally and efficiently combine linguistic and non-linguistic cues (\textit{e.g.}, pointing gestures) to specify target objects and assign tasks. To bridge this gap, we introduce ERIBench, a comprehensive benchmark designed to systematically evaluate the performance of MLLMs in ERI. ERIBench defines five essential dimensions, \textit{i.e.}, Visual Perception, Visual Reasoning, Intent Inference, Safety and Task Planning, covering 10 distinct tasks and 6,535 high-quality question-answer pairs. Extensive experiments conducted on 14 state-of-the-art (SOTA) MLLMs reveal several critical bottlenecks: insufficient capabilities in complex multimodal reference grounding, inadequate understanding of spatial relationships, and significantly struggle with distance-aware boundary safety judgment. While targeted fine-tuning yields certain improvements, it has not yet reached the satisfactory level required for reliable and safe deployment. In conclusion, ERIBench not only serves as a rigorous diagnostic tool for evaluating MLLMs in complex ERI environments, but also provides valuable directions and insights for the development of future safe and precise embodied AI systems. Our code and data are publicly available at https://github.com/HuayuGu/ERIBench
