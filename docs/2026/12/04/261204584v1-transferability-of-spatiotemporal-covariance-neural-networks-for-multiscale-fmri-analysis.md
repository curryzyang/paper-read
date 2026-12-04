# Transferability of Spatiotemporal coVariance Neural Networks for Multiscale fMRI Analysis

- 区域：速读区
- 排名：1
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Saurabh Sihag, Andrea Cavallo, Yucheng Zhu, Elvin Isufi, Gonzalo Mateos, Alejandro Ribeiro
- 机构：University of Maryland, College Park, University of Rochester, University of Pennsylvania, University at Albany, SUNY, Delft University of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04584v1) · [PDF](https://arxiv.org/pdf/2612.04584v1)

## TLDR
STVNNs trained on fMRI at one brain-atlas resolution can be transferred to other resolutions without retraining, with theoretical graphon-based guarantees and empirical validation showing preserved BOLD forecasting performance and scale-robust error–age associations.

## Abstract
Brain activity measured with functional magnetic resonance imaging (fMRI) can be represented at multiple spatial resolutions via different brain atlases. However, machine learning models are typically designed for a single resolution and cannot process data at other resolutions. We investigate the transference of spatiotemporal coVariance neural networks (STVNNs) across multiscale blood oxygenation level--dependent (BOLD) activity. STVNNs process multivariate time series using polynomials of the spatial covariance matrix combined with temporal convolutions. Because their number of learnable parameters does not depend on the number of regions, an STVNN trained at one resolution can be applied at any other resolution without retraining. Leveraging graphon theory, we show that if the multiscale data and their covariance matrices are discretizations of a common continuous limit, the outputs of an STVNN applied at resolutions $m_1$ and $m_2$ are close, with a bound that decays as $\mathcal{O}\big(m_1^{-(3ζ/2-1)} + m_2^{-(3ζ/2-1)}\big)$ for $ζ\in(2/3,1]$. On resting-state fMRI from the Human Connectome Project, an STVNN trained to forecast BOLD activity at one resolution retained its performance when transferred to other resolutions, and region-level associations between forecasting error and age persisted across scales. These results motivate forecasting errors obtained from STVNNs as candidate biomarkers robust to the choice of brain atlas.
