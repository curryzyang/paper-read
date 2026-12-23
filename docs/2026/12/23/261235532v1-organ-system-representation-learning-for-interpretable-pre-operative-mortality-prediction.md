# Organ-System Representation Learning for Interpretable Pre-operative Mortality Prediction

- 区域：速读区
- 排名：12
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Thrisha Rajkumar, James Pope, Natalie Blencowe, Yuki Ng
- 机构：University of Bristol, University Hospitals Bristol and Weston NHS Foundation Trust, Bristol Medical School
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35532v1) · [PDF](https://arxiv.org/pdf/2612.35532v1)

## TLDR
The paper proposes an organ-system-structured transformer that learns interpretable per-system patient embeddings for pre-operative 30-day in-hospital mortality prediction, achieving AUROC 0.918 on the INSPIRE cohort while decomposing risk into organ-system contributions, though some contributions are not reliably specific to their own organ inputs.

## Abstract
Representation learning can compress complex clinical records into a single patient embedding for downstream tasks such as mortality prediction. The problem is that the learned features have no obvious clinical meaning, making it difficult for clinicians to tell why a model predicts high or low risk for an individual patient. We extend this approach by organising pre-operative data into eight organ systems and using a shared transformer to learn a separate embedding for each system through self-supervised pretraining. We then fine-tune the model to predict in-hospital death within 30 days of the last recorded operation, combining the embeddings with whole-patient information so that clinicians can inspect how each system raises or lowers the predicted risk. In the full INSPIRE cohort of 99,886 patients, the model achieved an AUROC of 0.918 and an area under the precision-recall curve (AUPRC) of 0.353 on 19,978 held-out patients. It outperformed ASA and NEWS2 individually, but the difference in AUPRC compared with seven-variable logistic regression was not statistically significant (paired difference +0.027, 95% CI -0.068 to +0.117). In a mortality-enriched subset of 10,942 patients, an earlier model version produced additive terms that summed exactly to the prediction logit. However, two organ-system terms were more sensitive to other systems' inputs than to their own. This work introduces a way to structure learned patient representations around clinically recognisable organ systems and tests how faithfully the resulting contributions reflect each system's inputs.
