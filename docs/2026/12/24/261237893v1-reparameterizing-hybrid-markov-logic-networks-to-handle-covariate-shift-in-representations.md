# Reparameterizing Hybrid Markov Logic Networks to handle Covariate-Shift in Representations

- 区域：速读区
- 排名：5
- 匹配度：3.9/10
- 来源：arxiv
- 作者：Anup Shakya, Abisha Thapa Magar, Somdeb Sarkhel, Deepak Venugopal
- 机构：The University of Memphis, Adobe Research
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37893v1) · [PDF](https://arxiv.org/pdf/2612.37893v1)

## TLDR
The paper proposes a mixture-model reparameterization of Hybrid Markov Logic Networks that reduces uncertainty from DNN-learned embeddings and remains robust to covariate shift, outperforming state-of-the-art neuro-symbolic methods on graph neural networks and improving Deep Knowledge Tracing for latent student knowledge inference.

## Abstract
We utilize Hybrid Markov Logic Networks (HMLNs) to combine embeddings learned from a Deep Neural Network (DNN) with symbolic relational knowledge. Since a DNN may not always learn optimal embeddings, we develop a mixture model to reduce variance in the HMLN parameterization. Further, we perform inference in our model that is robust to covariate shifts that may occur in the DNN embeddings by reparameterizing the HMLN. We evaluate our approach on Graph Neural Networks and show that our approach outperforms state-of-the-art methods that combine relational knowledge with DNN embeddings when we introduce covariate shifts in the embeddings. Further, we demonstrate the utility of our approach in inferring latent student knowledge in a cognitive model called Deep Knowledge Tracing.
