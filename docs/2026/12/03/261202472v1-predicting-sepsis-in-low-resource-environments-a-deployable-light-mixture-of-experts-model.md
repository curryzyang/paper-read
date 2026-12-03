# Predicting Sepsis in Low-Resource Environments: A Deployable, Light Mixture of Experts Model

- 区域：速读区
- 排名：15
- 匹配度：3.2/10
- 来源：arxiv
- 作者：Shayan Bijad, M. Amin Khalilpour, Maryam Lotfi Shahreza, Iyad Sultan
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02472v1) · [PDF](https://arxiv.org/pdf/2612.02472v1)

## TLDR
The paper presents SEER, a deployable tri-modal mixture-of-experts meta-ensemble that predicts sepsis within 30 minutes of emergency arrival using only routine vital signs and triage chief complaints, achieving strong internal and external validation performance without laboratory data.

## Abstract
Background: Sepsis is a leading cause of mortality inside and outside hospital settings worldwide. Because laboratory panels require specialized equipment and introduce diagnostic delays, there is an urgent need for a deployable machine learning model capable of predicting sepsis within the first 30 minutes of patient arrival using only routine vital signs and triage chief complaints.
  Methods: We developed a tri-modal meta-ensemble called SEER (Sepsis Early Ensemble Risk). SEER was trained on a leak-free cohort from MIMIC-IV-ED ($N = 412,258$; 1.76% sepsis prevalence, excluding patients with clinician suspicion or sepsis onset within the first 4 hours of arrival) using a strict patient-level split across Train-Base ($N = 280,898$), Train-Meta ($N = 49,570$), and Blind Internal Validation ($N = 81,790$; 1.74% prevalence). Dual external validation was performed across the Stanford MC-MED emergency department database ($N = 105,784$; 0.45% prevalence) and the multi-center eICU Collaborative Research Database ($N = 139,282$; 2.97% prevalence). SEER combines a CatBoost classifier on engineered physiological ratios, a TriageCLIP semantic expert aligning GatorTron (345M) triage-note embeddings with physiological representations via a Tabular ResNet and LightGBM, and a velocity-aware GRU-D network via derivative-free Nelder-Mead simplex optimization ($w_1 = 0.308, w_2 = 0.343, w_3 = 0.349$) and PAVA isotonic calibration.
  Findings: On blind MIMIC-IV validation, SEER outperformed every individual expert, achieving 0.909 AUROC and 0.263 AUPRC (15.1x precision lift; Brier score 0.0146). On external validation, SEER achieved 0.697 AUROC on Stanford MC-MED (outperforming NEWS2 [0.628], SIRS [0.589], and qSOFA [0.548]) and 0.700 AUROC (0.071 AUPRC) on eICU-CRD.
