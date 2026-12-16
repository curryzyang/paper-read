# CRARL: Certified, Reliability-Aware Amortised Optimisation of Airfoil Shapes

- 区域：速读区
- 排名：3
- 匹配度：3.6/10
- 来源：arxiv
- 作者：Piyush S. Bhati, Taksh A. Mehta, Harshal D. Akolekar
- 机构：Indian Institute of Technology Jodhpur
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19232v1) · [PDF](https://arxiv.org/pdf/2612.19232v1)

## TLDR
CRARL is a certified, reliability-aware amortised airfoil shape optimisation framework that guarantees valid geometries, uses uncertainty-aware quantile ensembles and a conformal lower-bound certificate, and returns designs in a single oracle call that outperform baselines after 64 calls on 99/100 held-out conditions while matching sequential quadratic programming after 564 calls.

## Abstract
Surrogate-driven shape optimisation has been widely used to improve airfoil performance, replacing costly flow analyses with fast predictions across many operating conditions. However, three difficulties limit how far its results can be trusted: (i) conventional airfoil parameterisations can yield self-intersecting shapes, (ii) the optimiser may exploit surrogate errors or move into regions where the surrogate's training labels are unreliable, and (iii) the final design is returned without a quantitative statement of its reliability. These motivate four requirements: valid geometry, plausible designs, uncertainty-aware prediction and a reliability guarantee. We propose CRARL (Certified, Reliability-Aware, Amortised, Risk-averse Learning), which addresses each requirement with a distinct mechanism: (i) a camber-thickness class-shape transformation (CT-CST) under which every parameter vector yields an airfoil free of self-intersection, (ii) a corpus of real sections that supplies the training shapes and every search start, (iii) a quantile ensemble for lift and log-drag, whose member disagreement measures epistemic uncertainty, with a reliability head that predicts the confidence of the analysis, and (iv) a conformal certificate calibrated against an out-of-loop solver that gives a finite-sample, distribution-free lower bound on the performance of the selected design. An amortised policy proposes a design in a single forward pass, so most of the search is completed before any costly analysis is called. On 100 held-out operating conditions, with NeuralFoil as the metered oracle, the design CRARL returns after a single oracle call is preferred by XFoil on 99 conditions to the design of each baseline after 64 calls. It matches the design that sequential quadratic programming reaches after 564 calls. The certificate holds on 92% of held-out conditions at a nominal level of 90%.
