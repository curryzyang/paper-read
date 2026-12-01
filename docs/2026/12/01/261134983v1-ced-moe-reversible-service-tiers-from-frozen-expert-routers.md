# CED-MoE: Reversible Service Tiers from Frozen Expert Routers

- 区域：速读区
- 排名：9
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Linxiao Li, Weipeng Cao, Jiongjiong Gu, Tingting Song, Miao Liu, Zhixiang Lu, Fanyue Kong, Zhiying Li, Minxian Xu, Qiuwu Chen, Zhong Ming
- 机构：Guangdong Laboratory of Artificial Intelligence and Digital Economy (Shenzhen), AIGCode Co., Ltd., Chinese Academy of Sciences, Huawei Technologies Co., Ltd., Xiaohongshu Inc., University of Liverpool
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34983v1) · [PDF](https://arxiv.org/pdf/2611.34983v1)

## TLDR
CED-MoE introduces Calibrated Expert Deferral, which enables reversible, budget-calibrated service tiers for frozen MoE models by skipping later experts via a single prefix-relative threshold while preserving native mixture coefficients instead of renormalizing retained weights, yielding better quality than NAEE/ACE at matched compute.

## Abstract
Web services that serve released Mixture-of-Experts (MoE) models must trade quality for cost as traffic changes, yet each router executes a fixed number of experts per token. Skipping experts in a frozen model offers this control, but prevailing skipping rules such as NAEE and ACE renormalize the retained gate weights. We find that this renormalization, which inflates the gain of the expert branch, raises perplexity more than six times as much as changing which experts are skipped. We introduce CED-MoE, which applies Calibrated Expert Deferral (CED). A prefix-relative router score decides which later experts execute, retained experts keep their native mixture coefficients, and one threshold calibrated on unlabeled router traces meets a requested average budget while capping the depth of every token. At matched compute on Qwen3-30B-A3B, CED lowers C4 perplexity by 17.5% relative to both NAEE and ACE, and it wins all 18 calibrated comparisons against NAEE across three MoE families. On GSM8K, CED keeps 96.7% of full-budget accuracy with 60.8% fewer routed expert calls and leads NAEE by 16.9 points. A threshold calibrated once on C4 holds its budget from language modeling to arithmetic generation. Grouped execution converts the saving into up to 1.44$\times$ prefill throughput, and CED runs inside vLLM, where each service tier is one threshold that changes between batches without reloading the model.
