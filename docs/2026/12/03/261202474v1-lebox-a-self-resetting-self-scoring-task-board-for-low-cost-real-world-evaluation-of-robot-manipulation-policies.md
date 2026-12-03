# LeBox: A Self-Resetting, Self-Scoring Task Board for Low-Cost Real-World Evaluation of Robot Manipulation Policies

- 区域：精读区
- 排名：9
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Simon Cowling
- 机构：fysical.ai
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02474v1) · [PDF](https://arxiv.org/pdf/2612.02474v1)

## TLDR
LeBox is an open-source, modular, BusyBox-compatible task board for low-cost real-world evaluation of SO-101/LeRobot manipulation policies that uses one serial bus servo per degree of freedom as a back-drivable joint, absolute state sensor, and automatic reset actuator—enabling self-resetting and self-scoring physical trials without human operators or robot-executed reset policies.

## Abstract
Measuring the real-world success rate of any robot policy (including learned manipulation) requires many physical trials, and every trial ends with a person returning the scene to a start state (resetting the environment) and judging the outcome (scoring). For low-cost arms this human time, not robot time or compute, limits how many trials are run. We present the design of LeBox, an open task board for the LeRobot ecosystem and the SO-101 arm in which the environment resets and scores itself, completely independent of human interaction. Every manipulable element is built around the same serial bus servo that drives the arm, and that one servo has three roles: with torque disabled it is a passive, back-drivable joint that the robot operates; its absolute encoder reports the element's state as ground truth for scoring; and with torque enabled it returns the element to any commanded or randomised start state. LeBox is modular: each element is a self-contained tile with its own servo, and tiles interlock in any number and arrangement on a single daisy-chained bus. The first configuration is a 2x2 block of four modules (a knife switch, a rotary dial, a push-pull plunger and a linear slider) with printed markings so that goals can be specified in language. The modules reuse the tile interface of Microsoft's BusyBox benchmark. To our knowledge, LeBox is the first open-source task board whose elements reset and score themselves with on-board actuation, requiring neither an operator nor a robot-executed reset policy, and no operator or camera system for scoring. The same automatic reset removes the operator's reset work when recording teleoperated demonstrations. The parametric CAD source is released with the paper. This is a design paper: the hardware build, software, testing and experimental results will be released in a subsequent version of this paper.


## 精读解读（中文）
### 一、研究动机
真实世界评估机器人操作策略需要大量物理试验，而每次试验后都要由人把场景复位到初始状态并判定结果，对SO-101等低成本机械臂而言，操作员时间而非机器人时间或算力成为试验数量的瓶颈。现有自动评估系统多让机器人用学习或规划的复位策略完成复位，但会引入额外学习组件、占用机器人时间，并且仍需独立的成功检测器。LeBox因此让环境自身完成复位与评分，以降低低成本真实世界评估和遥操作示教采集的人工成本。

### 二、技术方案（Method）
LeBox把每个可操作元件围绕与SO-101相同的Feetech STS3215串行总线舵机构建，并让同一舵机承担三种角色：试验时关闭扭矩作为可背驱被动关节供机器人操作；用其12位绝对编码器连续记录关节坐标q，并在试验结束时仅凭q判定成功；试验间开启扭矩把元件驱动到指定或随机初始值q0，并用同一编码器确认到位后再次关闭扭矩。硬件采用BusyBox瓦片接口的模块化自包含瓦片，首个配置为2×2四模块，即三位置刀开关、270°旋钮、20 mm推拉柱塞和40 mm直线滑轨，瓦片可任意数量与排列互锁，并由单条菊花链总线连接；几何由CadQuery参数化脚本读取BusyBox和STS3215模型生成，控制和评分独立于被测机器人。评估协议使用面板印刷标记支持语言目标指定，并以连续误差指标评分；同一自动复位也用于遥操作示教回合之间。

### 三、结果（Result）
本文是设计论文，尚未完成硬件搭建、软件发布和实验测试，因此没有真实成功率、误差指标或可复现对比实验结果。设计给出的核心参数为：四模块行程分别±40°、270°、20 mm和40 mm，对应舵机行程80°、270°、95°和191°；按每转4096个编码器计数折算到元件端的分辨率约为0.10 mm（开关横杆处）、0.088°、0.018 mm和0.018 mm，且不含齿轮回差。背驱力按F≈τb/r估算，每0.01 N·m背驱力矩约需0.15 N（开关）、0.22 N（旋钮每指）和0.83 N（滑轨与柱塞），其中齿条驱动模块的估算仅为下界。

### 四、结论（Conclusion）
LeBox提出了首个据作者所知的开源任务板设计，其元件通过板载执行器自行复位并自行评分，不需要操作员、相机评分系统或机器人执行的复位策略，并可与现有BusyBox模块混用以支持可复现的低成本评估。其代价是通用性限于单自由度铰接夹具，且当前仅为设计阶段，硬件构建、软件、测试和实验结果将在后续版本发布。总体而言，该设计若能通过验证，可显著减少评估与示教数据采集中的人工复位和评分时间。

### 五、方法论与关键技术细节
关键实现细节包括：每个自由度使用一个STS3215舵机，指定1/147齿轮比以降低背驱难度；开关和旋钮直接耦合，柱塞与滑轨通过模数1.5、16齿小齿轮和齿条耦合，杠杆臂分别为66 mm、23 mm和12 mm；所有元件行程控制在一圈以内，使绝对编码器无需上电回零，且复位是同一传感器上的位置闭环。评分不使用相机、分类器或人工，仅用编码器读数q，因此无学习组件、损失函数或训练超参数；主要局限是齿轮回差、齿条滑动摩擦、齿条-小齿轮分离力和离轴推动导致的卡滞尚未测量，齿条模块背驱力估算为下界，2×2外形295×221×75 mm的装配干涉也尚未经物理装配验证。参数化CAD源随论文发布，面板块保留BusyBox外缘并替换中央78.8 mm方形区域。
