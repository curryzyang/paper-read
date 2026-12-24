# A Tell Is Not a Cartel: When Informative Prices Look Like Algorithmic Collusion

- 区域：速读区
- 排名：15
- 匹配度：3.0/10
- 来源：arxiv
- 作者：Rohan Pandey, Shree Murthy
- 机构：Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37828v1) · [PDF](https://arxiv.org/pdf/2612.37828v1)

## TLDR
In a deep reinforcement-learning logit duopoly, informative rival prices and profit losses under signal scrambling do not by themselves evidence algorithmic collusion, because zero-patience learners that cannot collude reproduce those informational traces and scrambling losses, while intervening on only the price the rival sees barely changes collusion.

## Abstract
When one pricing algorithm knows more about demand than its rival, its prices can reveal what it knows. It is tempting to conclude that the algorithms coordinate by signalling: the rival's price becomes informative about demand, and profits fall when the signal is scrambled. We test this account with deep reinforcement learners in a continuous-time logit duopoly. We first prove that competitive prices pass through at most one fifth of a demand shift, while joint-monopoly prices pass through at least twice as much as competitive ones, and that short-sighted competitors leave the same informational traces as signalling firms. We then train zero-patience twins, which cannot collude by construction. They show more information in the uninformed firm's price than patient learners ($0.78$ against $0.45$ nats) and broadly similar losses under scrambling, while earning less than competitive profits. Replacing only the price the rival sees, and not the price customers pay, changes the collusion index of finished policies by about $0.02$ or less in our baseline markets. The profit advantage of one-sided information is itself fragile: it is significant at all five noise levels in our main grid, but falls from $0.29$ to $0.04$ when one of them is repeated on fresh seeds, and it never reliably exceeds that of shared information. A placebo signal leaves open whether information matters during learning. On their own, informative prices are not evidence of collusion, and tests for signalling need a control that cannot collude.
