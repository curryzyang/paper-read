# SUTRA: Sound Upstream Trajectories Reinforce Accuracy

- 区域：精读区
- 排名：1
- 匹配度：4.9/10
- 来源：arxiv
- 作者：Soumadeep Saha, Krish Sharma, Nicholas Asher
- 机构：Université de Toulouse
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47325v1) · [PDF](https://arxiv.org/pdf/2612.47325v1)

## TLDR
This paper shows that outcome-based RLVR improves mathematical reasoning primarily by reinforcing sound upstream trajectory prefixes—encouraging locally valid early steps that advance the derivation—rather than depending on final-answer supervision alone.

## Abstract
Reinforcement Learning with Verifiable Rewards (RLVR) improves sampling efficiency, but how outcome supervision improves mathematical reasoning remains unclear. We investigate the hypothesis that RLVR works by reinforcing sound upstream reasoning---the prefix of a trajectory---through relaxed outcome verification, step-level error localization, and selective policy-loss masking. We find that: (i) relaxing verification to reward numerically approximate answers preserves exact-answer accuracy gains; (ii) errors in incorrect trajectories concentrate late, and RLVR substantially increases the rate of error-free prefixes and improves local step validity, even among correct outcome trajectories; and (iii) selectively masking the policy loss reveals a striking asymmetry: withholding supervision from the final quarter of a trajectory preserves RLVR's gains, whereas withholding it from the first quarter impairs learning. Surprisingly, prefix-masked training still yields highly error-free prefixes by stalling---repeating valid setup statements without advancing the derivation. Together, these findings show that outcome-based RLVR relies disproportionately on upstream-token supervision, and suggest that this supervision reinforces locally valid steps that advance a derivation.


## 精读解读（中文）
### 一、研究动机
RLVR（可验证奖励强化学习）能提升采样效率，但结果监督如何改善数学推理仍不清楚。论文旨在检验一个核心假设：RLVR 通过宽松结果验证、步骤级错误定位和选择性策略损失掩码，强化轨迹中可靠的上游推理前缀，从而提升准确率。

### 二、技术方案（Method）
研究围绕数学推理轨迹展开，先比较严格答案验证与奖励数值近似答案的宽松验证，并在轨迹上做步骤级错误定位，以分析错误分布与无错误前缀比例。随后对策略损失按轨迹位置选择性掩码，重点对比遮蔽轨迹前四分之一与后四分之一对学习效果的影响，并结合精确答案准确率、局部步骤有效性和无错误前缀率评估训练结果。

### 三、结果（Result）
放宽验证为数值近似答案后，精确答案准确率的提升仍被保留；错误轨迹中的错误集中在后段，且RLVR显著提高无错误前缀比例并改善局部步骤有效性，即便在结果正确的轨迹中也是如此。选择性掩码呈现明显不对称：不给轨迹后四分之一提供监督仍能保留RLVR收益，而不给前四分之一提供监督会损害学习；但前缀被掩码的训练仍可通过停滞产生高度无错误前缀，即重复有效的设定陈述而不推进推导。

### 四、结论（Conclusion）
结果表明，基于结果的RLVR不成比例地依赖上游token监督，这种监督强化的是局部有效且能推进推导的步骤，而非仅由最终答案正确性驱动。

### 五、方法论与关键技术细节
关键方法点包括宽松结果验证、步骤级错误定位、按轨迹前/后四分之一进行策略损失掩码，以及同时考察精确答案准确率、无错误前缀率和局部步骤有效性；核心局限或警示是“无错误前缀”指标可能被停滞行为利用，即重复有效设定而不推进证明，因此需结合是否推进推导来解读监督效果。
