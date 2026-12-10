# A Comparative Analysis of Few-Shot Learning Models for Text-Based Diagnosis of Crop Pests and Diseases in Ghana

- 区域：速读区
- 排名：14
- 匹配度：2.8/10
- 来源：arxiv
- 作者：Nana Benyin E. N Essel-Biney, Isaac K. Y Aboah
- 机构：University of Ghana, Young African Research Academy (YARA)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11748v1) · [PDF](https://arxiv.org/pdf/2612.11748v1)

## TLDR
This paper benchmarks TF-IDF, SetFit, and DistilBERT for few-shot text-based diagnosis of crop pests and diseases in Ghana using plant clinic records, finding that although TF-IDF achieves higher raw accuracy, SetFit provides stronger semantic representations and confidence calibration and is therefore deployed as a viable data-scarce agricultural advisory system.

## Abstract
The scarcity of agricultural extension officers and labelled data in Ghana necessitates innovative solutions for crop disease management. This paper presents the design, implementation, and evaluation of a text-based AI advisory system for diagnosing crop pests and diseases in maize, tomato, and cassava, three staple crops central to Ghanaian food security. The system is grounded in Few-Shot Learning (FSL) using the SetFit framework, which fine-tunes a pre-trained Sentence Transformer through contrastive Siamese network training, enabling generalisation from as few as eight labelled examples per class. A structured dataset of 17,045 plant clinic consultation records was curated from 17,087 raw records and used to construct a 66-class few-shot classification task. Three model paradigms were benchmarked: TF-IDF with Logistic Regression (baseline), SetFit with allMiniLM-L12-v2, and DistilBERT fine-tuned end-to end. Under strict few-shot conditions (8 samples per class), TF-IDF achieved the highest raw accuracy (65.78%) while SetFit (46.28%) demonstrated substantially superior semantic embedding quality (cosine separation Δ=0.519; Pearson \r{ho}=0.707) and more reliable confidence calibration (ECE=0.303 vs 0.613). DistilBERT failed entirely in the few-shot regime (2.08% accuracy), confirming that full fine-tuning is inappropriate for lowresource settings. We explicitly report this finding, as a substantive empirical contribution and analyse its causes, including the constrained, template-derived vocabulary of the plant clinic records. SetFit was selected and deployed due to its semantic reasoning capabilities and superior confidence calibration, demonstrating the viability of transformer-based FSL for data-scarce agricultural AI in developing regions.
