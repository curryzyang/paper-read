# tenkai: Throughput-Oriented Batched Sampling-Based Motion Planning on GPUs

- 区域：速读区
- 排名：7
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Hirokazu Ishida
- 机构：The University of Tokyo
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49310v1) · [PDF](https://arxiv.org/pdf/2612.49310v1)

## TLDR
**TLDR:** tenkai is an open-source GPU-based batched sampling-based motion planner that compiles robot-specific kernels and assigns one warp per problem from a shared queue to maximize throughput, solving millions of RRT-Connect planning queries per second—up to ~160× faster than single-threaded VAMP on simple Panda problems.

## Abstract
Dataset generation, large-scale evaluation and parallel simulation need many motion plans per second rather than one fast plan. This technical report presents tenkai, an open-source sampling-based motion planner (SBMP) that solves large batches of problems on a single GPU, currently with RRT-Connect. tenkai compiles a robot model into robot-specific GPU kernels and assigns one warp to each problem, with warps taking problems from a shared queue. For example, on simple Panda problems, an RTX 5090 solves 2.2 million problems per second, about 160X the throughput of single-threaded VAMP. Code: https://github.com/HiroIshida/tenkai.
