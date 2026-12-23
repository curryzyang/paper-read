# Differentiable Thermal Proxies for Face-to-Face 3D Placement with PINN Audit

- 区域：速读区
- 排名：13
- 匹配度：3.1/10
- 来源：arxiv
- 作者：Xiao Wang
- 机构：Hong Kong Applied Science and Technology Research Institute (ASTRI)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35569v1) · [PDF](https://arxiv.org/pdf/2612.35569v1)

## TLDR
The paper proposes embedding a differentiable thermal proxy into face-to-face 3D global placement and using a decoupled 3D PINN for post-placement thermal audit, enabling up to 32% post-detailed-placement HPWL reduction and up to 18% lower peak and 95th-percentile temperatures.

## Abstract
Face-to-face (F2F) three-dimensional integration im- proves interconnect density yet suffers severe vertical thermal coupling. Conventional global placement (GP) algorithms primar- ily optimize half-perimeter wirelength (HPWL) and cell density, whereas rigorous thermal verification is delayed until place- ment converges completely. After placement convergence, cell relocation can hardly eliminate concentrated thermal hotspots. To tackle this bottleneck, we embed a differentiable thermal proxy into the 3D global placement (GP3D) pipeline. We further propose a decoupled 3D PINN as the post-placement thermal evaluator, using identical die-level heat-source maps for audit. We perform extensive experiments on four standard OpenROAD benchmark circuits. The experimental results indicate that the proposed thermal proxy dynamically reshapes thermal hotspot distributions during placement iterations. HPWL after detailed placement (DP) can be reduced by up to 32%. Meanwhile, the chip 95-percentile temperature Tp95 and peak temperature Tmax characterized by the 3D PINN decrease by a maximum of 18%
