# Continuous Oversight, Selective Deliberation: Event-Triggered Metareasoning for Judgment Revision

- 区域：速读区
- 排名：12
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Yuchen Zhang, Yixiang Hong
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49322v1) · [PDF](https://arxiv.org/pdf/2612.49322v1)

## TLDR
MONITOR is a lightweight metareasoning framework that predicts the expected net correctness gain of reviewing each initial LLM or classifier judgment—accounting for both error correction and harmful revision—and selectively escalates only the highest-gain cases within a fixed budget, achieving higher accuracy than routing and cascade baselines and matching or exceeding full-review accuracy with substantially fewer strong-model calls.

## Abstract
Large language models (LLMs) are increasingly used as judges, but relying on a strong model for every judgment is computationally expensive. Selective review reduces this cost by escalating only some judgments from an inexpensive initial model. A central challenge is to identify which judgments will benefit from review, as an uncertain judgment may remain incorrect while an initially correct judgment may be overturned. We propose MONITOR, a lightweight metareasoning framework that allocates review according to its expected improvement in correctness. Trained on paired initial and reviewed outcomes, MONITOR predicts expected gains in correctness, accounting for both error correction and harmful revision. It scores judgments before invoking the reviewer and selects those with the highest predicted gains within a fixed review budget. Comprehensive experiments spanning LLM judgment and text classification demonstrate higher accuracy than routing and cascade baselines at matched review budgets. Across multiple benchmarks, MONITOR matches or exceeds full-review accuracy with substantially fewer strong-model calls.
