# Knowing When to Yield: An Anatomy of Runtime Failure Alarms for Chunked Diffusion Policies

- 区域：精读区
- 排名：10
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Rui Zhu, Gaoyuan Du, Ivy Liang, Ruixuan Liu, Jian Cui, Xurui Li, Chen Xiong, Zihao Wang, Chenchao Zhao, Yuchu Liu, Haixu Tang
- 机构：University of Tennessee, Knoxville, Indiana University Bloomington, The Chinese University of Hong Kong, Yale University, Nanyang Technological University, Independent Researcher, University of Illinois Urbana-Champaign, Ant Group
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02664v1) · [PDF](https://arxiv.org/pdf/2612.02664v1)

## TLDR
This paper audits training-free runtime failure alarms for chunked diffusion robot policies, showing that duration-aware, decision-time evaluation exposes episode-length leakage and regime-dependent signal usefulness, with selective deferral offering some benefit but naive alarm-triggered resampling providing no statistically detectable improvement.

## Abstract
Runtime failure alarms for generative robot policies are often evaluated separately from the decisions they support. We audit training-free alarms for frozen, chunked diffusion policies under duration-aware evaluation and downstream decision use. On early-terminating manipulation benchmarks, episode length alone achieves AUROC at least 0.997, and max-aggregated scores often sit near a length-preserving permutation null. We use this null as a diagnostic and evaluate eventual-outcome prediction among episodes still running at a fixed decision time, using landmarking from survival analysis. Across Push-T and robomimic Square and Can, the useful signal family depends on the evaluated regime. Strong Push-T shows limited discrimination at replan 8; strong Can has higher rollout-level coherence discrimination but weak replan-8 prediction, improving at later tested horizons. Retrospective selective deferral enriches retained success and can occur earlier than timeouts, without establishing realized fallback success. Alarm-triggered naive resampling changes success by +0.25 percentage points in 2,000 paired episodes (95% CI [-2.4,+2.9]), providing no statistically detectable benefit for the tested rule. The study separates retrospective discrimination, decision-time prediction, and downstream use.


## 精读解读（中文）
### 一、研究动机
运行时故障报警常被与它实际支持的下游决策分开评估，导致结论可能高估报警的可用性。分块扩散策略在成功即终止的基准上存在信息性删失，单靠回合长度就可能获得极高AUROC，因此需要在固定决策时点和真实下游用途下重新审计。

### 二、技术方案（Method）
在Push-T与robomimic Square/Can上，对冻结分块扩散策略比较执行锚定的边界一致性信号（distmin、mean、freshmean）、STAC式能量距离/RBF-MMD/Chamfer及max/mean/CUSUM聚合、样本离散度和embedding-kNN OOD监测；阈值用成功校准回合的有限样本分位数做免训练校准，并以回合长度和保长置换零模型作诊断，再用生存分析landmarking在固定replan W时对仍在运行的回合预测最终结局，最后评估选择性延迟与报警触发朴素重采样的下游效果。

### 三、结果（Result）
回合长度单独即可达到AUROC至少0.997；强Push-T在W=8的边界一致性AUROC为0.590/0.527/0.603，强Can在W=8为0.578、W=12升至0.739。回顾性评估中，强Push-T时间一致性约0.68–0.69，高于约0.64的置换零模型，强Can达0.866而对零模型约0.74；校准延迟在70%保留率下把保留成功率约从64%提高到72%，而报警触发朴素重采样在2000个配对回合中仅+0.25个百分点（95% CI [-2.4,+2.9]），无可检测收益。

### 四、结论（Conclusion）
论文主张将回顾性区分能力、决策时预测能力和下游使用效果分开评估；报警信号的有效性依赖任务、策略能力与预测时域，选择性延迟可提高保留成功率但未验证实际fallback成功，简单重采样在测试规则下没有统计可检测收益。

### 五、方法论与关键技术细节
实验限于准静态操作、单一架构的冻结扩散策略，强regime覆盖3个Push-T种子和1个Can种子，每种子300回合并做50/50校准/测试划分，校准仅用成功回合；主信号预先固定为distmin+max聚合，其余大量信号×聚合×运行比较为探索性，保长置换零模型只是诊断且依赖可交换性假设，所有延迟指标为回顾性且未执行fallback，结论不覆盖学习型监测器或故障起始时间界定。
