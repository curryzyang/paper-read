# Transferable Adversarial Attacks via Evidence-Augmented Gradient Construction

- 区域：精读区
- 排名：6
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Yaohua Liu, Yifan Guo, Jiaxin Gao, Zhu Liu, Risheng Liu
- 机构：The University of Hong Kong, Dalian University of Technology, The Hong Kong Polytechnic University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19225v1) · [PDF](https://arxiv.org/pdf/2612.19225v1)

## TLDR
EAGC is a training-free, plug-compatible framework that reconstructs each adversarial attack update by combining consensus evidence from competing class boundaries with direction-conditioned self-supervised semantic evidence through conflict-restricted composition, thereby improving transferability across unseen models without altering existing attack optimization pipelines.

## Abstract
Existing transferable adversarial attacks mainly refine optimization trajectories, input transformations, or surrogate models, yet rarely examine how each single-step attack gradient itself is constructed. However, the instantaneous cross entropy gradient conflates multiple competing class boundaries and can inherit representation biases specific to the surrogate, causing optimization to favor directions that are locally effective yet poorly transferable across unseen models. We propose Evidence-Augmented Gradient Construction (EAGC), a training-free and plug-compatible framework that reconstructs each attack update using complementary classifier boundary and self-supervised semantic evidence. At each iteration, EAGC first extracts a locally supported consensus direction from a family of competitive rival boundaries together with complementary classifier probes, and then probes the semantic motion induced by this direction through a frozen self-supervised observer to obtain direction-conditioned semantic evidence. Both auxiliary sources are integrated with the original attack objective through conflict-restricted composition while preserving the optimization pipeline. Extensive evaluations across diverse attack families, heterogeneous victim architectures, defense mechanisms, and surrogate backbones demonstrate that EAGC consistently strengthens existing transferable attacks without altering their original optimization procedures. Code is available at https://github.com/callous-youth/EAGC.


## 精读解读（中文）
### 一、研究动机
现有可迁移对抗攻击多关注优化轨迹、输入变换或代理模型，却很少审视单步攻击梯度本身的构造；交叉熵瞬时梯度会混合多个竞争类边界并继承代理模型特有的表示偏差，导致优化偏向局部有效但跨模型迁移性差的方向。因此需要在不改变原攻击流程的前提下，重构每一步更新所依赖的边界证据与语义证据。

### 二、技术方案（Method）
EAGC是一个无需训练、可插拔的在线梯度构造框架：每轮先由RCGA选取代理模型上得分最高的K个错误类，计算真实类到各竞争类的margin梯度，经以交叉熵梯度为锚的尺度归一化和余弦一致性加权得到竞争边界共识，并补充真实类抑制、竞争类平均提升及可选的特征层余弦与方差探针；随后DCST沿RCGA方向构造投影前瞻点，通过冻结DINOv2 ViT-S/14观察器测量patch token语义位移并把与该方向一致的局部语义运动映射回输入；最后由CREC将各辅助方向先与交叉熵梯度做冲突限制投影，再在辅助分支间顺序消解冲突，合成增强梯度后交回原基础攻击的投影与更新规则。

### 三、结果（Result）
论文在16组匹配攻击配置、13种异构受害模型、5类防御机制以及CNN和Transformer代理骨干上评估EAGC，报告其在不改变原攻击优化流程的情况下持续增强现有可迁移攻击；消融实验显示其优于使用同一观察器的固定参考基线，并验证竞争边界共识与方向条件语义运动两类证据的互补性。

### 四、结论（Conclusion）
EAGC表明可迁移性可以从单步梯度证据构造而非仅从优化轨迹或代理模型选择入手提升；通过将局部竞争类边界共识与方向条件自监督语义证据以冲突受限方式组合，可在训练-free、无需受害模型查询的条件下作为通用模块增强多种基础攻击。

### 五、方法论与关键技术细节
关键实现包括按logit排名选取K个竞争类、以输入维度平均L1范数做尺度归一化、用正余弦一致性加权并过滤反向竞争类、在可访问池化特征时加入4类探针否则保留2类logit探针、用阈值ξ保证数值稳定、沿RCGA方向以探针步长α_s生成前瞻点且不将其作为下一迭代点、仅当辅助方向与参考方向负相关时投影消除冲突；框架保持原攻击的ε、α、迭代数、投影、动量和输入变换不变，但每步需额外计算K个边界梯度、若干探针及冻结DINOv2的前向/输入梯度，存在额外计算开销并依赖可用的公共自监督观察器和代理模型梯度；论文未给出具体攻击成功率数值，受限特征探针在无池化头访问的代理上会退化为两类logit证据。
