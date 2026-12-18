# COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks

- 区域：速读区
- 排名：4
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Jin Hyeon Kim, Seonghu Jeon, Hyunkoo Lee, Tongmin Kim, Junsu Kim, MinSeo Kim, Jiwon Kang, Junhyeok Choi, Suhwan Choi, Jaeyoon Jung, Woojin Cheong, Jaeeun Lee, Kyochul Jang, Jisang Han, Hyeongmin Lee, Yuke Zhu, Danfei Xu, Jiajun Wu, Marc Pollefeys, Sunghwan Hong, Youngjae Yu, Seungryong Kim, Yunsung Lee
- 机构：ETH Zurich, Seoul National University of Science and Technology, University of Texas at Austin, KAIST, Seoul National University, Stanford University, MAUM.AI, Georgia Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27404v1) · [PDF](https://arxiv.org/pdf/2612.27404v1)

## TLDR
COOK-E is a new latency-aware human-robot collaboration benchmark for long-horizon kitchen tasks that uses an adaptive VLM-driven human partner and shows that current frontier embodied agents still underperform humans working alone due to compounding manipulation, planning, and inference-latency failures.

## Abstract
Are current embodied policies ready to collaborate with real humans? While reliable human-robot collaboration (HRC) requires the joint evaluation of robot manipulation, planning, communication, and latency, existing benchmarks typically evaluate these capabilities in human-free environments, with scripted partners, or in simplified setups, and they neglect inference latency. Consequently, the ability of current embodied policies to collaborate with humans in practice remains unclear. We introduce COOK-E (COllaborative Open Kitchen-Evaluation), an HRC benchmark comprising five long-horizon kitchen tasks designed to capture the diverse challenges of real-world collaboration, including sequential and parallel collaboration, fine-grained manipulation, time-dependent constraints, and shared-resource constraints. We develop an adaptive human partner that integrates a vision-language model (VLM) with a custom-built state engine to facilitate dynamic collaboration. Evaluations of frontier generalist embodied agents, including GPT-6 Astra, Gemini 4 Argon, Claude Opus 5.5, and Claude Fable 5.2, as well as vision-language-action (VLA) models, show that, on average, human-robot teams perform worse than humans working alone in both simulation and the real world. These robot failures do not arise from a single capability bottleneck but rather from the compounding effects of imprecise manipulation, insufficient planning, and high inference latency, which collectively obstruct shared workspaces and require human recovery. Our metrics capture episode completion, team efficiency, human burden, human delayed time, robot contribution, and robot response, providing a comprehensive assessment of collaborative performance.
