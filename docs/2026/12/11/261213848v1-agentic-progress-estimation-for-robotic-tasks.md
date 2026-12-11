# Agentic Progress Estimation for Robotic Tasks

- 区域：精读区
- 排名：7
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Minha Lee, Jonghoon Lee, Byungwoo Jeon, Seong Hyeon Park, Jinwoo Shin
- 机构：Ajou University, KAIST, RLWRLD
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13848v1) · [PDF](https://arxiv.org/pdf/2612.13848v1)

## TLDR
**TLDR:** The paper proposes **Agentic Progress Estimation (APE)**, a training-free multi-agent VLM framework that verifies robot motion effects from gripper-, object-, and contact-centric perspectives to produce a structured progress state—including failure timing, type, and re-entry point—thereby improving failure diagnosis, recovery, and robot foundation model success rates.

## Abstract
Robot foundation models have achieved remarkable progress in robotic manipulation, yet they often do not verify whether their actions produce the intended effects. Agentic harnesses address this by monitoring execution with an external progress estimator and intervening upon failure. However, existing estimators infer progress from the overall appearance of the scene, which makes them unreliable when an action fails, and reduce it to a single scalar that cannot help the harness diagnose when, why, and where to resume. To address these limitations, we propose Agentic Progress Estimation (APE), a novel framework that estimates progress more accurately and extends it to a structured progress state capturing failure timing (When), type (Why), and re-entry point (Where). Our key insight is that accurate progress estimation requires verifying the physical effects of robot motion from multiple specialized perspectives, and deviations from the expected effects provide the diagnosis. Specifically, we introduce three agents, built on off-the-shelf vision-language models (VLMs), that track gripper motion, object states, and physical contact. APE then coordinates these agents and fuses their evidence, grounding both progress and diagnosis rather than merely predicting them from fragmentary observations. In our experiments on RoboCasa365, APE demonstrates significant improvements in failure diagnosis and recovery, such as up to 28.5 points in diagnosis F1 over the strongest baseline and a relative improvement of 70% in the success rate of a recent robot foundation model without any training. Furthermore, we show that APE can even curate a policy's own rollouts for training by weighting each segment with its progress gain, boosting the success rate by 37% in simulation and 60% on a real robot.


## 精读解读（中文）
### 一、研究动机
机器人基础模型虽在操作任务上进展显著，但通常不验证动作是否产生预期效果；现有执行监控依赖外部进度估计器，而这类估计器多从场景整体外观推断进度，动作失败后仍可能误判进度上升，且只输出单一标量，无法告诉执行框架何时、为何失败以及从哪里恢复。

### 二、技术方案（Method）
APE是无需训练的多智能体框架，输入任务指令、固定外视角视频与腕部相机视频，不访问机器人动作、本体感觉或仿真状态；执行前将任务分解为N个子任务，为每个子任务定义带进度值的期望物体状态序列并选择跟踪视角。执行中三个现成VLM智能体分别工作：Gripper-Centric Tracking根据初始、前一和当前帧及腕部帧跟踪夹爪运动、估计当前子任务与子任务内连续进度；Object-Centric Tracking比较初始与当前帧，按从目标态到初始态自上而下检查期望物体状态并检测掉落等异常；Ego-Centric Verification仅在需要接合证据时用腕部前后帧验证夹爪是否物理接触目标。融合时OCT给出可行进度区间并验证完成，Ego证据细化区间，GCT的连续估计被裁剪到细化区间内，并通过非对称时序滞回抑制瞬时回退；当证据与预期效果矛盾时输出包含各子任务进度、失败时间、失败类型和重入点的结构化进度状态。

### 三、结果（Result）
在RoboCasa365上以GR00T N1.5为主要评估对象，APE在When、Why、Where三类失败诊断上均取得最高F1，相对最强基线最高提升28.5点；其诊断触发恢复技能库后，使GR00T N1.5成功率相对提升70%，且无需额外训练。进一步用APE按进度增益为策略自身rollout加权以筛选训练数据，使仿真成功率提升37%、真实机器人成功率提升60%。

### 四、结论（Conclusion）
APE把进度估计从单一标量扩展为融合多视角物理效果证据的结构化进度状态，使进度、失败诊断和恢复决策共享同一证据基础。结果表明，基于现成VLM的多智能体协调可在不训练的情况下同时改善失败诊断、执行恢复和离线强化学习的数据筛选。

### 五、方法论与关键技术细节
关键实现包括OCT按终态到初态自上而下检查期望状态、对回退采用需连续h次估计的非对称时序滞回、将OCT区间上界设为90以保留单独完成验证、仅在需要时调用腕部接合验证，以及用GCT估计裁剪到OCT与Ego细化后的区间。局限性在于依赖VLM推理因而有延迟与成本，性能受任务分解、视角选择和期望状态定义影响，且仅使用视觉证据而不利用动作与本体感觉。
