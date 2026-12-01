# Tool-Relevance-Aware Cache Eviction with Conformal Guarantees for Agentic Inference

- 区域：速读区
- 排名：12
- 匹配度：3.1/10
- 来源：arxiv
- 作者：Qi Luo, Kunlin Li, Ziwen Wang, Dongsheng Wang, Yun Chen
- 机构：The Hong Kong University of Science and Technology (Guangzhou), Tsinghua University
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34954v1) · [PDF](https://arxiv.org/pdf/2611.34954v1)

## TLDR
TRACE is a tool-relevance-aware KV-cache eviction method for agentic inference that predicts which tool schemas a turn actually needs, prefills only their schema cache, and uses conformal risk control to calibrate the keep size with a distribution-free guarantee on task-success loss, enabling aggressive schema-cache compression without sacrificing task success.

## Abstract
Agentic large language models equipped with many tools spend most of their KV cache on tool schemas, and this schema-dominated portion sets the practical compression ceiling. Existing compression methods are commonly tuned against cheap proxies such as perplexity, and how much of the schema cache a turn actually needs to preserve task success remains unknown. On the Berkeley Function Calling benchmark, a turn exposes about 28 tools while its reference calls invoke an average of 1.7. The schema cache of the uninvoked tools occupies 77\% to 86\% of the prefix, and removing it at prefill leaves task success essentially unchanged, whereas same-count random removal is catastrophic. We turn this finding into TRACE: a lightweight predictor ranks the tools of the current turn, a keep rule prefills the turn's cache with only their schemas, and a conformal layer calibrates the keep size against a risk budget. To our knowledge, this calibration gives the first distribution-free guarantee on the task success an agent loses to cache compression. The best-effort point retains 17\% of the base prefix and 25\% of the long-context prefix at a 3 to 5 point cost, and at risk budget $α=0.10$ the certificate selects a compressed member of the deployed keep-size family in all four model--context settings, a 3.9--6.2$\times$ eviction-only reduction. Per-turn tool relevance, not removed volume, is what makes aggressive schema compression safe, and calibration is what makes it certifiable.
