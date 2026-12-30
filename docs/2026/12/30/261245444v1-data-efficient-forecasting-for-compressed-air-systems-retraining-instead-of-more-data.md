# Data-Efficient Forecasting for Compressed Air Systems: Retraining Instead of More Data

- 区域：速读区
- 排名：9
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Vincent Bezold, Nathanael Weckerlein, Felix Schnell, Alexander Sauer
- 机构：Fraunhofer IPA, University of Stuttgart
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45444v1) · [PDF](https://arxiv.org/pdf/2612.45444v1)

## TLDR
Weekly retraining enables compressed air demand forecasting models to maintain accuracy even with up to 90% less training data, reducing data and computational requirements and allowing earlier deployment without long data-collection phases.

## Abstract
Compressed air is a widely used but energy-intensive utility in industry, making demand forecasting an important lever for energy efficiency and intelligent system control. In addition to enabling smarter compressor scheduling, short-term forecasts support the integration of compressed air energy storage as a buffer in flexible manufacturing environments. This study investigates how retraining strategies improve forecast robustness and reduce reliance on large historical datasets. Using two real-world industrial datasets, we benchmark three representative forecasting models: Ridge regression, ExtraTreesRegressor, and LSTM, across different forecast horizons, training data volumes, and retraining frequencies. Our findings show that retraining is essential for maintaining accuracy even when training data is significantly reduced. Weekly retraining allows complex models to preserve performance despite reductions of up to 90 percent in dataset size, thereby reducing both data and computational demands. This also enables earlier model deployment without long data collection phases. The results provide practical guidance for implementing forecasting systems under industrial constraints and support efficient integration of predictive control in compressed air systems.
