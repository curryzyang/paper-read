# How much does pretraining contamination help time series foundation models?

- 区域：速读区
- 排名：8
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Runshi Yang, Jyotsna Sehgal, Khashayar Bayati
- 机构：Unilever, University of Toronto
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35071v1) · [PDF](https://arxiv.org/pdf/2611.35071v1)

## TLDR
Pretraining contamination gives time-series foundation models only a small advantage on an audited benchmark—below about 6% of token cross-entropy even for directly leaked data—and planted training windows are hard to detect unless repeated many times.

## Abstract
Time series foundation models are judged by their zero-shot accuracy on benchmark data, but their pretraining corpora come from the same public archives as the benchmarks. A benchmark series may have been seen in training (direct leakage), or series closely related to it may have been (indirect leakage). We ask how large a score difference either is associated with. Comparing with certainly unseen data does not answer this, since such data postdates the model and differs for other reasons, so we take two other routes. First, on daily rain-gauge records whose presence in the released Chronos training files we verify value by value, we compare in-corpus gauges with out-of-corpus gauges from the same network and years. Across four Chronos checkpoints the in-corpus windows are harder, not easier. After adjusting for a difference in intrinsic difficulty, the membership-associated gap is below 5.2% of token cross-entropy when stations are resampled and below 5.7% when nearby gauges are resampled together (one-sided 97.5% limits). Five checkpoints from three families that never listed these gauges show the same gap and, as a covariate-free control, bound it at 5.8%. Four loss-based membership scores and an adaptation probe detect nothing on this benchmark. Second, we plant windows in a training corpus at known doses and continue training six checkpoints from four families. Planted exact copies become detectable after 8 to 80 exposures, depending on the checkpoint and its training schedule, and not at all in Moirai; by our estimate from the published sampler, Chronos pretraining shows each day of these records in about one training crop and almost never a whole window. TimesFM is the only family whose planted near-duplicates and blends both pass the share test, and Chronos shows a weak blend signal at 320 exposures. On the benchmark we could audit, the membership-associated gap is small.
