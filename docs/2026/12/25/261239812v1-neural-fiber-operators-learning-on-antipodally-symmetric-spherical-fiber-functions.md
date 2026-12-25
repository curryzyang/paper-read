# Neural Fiber Operators: Learning on Antipodally Symmetric Spherical Fiber Functions

- 区域：精读区
- 排名：2
- 匹配度：5.0/10
- 来源：arxiv
- 作者：Hao Tang, Haochang Zhu, Jianwei Chen, Chao Li
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39812v1) · [PDF](https://arxiv.org/pdf/2612.39812v1)

## TLDR
The paper reformulates diffusion MRI fiber orientation distribution (FOD) angular super-resolution as a spherical operator learning problem and proposes Neural Fiber Operator (NFO) and its patch-based implementation NFONet, an antipodal-symmetry-preserving neural operator that learns the underlying solution operator and achieves state-of-the-art accuracy, efficiency, and robust zero-shot generalization across datasets and acquisition protocols.

## Abstract
Diffusion MRI (dMRI) is a critical non-invasive technique for characterizing white matter integrity. Predicting high angular resolution fiber orientation distribution (FOD) is crucial in clinical practice. Existing learning-based methods enable such FOD angular super resolution task but ignore the spherical-native geometry of FOD. To address this, we first reformulate FOD angular super resolution as a spherical operator learning problem, rather than conventional FOD regression. Based on this, we propose Neural Fiber Operator (NFO), a novel antipodal-symmetry-based neural operator, which efficiently learns the solution operator from FOD while preserving the antipodal symmetry of FOD. To exploit NFO, we design NFONet, a patch-based neural operator model for whole-brain or partial-brain FOD modeling. Extensive experiments are conducted on three complementary diffusion MRI datasets covering in-domain reconstruction, zero-shot generalization to independent cohorts and acquisition protocols, and ex-vivo biological validation. NFO consistently achieves state-of-the-art performance and {a favorable accuracy-efficiency trade-off}. More importantly, NFO demonstrates robust generalization across progressively increasing distribution shifts, suggesting that the learned operator captures intrinsic properties of FOD angular super resolution. These results establish NFO as a principled framework for dMRI reconstruction and FOD modeling, and suggest that learning physically consistent solution operators provides a natural formulation for brain structure. The code is publicly available at: https://github.com/haot2025/NFO.


## 精读解读（中文）
### 一、研究动机
扩散MRI中纤维取向分布（FOD）的角度超分辨率对白质结构表征和临床评估至关重要。现有学习式方法多将FOD角度超分辨率视为普通回归任务，忽略了FOD作为球面函数的原生几何结构及其对跖对称性，导致模型与物理先验不一致、跨数据集泛化能力受限。因此，需要将问题重新表述为球面算子学习，并在学习过程中显式保持FOD的对跖对称性。

### 二、技术方案（Method）
本文将FOD角度超分辨率重新建模为球面函数空间之间的算子学习问题，提出基于对跖对称性的神经算子NFO，用于学习从低角分辨率FOD到高角分辨率FOD的解算子。NFO通过满足对跖对称约束的球面算子核/球面基展开来保持FOD的球面几何与对称性，并设计分块式NFONet，将全脑或局部脑区FOD切分为patch后建模，经过训练后在推理阶段对patch进行高角分辨率FOD重建与拼接。整体流程包括dMRI/FOD输入准备、球面算子学习、分块建模以及全脑/局部脑区FOD重建。

### 三、结果（Result）
作者在三个互补的扩散MRI数据集上进行了实验，覆盖域内重建、对独立队列与采集协议的零样本泛化以及离体生物验证。NFO在上述任务中持续取得最先进性能，并表现出更优的精度-效率权衡；同时，随着分布偏移逐步增大，NFO仍保持稳健泛化，表明所学算子捕捉到了FOD角度超分辨率的内在性质。

### 四、结论（Conclusion）
NFO将FOD角度超分辨率表述为保持对跖对称性的球面算子学习问题，为dMRI重建和FOD建模提供了原则化框架。结果表明，学习物理一致的解算子能够自然刻画脑结构并提升跨队列、跨协议泛化能力，代码已公开。

### 五、方法论与关键技术细节
方法关键点在于将FOD视为球面上的对跖对称函数，并以神经算子学习解算子而非逐体素FOD回归；NFONet采用patch-based建模以支持全脑或局部脑区处理，同时保持球面几何与对跖对称先验。实验覆盖域内、零样本跨队列/跨协议和离体验证三类设置，并考察随分布偏移增大的泛化表现，强调精度与效率的权衡。局限性在于离体验证规模、跨采集协议分布偏移以及实际临床部署中的预处理和计算约束仍需进一步评估。
