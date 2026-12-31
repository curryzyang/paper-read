# EchoVerse: Learning a Probabilistic Volume-Time Analog for Echocardiographic Ejection Fraction

- 区域：速读区
- 排名：11
- 匹配度：3.3/10
- 来源：arxiv
- 作者：Kamlin Ekambaram, Anurag Arnab, Philip Herbst, Rensu P. Theart
- 机构：Tygerberg Hospital, Stellenbosch University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47216v1) · [PDF](https://arxiv.org/pdf/2612.47216v1)

## TLDR
EchoVerse is a video transformer that learns a weakly supervised, quantile-indexed ventricular volume–time analog from study-level volumes to derive probabilistic EDV, ESV, and EF, achieving competitive zero-shot EF accuracy while exposing constituent-volume errors and uncertainty that EF alone can conceal.

## Abstract
Bedside diagnosis is probabilistic: how much a finding should revise a prior belief depends not only on its value but on the reliability of the process that produced it. Automated echocardiography often returns left ventricular ejection fraction (EF) as a single number, concealing its uncertainty and constituent volumes. As a ratio derived from end-diastolic and end-systolic volumes (EDV, ESV), EF permits proportional errors to offset: a correct ratio can conceal a heart measured at the wrong size. We present EchoVerse, a video transformer developed solely on the EchoNet-Dynamic dataset to learn a ventricular volume-time analog rather than regress EF directly. Prior to volume supervision, the self-supervised encoder exhibited cardiac phase encoding and ventricular wall attention under frozen-encoder interrogation. From study-level volumes alone, a weakly supervised read-out learns quantile-indexed trajectories; stitched across held-out cines, the analog tracks segmentation-derived cavity area (median r = 0.923). Opposing soft extrema yield EDV and ESV distributions, coupled under a validation-selected dependence to derive EF. Against external biplane references, EchoVerse achieved competitive zero-shot EF accuracy (mean absolute error 8.17 pp; best benchmark 7.45 pp), yet underestimated EDV by 36.7 mL on average, an error that EF alone could not expose. Its 90% EF intervals covered 73.3% of references versus 41.6% for a conditional diffusion model, though neither reached nominal coverage. By exposing the volume-time analog, temporal selection, attribution, constituent uncertainty, and dependence, EchoVerse makes the measurement behind EF structurally inspectable rather than a matter of numerical agreement alone.
