# Subliminal Learning Leaves Traceable Representations in MNIST Autoencoders

- 区域：速读区
- 排名：6
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Chayanon Kitkana, Shivam Arora
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23168v1) · [PDF](https://arxiv.org/pdf/2612.23168v1)

## TLDR
**TLDR:** Using gradient routing in an MNIST autoencoder, the authors show that a student trained only to imitate a teacher’s auxiliary logits on random noise subliminally acquires reconstruction-relevant, teacher-specific encoder representations that can be used to trace the student back to its teacher.

## Abstract
Knowledge distillation is a widely adopted technique that allows us to efficiently produce cheaper but capable student models from expensive-to-deploy teacher models. However, this can induce a side effect where the student inherits traits from the teacher that were not the intended objective of the distillation, through a phenomenon called subliminal learning. In this short note, we study an auxiliary-logit distillation setup of subliminal learning, similar to prior studies. Using gradient routing, we demonstrate that in an MNIST autoencoder, a student trained only to imitate auxiliary logits on random noise inputs subliminally acquires reconstruction-relevant information and teacher-specific representation in its encoder representation. Where prior work demonstrates transfer of behavioral traits via classifier performance, our result shows that a mechanistic representation trait is also transmitted and furthermore, we demonstrate that it can be used to trace back the teacher model by comparing their internal representations.
