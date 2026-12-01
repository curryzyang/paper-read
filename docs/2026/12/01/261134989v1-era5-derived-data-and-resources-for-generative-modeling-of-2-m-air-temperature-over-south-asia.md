# ERA5-Derived Data and Resources for Generative Modeling of 2-m Air Temperature over South Asia

- 区域：速读区
- 排名：4
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Siddharth Rout
- 机构：University of British Columbia, Northeastern University
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34989v1) · [PDF](https://arxiv.org/pdf/2611.34989v1)

## TLDR
The paper presents a machine-learning-ready 40-year, 3-hourly, 0.25° ERA5-derived 2-m air temperature dataset for South Asia with preprocessing and climatological statistics, and demonstrates its utility for conditional generative flow-matching of spatially coherent temperature fields.

## Abstract
Reliable, high-resolution temperature datasets are essential for characterizing regional climate variability, developing data-driven weather and climate applications, and benchmarking machine-learning methods for geophysical data using personal computers or workstations. We present machine learning resources and applications for a 40-year, 3-hourly, 0.25° gridded sub-sampled dataset of 2-m air temperature derived from ERA5 over South Asia and surrounding regions for 1985--2024. The dataset provides spatially and temporally consistent near-surface temperature fields. With machine-learning-ready preprocessing, including temporal conditioning by day of year and 3-hourly time of day, standardized data representation, and predefined training and testing periods, these characteristics facilitate reproducible experimentation with spatiotemporal learning and generative modeling while preserving seasonal and diurnal temperature variability. To demonstrate the utility of the dataset for artificial intelligence applications, we employ deterministic generative flow matching to generate spatially coherent temperature perturbations and temperature fields conditioned on day of year and time of day. The resulting fields are evaluated against the corresponding ERA5 temperature statistics and spatial characteristics. To facilitate reproducibility and reuse, we provide the processed dataset, training and generation code, and precomputed climatological mean and standard deviation fields for each day of the year and 3-hourly time of day. Together, these resources provide an accessible ML-ready framework for research in spatiotemporal machine learning, generative modeling, climate-data analysis, uncertainty quantification, and regional temperature variability across South Asia and surrounding regions.
