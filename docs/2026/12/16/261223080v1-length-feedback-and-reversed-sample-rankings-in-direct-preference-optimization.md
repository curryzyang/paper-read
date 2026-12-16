# Length Feedback and Reversed Sample Rankings in Direct Preference Optimization

- 区域：速读区
- 排名：10
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Hua Qu, Yifan Li, Xiaodong Yuan, Jihong Zhao, Zhaodong Wang
- 机构：Xi'an Jiaotong University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23080v1) · [PDF](https://arxiv.org/pdf/2612.23080v1)

## TLDR
TLDR: Under label noise in DPO summarization, a length-sensitive meta-weighting objective can assign higher weights to flipped preference pairs than to intact ones even when the reward margin ranks them correctly—especially for pairs favoring brevity—and removing or aligning the fitted length component (SDR and SH1-Align) restores more reliable weighting and improves win rates by about 8.7–8.9 percentage points.

## Abstract
Even when its inputs distinguish flipped from intact preference pairs, a meta-learner may assign more weight to the flips. We observe this reversal in direct preference optimization (DPO) for summarization under injected label noise. Among pairs whose observed labels favor the shorter summary, the implicit reward margin supplied to a two-network model ranks intact pairs above flips with an AUC of 0.739, whereas the learned weights yield only 0.261. A supervised outer loss can reward this reversal: when it favors shorter responses, a flipped label that conflicts with the policy can exert a particularly strong push toward brevity. In Dr.DPO, by contrast, a length component can reverse the input-margin ranking. We derive a negative-feedback law along the length coordinate and quantify how adaptive weights attenuate it. In Llama 2 7B experiments with 30% label noise, removing the fitted length component from the weighting score (SDR) raises weight AUC from 0.266 to 0.687 among pairs originally labeled in favor of brevity. Aligning the outer length equilibrium with recent training (SH1-Align) yields 0.742 among observed preferences for brevity, compared with 0.458 for a shared-network baseline. Against a common reference, SDR and SH1-Align improve win rates over their respective baselines by 8.66 and 8.85 percentage points.
