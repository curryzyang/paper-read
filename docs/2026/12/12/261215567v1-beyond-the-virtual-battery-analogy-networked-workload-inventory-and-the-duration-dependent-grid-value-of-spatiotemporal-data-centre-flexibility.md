# Beyond the virtual-battery analogy: Networked workload inventory and the duration-dependent grid value of spatiotemporal data-centre flexibility

- 区域：速读区
- 排名：8
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Fei Li, Hong Liu, Hailiang Luo, Ziyong Li, Li Zhu, Haichao Liu, Yuqi Shi
- 机构：Beijing University of Posts and Telecommunications, China Mobile Group Design Institute Co., Ltd.
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15567v1) · [PDF](https://arxiv.org/pdf/2612.15567v1)

## TLDR
The paper argues that data-centre flexibility should be modeled and accredited as a deadline-constrained networked workload inventory—not a virtual battery—because its grid value depends jointly on direction, duration, location, baseline, and recovery, and ex-post responses can substantially overstate firm deliverable capacity.

## Abstract
Computing queues are often treated as virtual batteries, although unfinished work is a service obligation rather than conserved electrical energy. We formulate migratable data-centre load as a networked inventory with cumulative admission-completion constraints, dynamic power usage effectiveness, migration friction and co-optimized regional dispatch. In 100 controlled realizations, joint spatiotemporal scheduling reduces grid operating cost by 7.00% (bootstrap 95% interval 6.94-7.05%), emissions by 6.09%, and curtailment by 53.0%. A trace-informed replay using Alibaba workloads and RTS-GMLC profiles across 52 non-overlapping windows reduces the operating objective by 0.85% (0.71-0.99%) and curtailment by 19.0%, while the facility-energy interval crosses zero. At 90% empirical coverage, ex-ante upward capacity declines from 14.69 MW at 1 h to 4.53 MW at 24 h, whereas downward firm capacity is zero. A separate diagnostic shows that selecting events after observing the response inflates apparent 1-h capacity by 32.56 MW upward and 203.77 MW downward. Moreover, a scalar-queue commitment overstates controlled 12-h capacity by 6.65 MW, with 13.6% nondeliverable energy; the state-of-charge abstraction also incurs 6.53% mean absolute energy drift. These results show that flexibility value is governed jointly by service stock, grid conditions and causal eligibility, and that impressive ex-post responses can disappear under reliability-oriented accreditation. Computing flexibility must therefore be accredited by direction, duration, location, baseline and recovery, not by a single battery rating.
