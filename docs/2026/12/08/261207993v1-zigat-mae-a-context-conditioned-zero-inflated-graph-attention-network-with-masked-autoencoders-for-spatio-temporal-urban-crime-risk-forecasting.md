# ZIGAT-MAE: A Context-Conditioned Zero-Inflated Graph Attention Network with Masked Autoencoders for Spatio-Temporal Urban Crime-Risk Forecasting

- 区域：速读区
- 排名：5
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Diego Saldaña-Ulloa
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.07993v1) · [PDF](https://arxiv.org/pdf/2612.07993v1)

## TLDR
ZIGAT-MAE is a context-conditioned, edge-weighted graph attention model over H3 hexagons that combines dual Zero-Inflated Poisson heads, FiLM-based environmental modulation, and masked-autoencoder pretraining with ghost imputation to forecast short-term urban crime risk from sparse, heterogeneous spatio-temporal data, achieving highly calibrated performance across nine Mexican cities.

## Abstract
Predicting urban crime struggles with zero-inflated sparsity, rigid spatial grids, and heterogeneous data reliability. We introduce ZIGAT-MAE, a context-conditioned graph attention network forecasting short-term risk on H3 hexagonal grids. Without explicit temporal modules, it fuses dynamic history, static attributes, and environmental context via edge-weighted graph attention, modulated by feature-wise linear modulation (FiLM). The model estimates Zero-Inflated Poisson (ZIP) parameters using dual heads for localized high-reliability and broad high-volume data streams, optimized jointly with dynamic loss balancing. A self-supervised masked autoencoder (MAE) pretraining reconstructs static vertex features across cities, combined with a ``ghost-imputation'' strategy that stochastically down-weights unreliable history. Evaluated on nine Mexican cities using a strict temporal split, ZIGAT-MAE achieves a 0.942 ROC-AUC and an average precision 194X baseline prevalence, maintaining strict calibration. Flagging the top 5% of risky cells per shift captures 72% of incidents, greatly exceeding fixed historical baselines. Ablations prove MAE pretraining and supervised zero-inflated tuning are synergistic. Finally, a Gini of 0.96 confirms extreme spatial crime concentration, underscoring the model's value for targeted resource deployment.
