# Ora: Real-Time, Long-Context Robot Intelligence

- 区域：速读区
- 排名：6
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Haoru Xue, Tonghe Zhang, Douglas Chen, Wenli Xiao, Chaoyi Pan, Ziqi Pang, Toru Lin, Sumedh Sontakke, Max Fu, Ken Goldberg, Pieter Abbeel, Rocky Duan, Peter Chen, Max Simchowitz, Shankar Sastry, Guanya Shi
- 机构：Carnegie Mellon University, Amazon FAR, UC Berkeley
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49210v1) · [PDF](https://arxiv.org/pdf/2612.49210v1)

## TLDR
Ora is a 9B-parameter robot foundation model that absorbs robot demonstrations directly into a vision-language model by generating natural-language reasoning and discrete robot action tokens in a single interleaved stream, enabling real-time, long-context bimanual control without a separate action expert or planner.

## Abstract
We introduce Ora, a 9B-parameter Realtime Omni Action Model (ROMA), a new paradigm of multimodal, long-context robot foundation models that take text, images, and video as input and autoregressively generate natural-language reasoning and discrete robot actions in a single, interleaved token stream. Rather than bolting a separate action expert, diffusion head, or tool-calling harness onto a vision-language model, Ora absorbs robot demonstrations directly inside Qwen3.5-9B using five fixed discrete FSQ tokens per five-step 30 Hz bimanual chunk, deciding with its first output token at every 6 Hz step whether to reason in camera-grounded text or act within a 166.7 ms budget. Because reasoning and actions share one vocabulary and exact token likelihoods, mid-training on 13.5k hours of grounded embodied reasoning and vision-language data, VLM-supervised Agentic DAgger, and end-to-end on-policy reinforcement learning (Dr. GRPO) run directly on standard LLM infrastructure (Megatron, Miles, and SGLang). From a single generalist checkpoint with no task-specific fine-tuning, Ora follows unseen human video demonstrations in context, recalls objects seen minutes earlier, recovers from failed grasps, adapts to mid-episode human or VLM steering, and executes dexterous real-world bimanual skills. On independent zero-shot physical benchmarks on bimanual YAM robots (Dec. 2026), Ora is the highest-scoring openweights robot model on RoboColosseum (Open Bimanual YAM track, without fine-tuning) and RoboCurve RoboDojo-RC Tier 1 (53.5% score in 32 s, fastest of 19 tested systems), and anchors the real-time Pareto frontier on XDOF Ember-0 (44.7% subtask completion in 3.1 min at 0.13 s prediction latency). We release model weights, training recipes, inference code, and an interactive playground.
