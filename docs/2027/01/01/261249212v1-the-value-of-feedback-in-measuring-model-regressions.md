# The Value of Feedback in Measuring Model Regressions

- 区域：速读区
- 排名：15
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Xinche Zhang, Jinhao Li, Zhiyuan Ma, Zhongye Xia, Runmin Gan, Tianlin Huo, Sen Song
- 机构：Tsinghua University, Beijing Academy of Artificial Intelligence (BAAI), Shenyuan Robotics
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49212v1) · [PDF](https://arxiv.org/pdf/2612.49212v1)

## TLDR
This paper shows that even one round of adaptive feedback in estimating a model’s average positive regression loss can achieve the minimax sample complexity of order \(1/\rho\), while fully preplanned sampling incurs an extra \(1+\log\min\{N,1/\rho\}\) factor, and its two-batch estimator improves empirical RMSE by 17.2% over balanced sampling.

## Abstract
A model can improve overall while becoming less reliable on some questions. We ask how many calls suffice to estimate the average drop in success probability, counting gains as zero. Let $ρ$ bound the frequency of an old success paired with a new failure on a bank of $N$ questions. For rare flips and error proportional to $ρ$ but below $ρ/2$, one round of feedback attains the minimax order $1/ρ$ of calls. Planning all calls in advance costs an extra factor of order $1+\log\min\{N,1/ρ\}$, even given exact aggregate frequencies of paired outcomes. At higher precision, preplanned cost can keep growing with bank size after sequential cost stabilizes. In simulations with newly collected choice probabilities, our two-batch estimator reduces mean RMSE by 17.2% over balanced sampling. Early stopping does better in two free-response studies but can miss nearly all the loss when flips are rare.
