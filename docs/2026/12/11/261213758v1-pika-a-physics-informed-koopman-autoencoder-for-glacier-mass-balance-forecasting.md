# PIKA: A Physics-Informed Koopman Autoencoder for Glacier Mass Balance Forecasting

- 区域：速读区
- 排名：7
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Hardik Iyer, Hetansh Waghela, Akshat Bhalani, Ying-Jung Chen
- 机构：Georgia Institute of Technology, SVKM's Dwarkadas J. Sanghvi College of Engineering
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13758v1) · [PDF](https://arxiv.org/pdf/2612.13758v1)

## TLDR
PIKA is a compact physics-informed Koopman autoencoder that forecasts five years of annual glacier mass balance from historical observations, climate variables, and glacier attributes without satellite imagery, matching a much larger LSTM on a 121-glacier benchmark while offering calibrated uncertainty and interpretable climate-memory timescales.

## Abstract
Anthropogenic warming is driving sustained glacier mass loss worldwide, threatening seasonal meltwater supplies and contributing to sea-level rise. Yet multi-year glacier mass-balance forecasting remains difficult because in situ observations are sparse and geographically biased. We present PIKA, a compact Physics-Informed Koopman Autoencoder that predicts five years of annual glacier mass balance from historical observations, climate variables, and glacier attributes, without satellite imagery. Across a global benchmark of 121 glaciers, PIKA achieves performance comparable to a standard LSTM while using roughly one-ninth as many parameters. It also provides conformally calibrated prediction intervals and exposes a bounded latent memory with an interpretable timescale of about 3.5 years. Seed-paired ablations do not resolve an IID accuracy advantage for any individual component. Instead, we suggest that the model's compact, structured design provides stability and interpretability without requiring a large recurrent network, while sparse in situ observations remain the main limitation on multi-year forecasting. These findings show that lightweight models trained on standard observational and climate data can provide transparent forecasts with calibrated uncertainty, offering a practical foundation for long-term water and energy planning as observational records expand.
