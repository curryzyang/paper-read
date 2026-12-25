# Interpreting a multi-device brain foundation model with the Jacobian lens

- 区域：速读区
- 排名：9
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Sabrina Henry, Matthew J. Brookes, Jonathan Leach
- 机构：University of Nottingham, Heriot-Watt University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39959v1) · [PDF](https://arxiv.org/pdf/2612.39959v1)

## TLDR
By adapting the Jacobian lens to the Universal Brain Model, the authors show that a brain foundation model trained separately on recordings from multiple devices learns partly shared, frequency-matched representations across EEG, MEG, and iEEG—but not fNIRS—without requiring simultaneous recordings.

## Abstract
Brain activity can be measured with a range of recording devices, e.g.~electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI), and functional near-infrared spectroscopy (fNIRS). Although these can provide complementary views of the same underlying neural processes, analysis methods have largely been developed for each device in isolation. Recent foundation models trained on recordings from several devices offer a unified alternative, yet it remains unclear whether they learn representations common to these devices or encode each one separately. Here, we examine this question in the Universal Brain Model (UBM), which was pretrained on all five devices, with each training example coming from a single device. We adapt the Jacobian lens, a method developed to interpret language models, so that each layer of the UBM can be read in terms of the recorded brain signal. The lens closely predicts the signal decoded from the model's output at every layer, with a correlation of 0.93--0.99, and identifies a small set of directions on which this signal depends. We find that these directions are partly shared between EEG and both MEG and iEEG, with no evidence of this for fNIRS, and that matched directions tend to represent activity in the same frequency band. This sharing largely disappears when the weights of the model are randomised, but extends to EEG from other datasets, indicating that it is learned during training and does not require the devices to be recorded together. These results show that a foundation model can learn structure common to different devices without being trained to match simultaneous recordings, and demonstrate how the Jacobian lens can be adapted to examine what such models learn.
