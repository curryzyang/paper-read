# Optimal Consistency-Robustness Tradeoffs for the Learning-Augmented $k$-Server Problem

- 区域：速读区
- 排名：12
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Zhengbin Chen, Yunsen Liang, Xinyu Wang, Jiayi Xin
- 机构：Renmin University of China, National University of Singapore, Shanghai University of Finance and Economics, Tsinghua University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31462v1) · [PDF](https://arxiv.org/pdf/2612.31462v1)

## TLDR
This paper establishes optimal consistency–robustness tradeoffs for learning-augmented \(k\)-server on arbitrary metrics, showing that exact consistency forces worst-case ratio \(2k-1\) even for randomized algorithms, while allowing \(1+\epsilon\) consistency error optimally reduces robustness by \(\Theta(k\min\{1,k\epsilon\})\) deterministically and \(\Theta(k\min\{1,\sqrt{k\epsilon}\})\) randomly, with matching lower bounds and smooth prefix-excess guarantees.

## Abstract
We study the consistency-robustness tradeoff for the $k$-server problem on arbitrary metric spaces with one predicted server index per request. Exact consistency requires the algorithm to match the offline optimum whenever the predicted moves form an optimal solution. We prove that the optimal worst-case competitive ratio under exact consistency is $2k-1$, even for randomized algorithms. For every $k\ge 2$ and $ε>0$, allowing a factor of $1+ε$ on perfect predictions reduces the optimal worst-case ratio by $Θ(k\min\{1,kε\})$ for deterministic algorithms and $Θ(k\min\{1,\sqrt{kε}\})$ for randomized algorithms. The matching lower bounds hold on the line with all servers starting at one point. Both algorithms achieve these robustness bounds while keeping the expected cost at most $(1+ε)\mathrm{OPT}+Cη_{\mathrm{pre}}$ for every $ε\ge 0$, with an absolute constant $C$. Under exact consistency, linear dependence on the prefix excess $η_{\mathrm{pre}}$ is necessary even for a single incorrect prediction.
