# Let the Reranker Read the Judgment: Long Query-Focused Evidence and a Query-Adaptive Mixture of Experts for Legal Retrieval

- 区域：速读区
- 排名：15
- 匹配度：2.7/10
- 来源：arxiv
- 作者：Surya Saka
- 机构：JudicialMind
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11751v1) · [PDF](https://arxiv.org/pdf/2612.11751v1)

## TLDR
The paper shows that legal retrieval reranking can be substantially improved by giving cross-encoder rerankers long, query-focused excerpts of documents—combining the opening, query-matched passages, and operative judgment text—and then adaptively fusing first-stage and reranker scores with a query-performance-gated mixture of experts, yielding consistent gains across 21 multilingual legal datasets and MLEB benchmarks without training the reranker itself.

## Abstract
Legal retrieval systems rerank the candidates of a dense retriever with a cross-encoder, but they usually show the reranker only the opening of each document or a single matching passage. Legal documents are long, and the text that decides relevance, such as the court's reasoning on the point at issue or a clause deep inside a licence, often lies far from the opening. Current rerankers read up to 32K tokens per query-document pair, so the evidence they see can be selected instead of truncated. We propose long query-focused evidence: for every candidate, an excerpt of up to 16,000 characters that keeps the document's opening, the passages most similar to the query in their original order, and the operative part of judgments. With an off-the-shelf reranker and no training, it raises macro nDCG@10 on 21 legal retrieval datasets in four languages from 79.40 to 81.30 and on judgments of the European Court of Human Rights from 55.8 to 70.9. The gain carries over to a second reranker, and of the three parts of the excerpt the query-matched passages matter most. A query-adaptive fuser, a two-expert mixture of experts gated by query-performance signals and trained across datasets, raises the 21-dataset average to 81.60. Evaluated leave-one-dataset-out, the system scores 89.26 nDCG@10 on the ten original datasets of the Massive Legal Embedding Benchmark (MLEB) and 87.18 on all twelve, against 86.38 and 81.86 for the best published single embedding models. Frozen and run once on three new datasets, its linear and mixture-of-experts variants improve over reranking with short evidence (the opening and the best passage) by 2.42 and 2.57 points (Holm-corrected p=0.0002). The median query takes 0.30-0.49 s.
