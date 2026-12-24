# When Decodable Grid States Fail to Compose

- 区域：速读区
- 排名：3
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Zhiyuan Tao
- 机构：William & Mary
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37803v1) · [PDF](https://arxiv.org/pdf/2612.37803v1)

## TLDR
The paper shows that Transformers can often decode the correct intermediate grid from their hidden states yet fail to use that state for subsequent operations, revealing a gap between decodability and compositional usability that is largely fixed by re-encoding the model’s own intermediate prediction.

## Abstract
Can a model compute the right intermediate result and still fail to use it? Models often struggle to combine operations they have learned individually. We investigate where these failures arise in Transformers that execute sequences of operations on synthetic grids. On previously unseen pairs of familiar operations, the model's own output head recovers the correct intermediate grid in 98.2% of trials, yet final accuracy is only 43.5%. We freeze the model and feed its intermediate prediction back through the original input encoder. This simple intervention raises final accuracy to 81.9%, close to what the model achieves when given the correct intermediate grid. In separate training experiments, we find that learning to transform continuous hidden states also improves composition without requiring explicit intermediate predictions. Our findings reveal a gap between the information a model can decode from its intermediate states and its ability to use that information in subsequent computation.
