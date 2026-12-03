# Predicting Multicomponent Mixture Properties with Hierarchical Representation Learning

- 区域：速读区
- 排名：11
- 匹配度：3.5/10
- 来源：arxiv
- 作者：Luca Mondonico, Jacob Florian, Ryan Lam, Yi Cui, Zhenan Bao
- 机构：SLAC National Accelerator Laboratory, Stanford University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02688v1) · [PDF](https://arxiv.org/pdf/2612.02688v1)

## TLDR
PerForm is a hierarchical, role-agnostic representation-learning model that predicts multicomponent mixture properties by encoding chemical moieties, molecules, and full formulations interchangeably, achieving state-of-the-art performance on several public benchmarks and generalizing to unseen electrolyte compositions.

## Abstract
The properties of multicomponent mixtures, from battery electrolytes to ionic liquids and deep eutectic solvents, depend on the molecular structure of each component, the composition and the interactions among components. Machine-learning models for such mixtures often assign fixed solvent and salt roles or accept only a single salt, which limits the formulations they can represent. Here we introduce PerForm, a hierarchical model that represents a mixture from chemical moieties to molecules to the full formulation and treats all components interchangeably, so that one architecture handles variable numbers of solvents and salts, including salt-free mixtures, with predictions invariant to component order. On public benchmarks of ionic conductivity, viscosity, density and enthalpy of mixing, PerForm achieves state-of-the-art performance on four of the five tasks against seven baselines, reducing root-mean-square error by up to 26% relative to the strongest baseline, without pretraining or three-dimensional structures. Ablations attribute this performance to both the moiety-level molecular encoder and attention across components, and the model generalizes to unseen compositions. We further validate PerForm experimentally by measuring the conductivity of published electrolyte formulations excluded from its training data.
