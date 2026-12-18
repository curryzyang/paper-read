# Online Predictive Coding for Adaptive Shape Control of Soft Robots

- 区域：精读区
- 排名：3
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Baljinder Singh Bal, Muhammad Sunny Nazeer, Alexandre Pitti, Laura Cohen, Lola Cañamero, Cecilia Laschi
- 机构：CY Cergy Paris University, National University of Singapore
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.27250v1) · [PDF](https://arxiv.org/pdf/2612.27250v1)

## TLDR
The paper proposes a bio-inspired Predictive Coding Recurrent Neural Network with known inputs (PC-RNN-I) that enables online adaptive shape control of soft robots, showing that adaptive reference correction driven by online prediction-error learning recovers and improves tracking where naive closed-loop recurrent control fails, achieving the lowest tracking error among benchmarked online learners.

## Abstract
Soft robots are well suited to tasks requiring adaptability and safe interaction, but their compliance introduces nonlinear effects that make modeling difficult. Therefore, they are typically controlled with data-driven methods trained offline on fixed data. Prior work has proposed online learning mechanisms to improve controllers without retraining the policy. Inspired by theories of adaptive behavior in biological systems, where prediction-error minimization can be cast as a free-energy-minimizing process, we propose the Predictive Coding Recurrent Neural Network with known Inputs (PC-RNN-I), a bio-inspired online learner that refines its predictions through repeated inference steps and precision learning. We demonstrate it on shape control with a cable-driven soft arm, showing that naively closing the loop around a learned recurrent policy degrades tracking below the open-loop policy itself, a failure not observed for the feedforward policies previously corrected this way, whereas an adaptive reference correction driven by online learners recovers and improves it without an additional offline training dataset. Furthermore, we benchmark recurrent and non-parametric online learners as adaptive forward models in open-and closed-loop tasks, including temporary faults. Our method achieves the lowest tracking error, thanks to its low prediction error and variance.


## 精读解读（中文）
### 一、研究动机
软体机器人依靠柔顺性实现适应性与安全交互，但非线性效应使建模与控制困难，现有数据驱动控制器多在固定数据上离线训练，难以应对外部扰动或训练分布外的工况。已有在线学习工作大多局限于非参数化模型（如高斯过程）与多层感知机前馈策略，且前向模型通常只按开环预测误差挑选，从未在闭环跟踪任务中验证，循环策略在闭环下的行为也缺乏研究。受生物适应行为中预测误差最小化可视为自由能最小化过程的启发，作者希望在不为控制策略重新训练、也不增加离线数据集的条件下，实现软体机器人的在线自适应控制。

### 二、技术方案（Method）
作者提出 PC-RNN-I（带已知输入的预测编码循环神经网络）：将控制策略视为固定的离线训练好的 LSTM 逆模型，在控制回路上外接一个自适应前向模型；该前向模型由预测编码网络实现，含生成模型（信念状态 x_k、参数 P_k 与可学习的精度 π_x、π_y）和感觉层，输入当前观测的预测误差 e_k，通过重复 N 次推理步更新信念 Δx_k、再通过 N 步精度/参数学习 ΔP_k 来最小化预测误差（自由能）。控制时用前向模型预测误差 ê_k 对参考指令做自适应参考修正，与原始参考叠加后送入固定的循环逆模型；同时以循环与非参数化（如高斯过程类）在线学习器作为自适应前向模型，在开环与闭环（含临时故障）任务上做基准对比。

### 三、结果（Result）
在缆索驱动软体臂的形状控制实验中，直接对已学到的循环策略做朴素闭环反馈会使跟踪误差反而劣于其自身的开环策略，这一失败现象在以往被如此修正的前馈 MLP 策略中并未出现；而采用在线学习器驱动的自适应参考修正后，无需额外离线训练数据集即可恢复到并超过开环性能。在把多种循环与非参数化在线学习器当作自适应前向模型的开环、闭环及临时故障基准中，PC-RNN-I 取得最低的跟踪误差，原因在于其预测误差更低、预测方差更小。

### 四、结论（Conclusion）
预测编码循环网络 PC-RNN-I 能作为软体机器人控制中的有效自适应前向模型，通过低误差、低方差的在线预测支撑参考修正，从而在分布变化与临时故障下保持并提升跟踪性能。对于循环控制策略，朴素闭环反馈可能有害，自适应的参考层级修正是必要且有效的；在线预测精度的学习是性能提升的关键来源，且整个方案不需要重新训练策略或额外离线数据。

### 五、方法论与关键技术细节
实验平台为缆索驱动软体臂的形状控制，离线训练固定 LSTM 逆模型 f_control，在线仅更新前向模型；预测编码模块包含生成模型（信念 x_k、参数 P_k、可学习精度 π_x 与 π_y）与感觉层，交替执行 N 次推理更新 Δx_k 与 N 次参数/精度学习 ΔP_k，以预测误差 ε_k 驱动；控制律用前向模型输出的 ê_k 对参考 z^r_k 做修正后再输入策略。对比对象包括循环与非参数化（高斯过程类）在线学习器，评测涵盖开环、闭环与临时故障场景，评价指标为跟踪误差及预测误差/方差。局限在于仅在单一软体臂形状控制任务上验证，精度参数与迭代步数 N 等超参的影响未系统给出，且方法依赖离线预训练的循环策略质量。
