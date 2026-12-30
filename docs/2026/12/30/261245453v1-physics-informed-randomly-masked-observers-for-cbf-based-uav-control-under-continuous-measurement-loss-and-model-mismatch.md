# Physics-Informed Randomly Masked Observers for CBF-Based UAV Control Under Continuous Measurement Loss and Model Mismatch

- 区域：精读区
- 排名：3
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Guanlin Wu, Sounghwan Hwang, Yifan Guo, Kartik A. Pant, Minhyun Cho, Inseok Hwang
- 机构：Purdue University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45453v1) · [PDF](https://arxiv.org/pdf/2612.45453v1)

## TLDR
PiRaMO is a physics-informed observer that combines a nominal-dynamics prior with a recurrent residual network trained under random blackout masking to maintain accurate state estimates for CBF-based UAV safety control during measurement loss and unknown model mismatch, achieving strong simulation performance and successful sim-to-real flight under wind disturbances.

## Abstract
Control barrier function (CBF) safety filters provide a computationally efficient approach to enforcing safety in unmanned aerial vehicles (UAVs). However, model mismatch arising from actuation delays and external disturbances can cause estimation errors to accumulate during continuous measurement loss (i.e., blackouts), reducing the effectiveness of CBF-based safety filters. In practice, the next measurement may arrive too late to prevent a collision. We propose PiRaMO, a physics-informed observer that compensates for unknown model mismatch even in the absence of new measurements. Our approach effectively combines a physics prior derived from the nominal dynamics with a recurrent network that estimates the state residual from earlier measurements and control inputs. We train PiRaMO with random blackout masking to maintain accurate state estimates throughout blackouts of varying onset and duration. Simulations show that PiRaMO achieves the highest overall safe completion rate and generalizes to delays and crosswinds beyond the training range. Trained solely in simulation, PiRaMO safely completes 14 of 15 real-world flights under wind disturbances.


## 精读解读（中文）
### 一、研究动机
无人机在连续测量丢失（黑障）和未知模型失配（执行延迟、外部扰动）下，基于CBF的安全滤波器会因状态估计误差累积而低估碰撞风险。现有EKF、增广EKF和KalmanNet依赖测量新息修正，在黑障期间无法补偿模型失配，而测量鲁棒CBF和置信CBF通常以保守安全裕度处理不确定性。因此需要一种在无新测量时仍能维持准确状态估计的观测器。

### 二、技术方案（Method）
PiRaMO由物理先验、循环残差估计器和随机黑障掩码训练组成。先验从最近可用测量时刻s_k的估计出发，用标称动力学f和控制输入向前传播，并在黑障期间继续延伸；循环网络N_phi以先验状态、测量残差、上一控制输入、测量可用标志和距上次测量时间为输入，输出状态残差hat r_k，最终估计hat x_k=bar x_k+hat r_k。训练时随机生成连续黑障区间，黑障长度在B_min到B_max间均匀采样，可用测量段长度按几何分布采样以控制期望缺失率rho，并用仿真真值监督归一化残差MSE；同时采用闭环数据收集与训练，先用真值状态反馈数据集S_0初始化，再以当前观测器闭环采集新数据并混合S_0重复80轮，从最后十轮按验证安全完成率选择模型。控制端将估计状态送入高阶CBF安全滤波器，求解最小化偏离标称跟踪控制的二次规划，并在不可行时用带惩罚的松弛变量放松约束。

### 三、结果（Result）
仿真门穿越任务表明，PiRaMO在单次长黑障、多次短黑障及不同缺失率下取得最高总体安全完成率，并在4 s黑障下安全完成率超过99%。该方法对超出训练范围的执行延迟和侧风仍具泛化能力，消融实验验证了物理先验与随机黑障掩码的贡献。仅用仿真训练的PiRaMO在真实Crazyflie飞行中，于软件注入延迟、软件侧风和真实风扇气流扰动下完成15次飞行中的14次，并取得最低位置误差。

### 四、结论（Conclusion）
PiRaMO通过将标称物理动力学与循环残差学习分离，并在训练中随机遮蔽连续测量区间，可在未知模型失配和不可预测黑障下持续补偿状态估计误差，从而提升CBF安全滤波器的有效性。仿真与实飞结果说明该方法对黑障模式、延迟和风扰具有较强鲁棒性与仿真到实物的迁移能力。

### 五、方法论与关键技术细节
问题设置为离散系统x_{k+1}=f(x_k,u_{k-d})+w_k，观测器仅知标称模型f和测量函数g，并将延迟d与扰动w_k视为未知模型失配；状态为四维位置与速度，安全约束由椭圆障碍的二次屏障函数描述且假设相对度为二。先验窗口M控制物理传播长度，残差网络输入包含a_k和自上次测量以来的时间tau_k，因此在黑障中仍可利用控制输入与时间信息推断残差；损失对训练残差按均值和标准差归一化并沿完整回合反向传播。随机掩码的缺失率由黑障长度和可用段长度的期望决定，闭环训练迫使观测器适应自身估计误差诱导的状态分布。局限包括依赖可用性标志和已知标称动力学、仅在门穿越场景与仿真数据上训练、CBF约束采用松弛处理，且网络对超出训练分布的极端失配或更长黑障的外推能力仍需验证。
