# Monthly Rainfall Forecasting Using Dynamic Bootstrap-Weighted Ensemble of Extreme Learning Machines with Mean Generating Function and Principal Component Analysis

- 区域：速读区
- 排名：12
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Jiansheng Wu, Xing Zhang, Xiaoli Luo
- 机构：Guangxi Meteorological Observatory, Guangxi Science & Technology Normal University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27266v1) · [PDF](https://arxiv.org/pdf/2612.27266v1)

## TLDR
This paper proposes a Dynamic Bootstrap-Weighted Ensemble Extreme Learning Machine (DBW-ELM) that combines MGF-based reconstruction, PCA dimensionality reduction, adaptive residual-weighted bootstrap resampling, and a heterogeneous pool of ELM variants to improve monthly rainfall forecasting, outperforming benchmark models on Guangxi rainfall data.

## Abstract
Monthly rainfall series are strongly nonlinear and nonstationary. We propose a Dynamic Bootstrap-Weighted Ensemble Extreme Learning Machine (DBW-ELM) for monthly rainfall forecasting. The model integrates mean generating function reconstruction, principal component analysis dimensionality reduction, dynamic bootstrap resampling and adaptive boosting: each boosting round trains a base regressor on a bootstrap subset drawn from an evolving sample-weight distribution, so persistently difficult samples receive sustained attention without dominating any individual learner. Base regressors are selected round-robin from a heterogeneous pool of five ELM variants to enrich feature representation. Validated on 888 months of rainfall data from Guangxi, China, DBW-ELM outperforms ELM-AdaBoost, Voting-ELM, XGBoost and LSTM, reducing the testing RMSE by 44.1\% with an NSE of 0.9466 at Liuzhou station and achieving consistent improvements at Guilin and Nanning stations. It also markedly outperforms the climatology and seasonal persistence reference forecasts. DBW-ELM is an accurate, robust and efficient method for operational monthly rainfall forecasting.
