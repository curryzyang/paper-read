# Hardness Is Not Enough: What Contrastive Error Audits Identify

- 区域：速读区
- 排名：15
- 匹配度：2.5/10
- 来源：arxiv
- 作者：Dimitrios Diakoloukas, Kyparissis Kyparissis, Theodoros Tsampouris, Dimitrios-Nikitas Nastos, Andreas L. Symeonidis
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47423v1) · [PDF](https://arxiv.org/pdf/2612.47423v1)

## TLDR
This paper proves that harder or more plausible synthetic corruptions cannot certify how well a contrastive error auditor ranks real errors—corruptions indistinguishable by testing difficulty can yield optimal scores that rank real errors in exact reverse—so audits must instead be justified by fidelity to the target error process and evaluated on held-out real target errors against properly labeled controls.

## Abstract
Contrastive error auditors rank pool items by their resemblance to synthetic corruptions, and harder, more plausible corruptions are generally preferred. We prove that no criterion computed from population testing difficulty can certify how well such an auditor ranks real errors. With the pool, error prevalence, representation and real error process held fixed, two corruptions can share the complete binary testing region, and hence the optimal ROC curve, every binary Bayes risk and every $f$-divergence, while their optimal scores rank the real errors optimally and in exact reverse. This holds on every atomless pool with a nonconstant error posterior, at every continuous difficulty level, and an exact criterion decides it on finite pools. Fidelity, in contrast, is sufficient: audit regret is bounded by the ranking discrepancy, at most total variation, between the corruption and the error distribution plus the contrastive AUC shortfall. Representative error labels support selection among independently fixed auditors. Crossed detector interventions, including a prespecified replication, show error-dependent corruption preferences. For two detectors on FB15k-237, these persist at every tested anomaly ratio and in every seed. Image experiments show the dependence at matched measured difficulty. Across human-error studies, harder corruptions audit worse in some and better in others. Synthetic corruptions should therefore be justified against the target error process and evaluated on held-out target errors beside controls fitted with the same labels.
