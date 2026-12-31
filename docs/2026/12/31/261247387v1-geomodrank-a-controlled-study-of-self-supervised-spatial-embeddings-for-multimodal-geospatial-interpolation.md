# GeoModRank: A Controlled Study of Self-Supervised Spatial Embeddings for Multimodal Geospatial Interpolation

- 区域：速读区
- 排名：2
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Ocheme Anthony Ekle
- 机构：Tennessee Technological University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47387v1) · [PDF](https://arxiv.org/pdf/2612.47387v1)

## TLDR
In a controlled synthetic geospatial benchmark, GeoModRank’s self-supervised embeddings outperform coordinate-only interpolators, but their advantage is matched by simple feature-aware neighborhood-mean baselines and even untrained random-weight encoders, showing that learned spatial embeddings do not by themselves explain the gain and that feature-aware baselines, untrained encoders, and spatially blocked splits are essential controls.

## Abstract
Self-supervised embeddings of geographic regions are increasingly used as general-purpose inputs for environmental and health prediction, but it is often unclear how much of their benefit comes from learning. We study this question in a synthetic setting where the data-generating process and the irreducible noise are known. We present GeoModRank, a modality-aware graph neural network trained by masked reconstruction with a Laplacian smoothness term, and evaluate its embeddings on region-level interpolation over 20 independently generated datasets. GeoModRank with a ridge regressor outperforms inverse distance weighting, k-nearest neighbors, and kernel regression on coordinates, and its error is within 2% of the noise floor. This advantage does not isolate the effect of learning. A ridge regressor on the raw features and their neighborhood means matches GeoModRank, and so does the same network with random, untrained weights. When whole spatial clusters are held out, the neighborhood-mean baseline is significantly better than GeoModRank. Coordinate-only baselines therefore overstate the value of learned spatial embeddings when the embeddings also see covariates. We recommend three inexpensive controls for such studies: feature-aware baselines, untrained encoders, and spatially blocked splits. Code and data generators are public.
