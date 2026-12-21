# Measuring the Model, Not the Drive: How Well Do Open-Loop Metrics Predict Closed-Loop Driving Robustness under Visual Degradations?

- 区域：精读区
- 排名：4
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Shayok Bagchi, Abrar Majeedi, Yin Li
- 机构：Amazon, University of Wisconsin-Madison, West Lafayette Jr./Sr. High School
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29585v1) · [PDF](https://arxiv.org/pdf/2612.29585v1)

## TLDR
This paper compares open-loop and closed-loop corruption robustness for the DriveMoE driving policy and finds that open-loop waypoint displacement, though severity-ordered, is physically small and does not predict closed-loop Driving Score changes, so open-loop corruption scores measure model sensitivity rather than driving robustness.

## Abstract
Robustness of driving policies to camera corruption is usually reported open loop: corrupt a frame and measure how far the prediction moves. Closed-loop evaluation is mature but expensive, and to our knowledge the two have not been compared for the same policy under the same corruptions. We make that comparison for DriveMoE, a mixture-of-experts vision-language-action (VLA) model. We execute 130 closed-loop Bench2Drive runs in CARLA, covering ten routes under a clean condition and four camera corruptions at three severities, and replay the frames captured on the clean runs through the same model open loop with identical per-frame corruption seeds (6,298 frame evaluations). The open-loop quantity, the displacement of the predicted waypoints from the model's own clean prediction, measures sensitivity and not task error. It increases with severity in every corruption family, but it is small in physical terms: 0.7 to 5.2 cm on average and up to 15.2 cm at the 95th percentile. Closed loop, the paired change in Driving Score against each route's clean run lies between -3.85 and +10.73 points across the twelve corrupted conditions, and every 95% confidence interval contains zero. With one run per cell the design resolves only mean changes of about 23 points, and the clean runs of one route span 64 points, so the result bounds the effect of corruption and does not establish that the policy is robust. TCP, whose predictions move by 0.47 to 1.22 m under the same corruptions, scores below DriveMoE on matched cells and loses Driving Score at the highest severity. An open-loop corruption score should therefore be reported in physical units and read as a measure of the model. A claim about closed-loop driving requires closed-loop runs with repeated seeds.


## 精读解读（中文）
### 一、研究动机
驾驶策略对相机退化的鲁棒性通常以开环方式报告，即对单帧施加扰动并测量预测偏移，而闭环评测成熟但代价高昂；据作者所知，此前尚无研究在同一策略、同一退化实现下把两者放在一起对比。作者此前在水下视觉导航中的初步实验显示，逐帧检测率对任务成功预测很差，16个条件下r=0.78，去掉一个灾难性条件后降至0.27，秩相关近乎为零，这提示驾驶任务中感知误差可能以不同方式影响任务结果。因此本文追问：逐帧开环退化响应能否预测闭环行驶结果的变化。

### 二、技术方案（Method）
在CARLA 0.9.15上使用未修改的Bench2Drive评测框架对DriveMoE（稀疏混合专家VLA模型）执行130次闭环运行，覆盖10条路线、1个干净条件和4类相机退化（高斯噪声、运动模糊、雾、亮度）各3个ImageNet-C严重度（1/3/5），共13个条件；退化注入在智能体封装内、CARLA渲染之后、模型读取之前，仅作用于相机BGR通道，BEV输入与车辆状态、目标路径点保持干净，物理、控制、场景与评分均不变。为保证配对比较严格，逐帧退化由sha256(corruption, severity, route_id, frame_idx)确定性播种，闭环与开环共享同一退化实现。开环侧把干净闭环运行中采集的帧在相同种子下重放通过同一模型（共6298次帧评估），以预测路径点相对模型自身干净预测的位移作为开环量；另在22个匹配（路线、退化、严重度）单元上评测预测偏移大得多的TCP基线作为对照。

### 三、结果（Result）
开环位移在每个退化族内都随严重度单调增大，最低到最高严重度间放大2.1到6.5倍，但物理尺度很小，均值为0.7至5.2厘米，95百分位最高仅15.2厘米；该量度刻画的是输出移动幅度而非输出是否变差。闭路上，相对各路线干净运行的Driving Score配对变化在12个退化条件下介于-3.85到+10.73分之间，所有95%置信区间都包含零；单单元仅一次运行的设计只能分辨约23分的均值变化，而同一路线干净运行间跨度达64分，路线身份解释了61%的方差。作为对照，TCP在相同退化下预测偏移0.47至1.22米，约为DriveMoE最大条件均值的九倍，在三条静态路线上最高严重度下有3/4的退化类型DS下降，且在22个匹配单元中有21个DriveMoE得分不低于TCP。

### 四、结论（Conclusion）
逐帧开环退化分数是一个定义良好的模型测量，应当以物理单位报告并关注其绝对尺度，而不只是一致性排序，但它不能支撑关于闭环行驶鲁棒性的结论；唯一可检测的开环退化效应与路线身份带来的巨大方差相比微不足道，本文结果界定的是退化的效应上界而非证明策略鲁棒。要对闭环驾驶做出主张，必须使用带重复种子的闭环实验，开环评测仍可作为参数扫描的廉价开发代理，但需明确其可信范围。

### 五、方法论与关键技术细节
数据与设计为10条Bench2Drive路线×13条件各运行一次（130次闭环运行，单条路线闭环耗时35至260分钟），开环重放6298帧，两模型共享同一确定性逐帧种子实现严格配对；关键局限是每个格子仅一次运行、统计功效低（约23分可分辨阈值）、单路线干净运行方差达64分、路线分组分类在结果之后选定故仅视为假设。退化仅作用于三路相机BGR通道而车辆状态与路径里程输入保持干净，因此结论针对相机退化下的完整策略，并未隔离视觉通路本身的鲁棒性，也不意味着对其他感知退化的鲁棒性。MoE路由器（场景专家路由与技能专家top-3/7路由）在退化输入下是否发生专家选择漂移、是否与失败路线相关，本文未做测试，留作后续工作。
