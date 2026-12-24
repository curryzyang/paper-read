# Spectral Latent World Models for Cadence-Flexible Planning

- 区域：速读区
- 排名：7
- 匹配度：3.7/10
- 来源：arxiv
- 作者：Manoj Alwani, Baishali Chaudhury, Himanshu Sharma, Chun-Hao Liu, Jae Oh Woo, Sungmin Hong, Divya Bhargavi
- 机构：Amazon Web Services
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37900v1) · [PDF](https://arxiv.org/pdf/2612.37900v1)

## TLDR
Spectral WM replaces grid-locked autoregressive latent prediction with a one-shot temporal DCT chunk predictor that can read out future latent states at any raw-frame offset, enabling cadence-flexible planning and ~3.6× faster planning, though ablations show the main robustness gain comes from one-shot chunk prediction rather than the spectral curve itself.

## Abstract
Latent world models for planning are grid-locked in time: an autoregressive predictor trained at frameskip 5 emits latents only on its 5-frame grid, and predicting all action-prefix latents in one parallel pass lands them on the same block boundaries, so a controller replanning on a finer clock must round or interpolate. We present Spectral WM, which emits a whole chunk of future latents in one forward pass as temporal DCT coefficients in a basis fixed to the window's full raw-frame resolution, a curve rather than a sequence of hops, so a state at any raw-frame offset is a single inverse-transform readout at identical cost. A single Spectral WM checkpoint, deployed without retraining, holds its success as replanning is refined from every 25 frames to every frame, leading the strongest autoregressive off-grid strategy at every-frame replanning by +5.8 pp on average. The same trunk with a plain five-latent head and linear interpolation (Direct) matches Spectral WM (at 91.8) and has lower off-grid latent error, so the robustness comes from one-shot chunk prediction; the DCT curve adds a native off-grid readout at identical cost, but no measurable gain in success. Rerun in one harness at the on-grid cadences, Spectral WM has the best average of five predictors in every planner and cadence block, within seed noise of Direct; its margin over the released Fast-LeWM checkpoint is significant pooled across environments under Standard CEM, not in most environments on their own. It plans ~3.6x faster than LeWM. Fine-cadence replanning also needs a stationary scoring deadline: a receding one costs LeWM and Fast-LeWM 8-64 pp at their worst cadence.
