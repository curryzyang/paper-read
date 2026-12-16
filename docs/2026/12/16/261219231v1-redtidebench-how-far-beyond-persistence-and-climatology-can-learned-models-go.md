# RedTideBench: How Far Beyond Persistence and Climatology Can Learned Models Go?

- 区域：速读区
- 排名：9
- 匹配度：3.4/10
- 来源：arxiv
- 作者：Shengji Jin, Yao Yao, Haibo Xu, Nuojunxi Zhang, Yonggang Liu, Chuanmin Hu, Yi Sheng
- 机构：University of South Florida
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19231v1) · [PDF](https://arxiv.org/pdf/2612.19231v1)

## TLDR
RedTideBench introduces a multi-source benchmark for weekly *Karenia brevis* bloom forecasting and finds that learned spatiotemporal models achieve only marginal gains over persistence and climatology, particularly when predicting new bloom emergence.

## Abstract
Forecasting harmful algal blooms (HABs) requires not only predicting the evolution of existing blooms but also anticipating when and where new blooms will emerge. However, it remains unclear how much predictive skill modern spatiotemporal models can achieve beyond simple persistence and climatological patterns. To systematically investigate this challenge, we introduce RedTideBench, a multi-source benchmark for weekly Karenia brevis bloom forecasting on the West Florida Shelf. RedTideBench aligns 870 weeks of 1-km bloom maps with 23 input channels from 10 data sources and establishes unified evaluation protocols for two complementary tasks: forecasting active blooms and anticipating bloom emergence under bloom-free conditions. These tasks present substantial challenges, as blooms occupy less than 1% of shelf pixels, satellite-derived labels contain observation gaps, and simple historical and seasonal priors provide strong forecasts. We systematically evaluate nine deep spatiotemporal models and four classical machine learning methods against persistence, climatology, and other task-specific baselines. Even the best-performing learned method improves forecasting CSI over persistence by only 0.0088, while active-bloom onset warning barely exceeds a simple spatial dilation baseline. Under bloom-free conditions, the best onset-warning F1 reaches 0.352, compared with 0.290 for seasonal climatology. Furthermore, incorporating additional environmental sources or even providing oracle future drivers does not consistently improve performance. These findings expose a fundamental challenge for current spatiotemporal forecasting methods: extracting predictive information about rare bloom events beyond strong historical and seasonal priors. RedTideBench provides a standardized testbed for investigating this challenge and advancing geospatial forecasting under sparse and incomplete observations.
