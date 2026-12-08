# Chopper: A Merchant-Level Payment Transformer for Credit Card Fraud Detection

- 区域：速读区
- 排名：15
- 匹配度：2.7/10
- 来源：arxiv
- 作者：Claudio Salvatore Arcidiacono, Ryan C. G. Chaves, Roman Y. Enzmann, Georgios Kolovos
- 机构：Mollie, NVIDIA
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06476v1) · [PDF](https://arxiv.org/pdf/2612.06476v1)

## TLDR
Chopper is a transformer pre-trained and fine-tuned on merchant-level payment sequences that uses summary-token attention, rank-based tokenization of high-cardinality identities, and leakage-free fraud-enriched context to detect credit card fraud, outperforming a strong gradient-boosted-tree baseline on an out-of-time set of ~5M payments.

## Abstract
Every card payment processed by a payment service provider must be screened for fraud before it is authorized. Many fraud patterns, such as card-testing bursts and identities reused across unrelated cardholders, only emerge from the stream of payments received by a merchant, and are difficult to capture with per-payment engineered features. In this paper, we present Chopper, a transformer-based model that is pre-trained on merchant-level payment sequences and fine-tuned for credit card fraud detection. Chopper alternates attention within and across payments through a small set of summary tokens per payment, and it introduces two components tailored to payment data: 1) a within-sequence rank tokenization that exposes the repetition of high-cardinality identity attributes, such as card numbers, exactly and with a vocabulary independent of their cardinality; and 2) a leakage-free sequence construction that pairs the merchant's recent payments with a fraud-enriched historical context. On an out-of-time month of approximately 5M payments, Chopper improves over a gradient-boosted tree baseline, whose engineered features include more than 300 context features computed over the same sequences, by 105% in PR-AUC, and by 27% in recall and 12% in partial ROC-AUC at 1% false positive rate.
