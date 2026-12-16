# cohere-transcribe-2.0: Robust speech recognition with timestamps

- 区域：速读区
- 排名：14
- 匹配度：2.8/10
- 来源：arxiv
- 作者：Julian Mack, Ekagra Ranjan, Shaun Cassini, Bharat Venkitesh, Dhruti Joshi, Pierre Richemond, Acyr Locatelli
- 机构：Cohere
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19230v1) · [PDF](https://arxiv.org/pdf/2612.19230v1)

## TLDR
Cohere Transcribe 2.0 is a family of two Apache-2.0 open ASR models (2B and 0.5B parameters) supporting 14 languages that achieves top open-model accuracy and efficiency while producing high-precision word-level timestamps and forced alignments from the same forward pass.

## Abstract
We introduce cohere-transcribe-2.0, a family of two open automatic speech recognition models with 2B and 0.5B parameters, supporting 14 languages and released under the Apache 2.0 license. The 2B model ranks first among open models (third overall) on the Open ASR Leaderboard and also leads on the Far-field ASR Leaderboard. Both models produce high-precision, robust word-level timestamps from the same forward pass as the transcription by upsampling the encoder's frame output from an 80 ms resolution to a 10 ms resolution. Our timestamp prediction method also enables the encoder to operate as a standalone forced aligner. The model family tops the ranked FA-Bench leaderboard in both timestamping its own transcriptions and forced alignment. Both models additionally support automatic language identification and controllable verbatim and clean transcription. Through a redesigned architecture, both models lie on the accuracy-throughput Pareto frontier for open ASR models. When serving with word timestamps in vLLM, the 2B and 0.5B models deliver 4.3x and 6.6x the throughput of the fastest competing open model.
