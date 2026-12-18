# Miro: Predicted Covariates as an Internal Reference for Forecast Revision in Time Series World Models

- 区域：速读区
- 排名：2
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Yangyou Liu, Yutong Xia, Yuankai Wu
- 机构：Sichuan University, National University of Singapore
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27313v1) · [PDF](https://arxiv.org/pdf/2612.27313v1)

## TLDR
Miro is a time-series world model that jointly predicts future targets and covariates, then uses its internally predicted covariates as a prior reference to update them via a Kalman-inspired gain and revise target forecasts, improving accuracy under clean, noisy, and missing external forecasts.

## Abstract
Forecasting electricity prices or solar power often relies on external forecasts of future demand or weather, yet existing models treat incoming covariates as static inputs, bypassing internal covariate rollout or discarding it once an external forecast arrives. Even an accurate external forecast, however, carries opposite innovations depending on the model's prior expectation. We introduce Miro, a time series world model that brings horizon-wide state updating to future covariate space: it jointly predicts a coupled prior over future targets and covariates, updates predicted covariates via a Kalman-inspired gain, and revises targets from both updated covariates and their shift. Keeping both preserves the prior expectation even under full trust, while separating local covariate updates from a multi-step target gate lets nearby forecasts inform missing steps. Under a shared frozen prior, reading predicted covariates lowers five-task MSE from 0.271 to 0.255 with external forecasts (no average gain when zeroed); across 12 benchmarks, Miro improves clean accuracy over WorldTS and cuts strong-noise error by 19.8% over noise-trained WorldTS.
