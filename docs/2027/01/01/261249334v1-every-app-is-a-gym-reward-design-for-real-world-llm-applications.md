# Every App Is a Gym? Reward Design for Real-World LLM Applications

- 区域：精读区
- 排名：3
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Arbel Haiman, Ido Glanz, Matan Weksler
- 机构：Pelles AI
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49334v1) · [PDF](https://arxiv.org/pdf/2612.49334v1)

## TLDR
This paper argues that deployed LLM applications can serve as natural sources of RL rewards, showing in a valve-schedule case study that an audited, application-derived reward with partial credit and citation constraints enables about an hour of LoRA training to raise a small model’s held-out exact-cell accuracy from 70.0% to 96.5%, while the same grader also improves the surrounding harness by enforcing citation compliance and improves performance on real manuals.

## Abstract
Reinforcement learning (RL) teaches a model a job only as well as its reward describes that job. We argue that deployed LLM applications are a natural starting point for building such rewards, and study the idea on one task: filling a construction equipment schedule, here for valves. For each equipment type and size, an agent must find the approved manufacturers in a specification, cite the pages that name them, and flag departures from the contractor's standard. We turn the application into a sandboxed practice environment, generate projects whose answers are written first, and build a reward with partial credit, an exact-match term, a citation rule and hard constraints, audited against scripted shortcuts. About an hour of LoRA training takes Inkling-2-Mini from 70.0% to 96.5% exact-cell accuracy on held-out generated projects, against 92.1% for Claude Sonnet 5.5, at about 1/18 of its inference cost. On 20 cells from four public manuals, the trained model reaches 79.4%, against 35.0% for the untrained model and 33.8% for Claude Sonnet 5.5. Without training, the same grader also improves the harness: its citation rule, applied as a filter, lifts Sonnet to 72.5% on real manuals and 96.1% on generated projects, and the untrained model to 78.8%, 0.6 points below the trained model (post hoc; 95% CI [-7.5, 8.6]), so the real-manual gain from training was mainly citation compliance. A filter recovers only cells whose content is already right: on generated projects, training keeps a 20.9-point lead over the filtered untrained model. A good grader is thus the objective for the whole system: the harness from day one, the weights where training matches the work. We outline how platforms could build, audit and improve such rewards. Training is per tenant: no customer's data trains a model that serves another customer. The real test is small; larger tests and ablations will follow.


## 精读解读（中文）
### 一、研究动机
强化学习中学到的行为质量取决于奖励对任务的刻画，而真实LLM应用中的审查、分派和表格填写等工作通常缺少廉价且精确的奖励。作者认为已部署应用已经定义了记录类型、操作、约束和完成答案的形态，因此是构建任务奖励的自然起点，并以建筑设备表中最典型的阀门首选设备表填写作为案例，追问同一奖励用于训练权重与用于改进推理侧harness各自能带来什么。

### 二、技术方案（Method）
作者把生产中的PVF Preferred Schedule应用改造成沙盒练习环境：项目生成器先写答案键，再渲染约36页合成规格书；智能体通过搜索、读取页面、填写单元格和结束操作完成每个设备行/尺寸列，输出设备类型、获批制造商、来源页码及是否偏离承包商主表。奖励由部分得分、精确匹配项、引用规则和硬约束组成，并针对脚本化捷径进行审计；训练用LoRA在Tinker上做组相对策略梯度，每步16个任务×8次尝试，约1小时更新Inkling-2-Mini，再在留出合成项目和4本公开手册的20个真实单元格上比较训练、未训练模型、Claude Sonnet 5.5及后处理引用过滤。

### 三、结果（Result）
在留出合成项目上，约1小时LoRA训练把Inkling-2-Mini的精确单元格准确率从70.0%提升到96.5%，高于Claude Sonnet 5.5的92.1%，推理成本约为其1/18。在4本公开手册的20个真实单元格上，训练后达到79.4%，未训练模型为35.0%，Sonnet为33.8%；不用训练而把同一评分器的引用规则作为过滤器后，Sonnet在真实手册和合成项目上分别升至72.5%和96.1%，未训练模型在真实手册上升至78.8%，仅比训练模型低0.6个百分点（事后检验95% CI [-7.5, 8.6]），说明真实手册上的训练增益主要来自引用合规。过滤器只能挽回内容本已正确的单元格，在合成项目上训练模型相对过滤后的未训练模型仍保持20.9个百分点领先。

### 四、结论（Conclusion）
好的评分器本身就是整个系统的优化目标：在训练与真实工作分布匹配处用它更新权重，在训练前就用它改进提示、工具和后处理harness。真实手册上的主要收益来自引用合规而非内容能力，且当前真实测试规模很小、后续需要更大规模测试和消融；训练按租户隔离，任何客户数据都不会训练服务其他客户的模型。

### 五、方法论与关键技术细节
合成数据采用答案键先行的程序化生成，规格书约36页且制造商名称为虚构，奖励同时追求密集信号与严格性：部分得分保持组内信号，精确匹配、引用规则和硬约束抑制“只列最可能制造商”等捷径，但论文指出未通过消融量化各部分贡献；训练关键设置为16任务×8尝试的组相对策略梯度加LoRA、约1小时，真实评估为8次尝试/任务、20个单元格，事后置信区间较宽。主要局限包括真实测试样本小、合成与真实分布差距、惯例被写进评分器、部分实验为事后分析，以及部分得分和引用规则的独立收益尚未测量。
