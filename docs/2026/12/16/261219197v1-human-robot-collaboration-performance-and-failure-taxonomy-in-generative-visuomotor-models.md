# Human-Robot Collaboration Performance and Failure Taxonomy in Generative Visuomotor Models

- 区域：精读区
- 排名：9
- 匹配度：3.8/10
- 来源：arxiv
- 作者：Amanuel Ergogo, Grant Henderson, Miguel Mateo Osorio Vela, Vidhi Mudaliar, Zhao Han
- 机构：University of South Florida
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19197v1) · [PDF](https://arxiv.org/pdf/2612.19197v1)

## TLDR
In an N=32 medication-dispensing collaborative kitting study, generative visuomotor policies (ACT and Diffusion Policy) achieved lower collaboration success than human-human teams but faster completion times, and video analysis identified 95 failures across six categories—passive waiting, redundant retrieval, capability miscalibration, task model uncertainty, safety avoidance, and safety conflict—leading to three design priorities: intent clarification, capability/uncertainty calibration, and interruptible replanning.

## Abstract
Generative visuomotor policies, such as the Action Chunking Transformer (ACT) and Diffusion Policy, are commonly evaluated for autonomous solo manipulation skills, leaving their collaborative capabilities less understood. To assess their collaborative performance, we conducted a within-subjects study (N = 32) in a representative medication-dispensing collaborative kitting task, in which participants collaborated with either a human partner, a robot controlled by ACT, or a Diffusion Policy to fulfill a prescription. Leveraging a mixed-methods quantitative and qualitative analysis, we measured effectiveness, efficiency, and safety, and, through video analysis, we derived a taxonomy of collaboration failures. Results revealed that ACT and Diffusion have reduced collaboration task success: 81% for Human-ACT and 75% for Human-Diffusion, compared to nearly perfect success for Human-Human at 99%. Robot partners (ACT: 16.6s; Diffusion: 19s) were faster than Human-Human (23.3s), and a follow-up video analysis attributes this largely to communication time that helps effectively complete the collaboration. Identifying 95 collaboration failures through a qualitative video analysis by four independent coders, we categorized them into six categories: passive waiting, redundant retrieval, capability miscalibration, task model uncertainty, safety avoidance, and safety conflict. We suggest three potential design priorities for the human-robot interaction and human-centered robot learning communities to inform improvement of the collaboration performance of generative visuomotor policies: clarification of intent to reduce waiting and redundant retrieval, capability and uncertainty calibration to help humans form an accurate mental model and prevent task slowdown, and interruptible replanning to mitigate safety-critical failures. Project page: https://robot-learning-failure-analysis.therarelab.com/.


## 精读解读（中文）
### 一、研究动机
生成式视觉运动策略（如ACT和Diffusion Policy）通常在自主单人操作场景中评估，其在共享工作空间与人类协作时的表现和失败模式仍缺乏系统理解。现有行为树或有限状态机具有显式可追踪决策逻辑，而生成式策略从潜表示生成动作、不暴露人类可解释推理，可能妨碍协作者预期机器人行为。因此，需要在代表性协作任务中同时评估其有效性、效率和安全性，并建立任务 grounded 的协作失败分类。

### 二、技术方案（Method）
采用被试内设计（N=32，拉丁方平衡顺序），在药物配发协作kitting任务中比较Human-ACT、Human-Diffusion和Human-Human三种条件，参与者需与伙伴从两个药盘取药瓶、放入患者盒、核验并封盒后送至Ready-to-Order区。机器人平台为6-DoF SO-ARM 101机械臂加平行夹爪，使用顶置和腕部RGB相机；收集602条遥操作示范共216,874帧（30fps），先在452条SO100同任务数据上预训练，再在150条目标SO101示范上微调输出层。ACT以条件VAE和动作分块建模，损失为关节目标L1重建加KL正则，并用重叠块时间集成；Diffusion Policy以条件去噪扩散建模动作序列，采用噪声预测MSE/L2损失；两者均训练100,000次迭代、学习率1e-5，并进行亮度/对比度随机化。定量测量任务成功率、完成时间和共享空间安全相关指标，视频由四名独立编码者用grounded theory分析95次协作失败并归纳分类。

### 三、结果（Result）
协作任务成功率显著低于人类团队：Human-ACT为81%，Human-Diffusion为75%，而Human-Human接近完美（99%）。机器人伙伴完成更快：ACT平均16.6s、Diffusion平均19s，均快于Human-Human的23.3s；后续视频分析认为人类团队花费较多时间沟通以确保高成功率。视频分析识别出95次协作失败，归为六类：被动等待、冗余取物、能力误校准、任务模型不确定性、安全回避和安全冲突。

### 四、结论（Conclusion）
生成式视觉运动策略作为机器人队友时会出现成功率下降，但完成时间反而更短，说明仅用自主操作或效率指标不足以评价协作能力。失败分类学表明问题集中在意图不可读、能力与不确定性沟通不足，以及人类行动改变状态后无法中断重规划。作者据此提出三项设计优先方向：提升意图清晰度以减少等待和冗余取物，进行能力与不确定性校准以帮助人类形成准确心智模型并避免任务拖慢，以及支持可中断重规划以缓解安全关键失败。

### 五、方法论与关键技术细节
关键实现包括：同一任务和环境下的602条示范、452条预训练加150条目标机器人微调、30fps多视角RGB与关节/夹爪状态输入；ACT使用动作分块条件VAE、L1重建、KL正则和时间集成，Diffusion使用条件去噪与噪声预测L2损失，二者均训练100k迭代、学习率1e-5并做图像亮度/对比度增强。研究采用被试内三条件和拉丁方平衡，机器人配备紧急脚踏，安全通过共享空间同时/冲突访问及失败编码考察；失败分类来自95个事件、四名独立编码者的视频归纳分析，并公开codebook与视频浏览工具。局限在于单一药物配发任务、32名参与者、实验室工作空间与特定SO101平台，Human-Human条件由另一名参与者遥操作机器人实现，结果向其他协作任务和更大规模人群的外推仍需验证。
