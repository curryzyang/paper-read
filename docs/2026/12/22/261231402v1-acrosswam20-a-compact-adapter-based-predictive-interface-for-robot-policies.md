# AcrossWAM2.0: A Compact Adapter-Based Predictive Interface for Robot Policies

- 区域：精读区
- 排名：8
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Yafei Zhang, Nan Wu
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31402v1) · [PDF](https://arxiv.org/pdf/2612.31402v1)

## TLDR
AcrossWAM2.0 introduces a compact (0.88–0.90B-parameter) adapter-based predictive interface that maps VLM-native representations into a fixed 64×512 policy context and optionally predicts frozen spatial features at 0.2s and 0.4s, but its LIBERO-10 evaluation shows that lower future-feature prediction error does not translate into reliably better closed-loop robot decisions (mean success rates of 83.7% no-world, 87.7% direct, 85.7% residual, and 83.7% capacity-matched control, with a paired hierarchical-bootstrap interval of [−7.0, +16.7] percentage points for the direct arm's lead).

## Abstract
Lower future-feature prediction error does not by itself establish better closed-loop robot decisions. We study this distinction with WAM, which maps VLM-native representations to a fixed $64\times512$ policy context and optionally predicts frozen spatial features at 0.2 and 0.4 seconds. On LIBERO-10, three training seeds and 100 paired episodes per method and seed compare no-world, direct prediction, residual prediction, and a parameter-matched action-head control. Their mean success rates are 83.7%, 87.7%, 85.7%, and 83.7%, respectively. A retained seed-0 validation summary reports lower feature error than persistence for both predictors; the direct arm's descriptive lead over no-world has a paired hierarchical-bootstrap interval of $[-7.0, +16.7]$ percentage points. Residual prediction is not consistently better than direct prediction or the capacity control. Thus, in this backbone and benchmark, better feature prediction does not establish better closed-loop decisions. The 0.88--0.90B-parameter implementation provides a compact adapter contract. Cross-family policy benefit and a matched runtime advantage over the local WAM1 slim reference remain unverified.


## 精读解读（中文）
### 一、研究动机
机器人策略中常假设降低未来特征预测误差即可带来更好的决策，但这一假设缺乏闭环验证；本文以WAM为案例，系统检验未来特征预测质量与闭环机器人决策表现之间的关系，并给出一个紧凑的适配器式预测接口设计。

### 二、技术方案（Method）
AcrossWAM2在冻结的VLM原生表征之上接入紧凑适配器，将表征映射为固定的64×512策略上下文，并可选地在0.2秒与0.4秒两个未来时刻预测冻结的空间特征；训练/推理采用直接预测或残差预测两种预测头形式，并在LIBERO-10上设置四个对照实验组：无世界模型、直接预测、残差预测以及与预测头参数量匹配的动作头对照；每组使用3个训练种子，每个种子每种方法评测100个配对episode，指标为闭环任务成功率，同时记录验证集上的特征预测误差作为离线代理指标。

### 三、结果（Result）
四个实验组的平均闭环成功率分别为83.7%（no-world）、87.7%（direct prediction）、85.7%（residual prediction）和83.7%（参数匹配动作头控制）；直接预测组相对no-world的描述性领先在配对分层Bootstrap下区间为[-7.0, +16.7]个百分点，且残差预测并未稳定优于直接预测或容量对照。保留的seed-0验证摘要显示，两种预测器的特征误差都低于persistence，但这一离线优势并未转化为确定的闭环收益。

### 四、结论（Conclusion）
在本文的骨干网络与基准设置下，更好的未来特征预测并不足以建立更好的闭环决策，四组成功率差异在统计上无法支撑预测接口的明确优势；该实现以0.88–0.90B参数量给出了紧凑的适配器接口约定，但跨家族策略的收益以及对本地WAM1 slim参考实现的匹配运行时优势尚未得到验证。

### 五、方法论与关键技术细节
关键实现细节包括：策略上下文固定为64×512，预测目标为冻结空间特征而非学习得到的特征，预测时域为0.2秒和0.4秒两个延迟点；评估采用3个训练种子、每方法每种子100个配对episode，并用配对分层Bootstrap给出成功率差区间以控制种子与小样本方差；离线验证以persistence作为特征误差的低基准；局限性在于实验仅覆盖单一骨干和单一LIBERO-10基准，未测量运行时间成本，也未验证跨策略家族泛化，且直接预测相对no-world的置信区间跨过零，说明现有证据不足以支撑预测模块的必然有效性。
