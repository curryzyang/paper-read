# Do Reported Gains Exceed Seed Noise in RL Post-Training of LLMs?

- 区域：精读区
- 排名：8
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Ziyuan Wang, Genliang Zhu, Xiaobo Chen, Chu Wang
- 机构：Accentrust, University of Illinois Urbana-Champaign, Georgia Institute of Technology, Duke University, University of Massachusetts Amherst
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47345v1) · [PDF](https://arxiv.org/pdf/2612.47345v1)

## TLDR
A random audit of 292 RL post-training papers for LLMs finds that only 10.6% report repeated training for their main comparison, with a median reported gain of 1.9 percentage points, and that when 117 gains are matched to published seed-noise estimates, only 37.6% exceed a 1.96-standard-error threshold at the median spread—while for 72 of the 117, whether the gain exceeds seed noise depends on which published spread is assumed.

## Abstract
We ask how often reported gains in reinforcement learning (RL) post-training of large language models (LLMs) come with evidence from independent training runs, and how they compare with seed noise, the variability between such runs. We drew 300 papers at random from the July 2025-June 2026 part of a public list of RL methods, and language-model readers classified each paper's main comparison from the full text with a common manual. Of 292 eligible papers, 31 (10.6%) explicitly reported repeated training for that comparison. Of the 189 papers reporting some repetition of it, 145 reported repeating only the evaluation, which includes scoring several sampled answers per question. We define the gain in a main comparison as the proposed method's score minus that of its strongest trained baseline. Across the 240 papers where it is a difference in accuracy, success, pass or win rate, the median gain was 1.9 percentage points. To set these gains against seed noise, we compiled 823 published estimates of it from 30 papers into a table by model size and task, in which each paper enters through its median standard deviation. In the eight settings with at least three source papers, the median across papers ranges from 0.60 to 3.26 points. We could match 117 gains to the table by size, task and whether the score averages several benchmarks. Unless a paper reports a mean over more, we count one training run per score. At the median spread of the matched papers, 44 of the 117 (37.6%) exceeded 1.96 standard errors of the difference between two methods; at the lowest and the highest, the shares were 63.2% and 1.7%. For 72 of the 117, whether the gain exceeds seed noise therefore depends on which published spread is assumed. A curve shows how the share among all 240 gains changes with the spread. The paper codes and the variability entries are available as ancillary files.


## 精读解读（中文）
### 一、研究动机
RL后训练大语言模型的论文常报告方法相对基线的提升，但许多提升缺乏独立重复训练的证据；而重复评测或每题多次采样只能度量评测随机性，不能反映重新训练带来的种子噪声。本文因此审计论文对重复训练的披露情况，并比较报告增益与已发表训练间标准差，判断这些增益是否真正超过种子噪声。

### 二、技术方案（Method）
作者从公开RL方法论文列表（2025年7月至2026年6月）随机抽取300篇，得到292篇合格论文，用多模型全文阅读和统一手册将主比较的重复情况分为重复训练、类型不明、仅重复评测、明确单次训练和未说明五类。随后按固定规则从主表提取一篇论文一个增益，即提出方法最佳完整变体与同一基座上最强已训练基线的差值，并统一换算为百分点。为估计种子噪声，作者从30篇论文汇总823个独立训练间标准差，按模型规模、任务族和分数类型建表，每篇论文先取中位数再跨论文取中位数。对117个可匹配增益，使用阈值B(s;r1,r2)=1.96s√(1/r1+1/r2)判断是否超过假定标准差s下的种子噪声，未说明重复次数或取多次运行最佳值时按一次训练计，并做最小、中位和最大已发表标准差的敏感性分析。

### 三、结果（Result）
292篇合格论文中仅31篇（10.6%）在主比较中明确报告重复训练；189篇报告某种重复的论文中有145篇（76.7%）仅重复评测，94篇未作重复说明，9篇明确为单次训练。240个以准确率、成功率、通过率或胜率表示的增益中位数为1.9个百分点，四分位为0.7和3.7，10%至90%分位为-0.2至6.6，且有12个为负增益。8个至少有3篇来源论文的模型规模—任务设置中，已发表训练间标准差中位数为0.60至3.26个百分点。117个可匹配增益在采用匹配论文的中位离散度时，44个（37.6%）超过1.96倍差值标准误；采用最低和最高离散度时分别为63.2%和1.7%，其中72个增益是否超过种子噪声取决于所假定的已发表离散度。

### 四、结论（Conclusion）
该审计表明，当前RL后训练论文中明确用独立重复训练支持主比较的比例很低，大量所谓重复只是对固定检查点重复评测，不能替代重复训练来估计种子噪声。多数报告增益幅度较小，而训练间波动可与其同量级甚至更大，很多提升是否显著取决于假定的离散度；因此论文应报告多次独立训练的均值、方差和训练次数，并避免将小样本评测误差当作方法稳健性的证据。

### 五、方法论与关键技术细节
抽样框为公开仓库快照中的1,310篇论文，预先固定随机种子抽取并纳入300篇；合格标准要求提出并实际训练语言或多模态语言模型方法，排除纯分析、推理时方法、纯监督微调和无训练实验的理论工作。重复类别按优先级编码，附录中的主比较重复可计入，但仅侧实验重复不计；多模型或数据集上的比较不计入训练重复次数r1、r2。增益优先取主文第一张符合规则的表，排除消融、未训练模型、仅引用行和从图中读出的近似值，负差值保留。种子标准差条目排除重复评测、来源不明是否为训练种子、仅监督训练、复制结果、重复条目、同一运行的中间检查点、仅保留成功种子的结果、非测试题占比分数和奖励模型准确率；标准误、区间或极差在信息足够时换算为标准差，无标签±按标准差处理并做小样本偏差校正。统计阈值假设两组分数独立正态、均值差为零且共同标准差已知，双侧检验正尾概率为0.025，但这只是条件比较而非正式显著性检验；结果还受跨配置迁移已发表标准差、固定规则所得增益可能不同于作者强调增益、未报告训练次数按一次计及仅117/240增益可匹配等局限影响。
