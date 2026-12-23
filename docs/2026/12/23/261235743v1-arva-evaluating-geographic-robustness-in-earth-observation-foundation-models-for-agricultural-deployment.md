# ARVA: Evaluating Geographic Robustness in Earth-Observation Foundation Models for Agricultural Deployment

- 区域：速读区
- 排名：8
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Akshith Garapati, Rajiv Ranjan, Dharmendra Saraswat, David I. Inouye
- 机构：Purdue University, Plaksha University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35743v1) · [PDF](https://arxiv.org/pdf/2612.35743v1)

## TLDR
The paper introduces ARVA, a multi-scenario evaluation protocol for geographic robustness of Earth-observation foundation models in agriculture, showing that standard ID–OOD gaps miss deployment-critical effects of target-region labels, split definitions, and regional variation, while learned representations do not consistently outperform raw satellite inputs.

## Abstract
Earth-observation foundation models (EOFMs) are commonly evaluated with lightweight probes over frozen representations. Their geographic generalization is typically summarized by a single in-distribution to out-of-distribution (ID-OOD) gap, from a probe trained on source regions and tested on a held-out region. This gap depends on evaluation design and cannot tell deployers how to recover from a transfer failure. We introduce ARVA (Agricultural Robustness across Varied Areas), a protocol that scores probes on the same target-region test examples under three label scenarios: source labels only, a fixed budget mixing source and target labels, and target labels only. It also varies how held-out regions are defined, reports every region, and compares each EOFM representation with raw satellite inputs. We show that the ID-OOD gap misses key aspects of what a deployer needs. Target-region labels improve every setting, and replacing a quarter of a fixed label budget with them gains 1.6-14.8 points on four benchmarks and 7.1-17.7 on a fifth. The ID-OOD gap only partly predicts these gains. Beyond labels, the split definition moves scores by up to 20 points, benchmark averages hide near-zero regional performance, and learned representations do not consistently outperform raw inputs. We release ARVA's splits, cached embeddings, and evaluation harness.
