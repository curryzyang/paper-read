# Optimizer Choice at Fixed Token and Time Budgets in Small Transformer and Mamba-2 Language Models

- 区域：速读区
- 排名：6
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Kavin Ravi
- 机构：Chapman University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45397v1) · [PDF](https://arxiv.org/pdf/2612.45397v1)

## TLDR
Under a frozen calibration protocol, no advanced optimizer beats AdamW at AdamW’s completion time, but Muon’s apparent deficit is largely an artifact of its untuned weight-decay scaling and short selection budget: rescaling Muon’s decay makes it outperform AdamW on Transformers while remaining roughly level on Mamba-2.

## Abstract
Optimizer comparisons for language-model pretraining depend on the tuning protocol, the training budget, and whether cost is counted in tokens or in time. We compare AdamW, Muon, Shampoo, and sampled-Fisher K-FAC on Transformer and Mamba-2 language models with about 150M and 300M parameters. Each advanced optimizer acts on the same hidden linear matrices, and an AdamW fallback updates the remaining parameters. The protocol was frozen before the final runs: 376 calibration runs select configurations at 67.1M training tokens, and 48 final runs train on 536.9M FineWeb-Edu tokens with three paired seeds. Under this protocol no advanced arm has lower validation loss than AdamW at AdamW's completion time. K-FAC's mean Mamba-2 validation loss is lower by 0.0010 and 0.0055 nats/token at 1.98 and 2.85 times the training time, with test differences of mixed sign. Muon leads AdamW by 0.87 nats/token on both Transformers at the selection budget and finishes 0.2233 behind on the 300M Transformer. Nine post hoc runs examine Muon's weight decay. Decoupled decay is multiplied by the learning rate, so the untuned coefficient of 0.1 shrinks Muon's matrices 7 to 200 times as fast per update as AdamW's. Rescaling Muon's coefficient to equalize that rate, with nothing else retuned, puts Muon 0.1186 nats/token ahead of AdamW on the 300M Transformer over three seeds, and 0.0715 ahead at AdamW's completion time. On one seed each, the same change puts Muon 0.1564 ahead on the 150M Transformer and within 0.02 of AdamW on both Mamba-2 models. The frozen protocol's Muon result therefore reflects its decay setting and its short selection budget. Calibration consumed 35% of the 658 recorded GPU-hours.
