# Hy-Embodied-Apexio-1.0: Always-On Perceptual Embodied X-agent for Interactive Operations

- 区域：精读区
- 排名：6
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Weijie Zhou, Yuyang Zhang, Zibo Zhang, Chengwei Zhu, Yufei Huang, Zeyu Huang, Yuchun Guo, Haitao Lin, Minghui Wang, Yubo Dong, Kaixuan Wang, Xingyu Zhou, Mingming Yu, Lingzhu Xiang, Ling Chen, Yajuan Zhu, Yueyu Long, Yuchen Si, Zisheng Lu, He Zhang, Zhengyou Zhang
- 机构：Tencent Robotics X, Futian Laboratory, Tencent Hy Team
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13810v1) · [PDF](https://arxiv.org/pdf/2612.13810v1)

## TLDR
Hy-Embodied-Apexio-1.0 is a stratified embodied architecture that decouples on-demand deliberative cognition from an always-on perception-action core—using latent Mixture-of-Transformers experts and out-of-loop goal caching—to enable continuous, low-latency robot operation with high task success and reduced computation.

## Abstract
Autonomous robots operating continuously in open environments must organize behavior around extrinsic and intrinsic goals, deciding when to act, wait, or re-plan. This requires an uninterrupted perception-action loop balancing cognitive capability, responsiveness, and compute cost, avoiding per-step deliberation and fixed schedules that waste idle calls or miss critical events. We present Hy-Embodied-Apexio-1.0, a stratified embodied architecture decoupling an on-demand cognition tier from an always-on perception-action (PerAction) core via top-down delegation and bottom-up escalation. Cognition-Sys2 handles deliberative planning for complex tasks and escalated events, while Cognition-Sys1 grounds routine requests and subgoals in the current scene as goal tokens cached outside the control loop. PerAction unifies three experts in a latent Mixture-of-Transformers (MoT) backbone: a goal-blind Perception Expert, a goal-conditioned Action Expert for control and progress estimation, and an action-conditioned, goal-isolated Prediction Expert forecasting physical consequences during execution and standby. Prediction discrepancies or subgoal completion wake cognition on demand to reassess and re-plan. We pre-train this model family on up to 30.6k effective hours of cross-embodiment robot and human data. In continuous real-world operation, it matches periodic polling at 95% success while cutting Cognition-Sys2's input-token rate by 74%, and detects every scene event with only 5% empty-scene standby wake-ups. Out-of-loop goal caching keeps action latency at 7.8-28.1 ms across scales, faster than all compared VLAs and WAMs. On RoboTwin 2.0, with Cognition-Sys2 guidance, our flagship model reaches 79.4% average success (71.3% Clean-to-Random) at low latency, leading all compared baselines; in real-robot manipulation, it surpasses $π_{0.5}$ by 16.6 percentage points (83.3% vs. 66.7%).


## 精读解读（中文）
### 一、研究动机
开放环境中的机器人需要围绕外部与内部目标持续组织行为，自主决定何时行动、等待或重规划，而每步都进行深思或采用固定调度会浪费空闲调用并漏掉关键事件。为此需要一种不中断的感知—动作闭环，在认知能力、响应速度和计算成本之间取得平衡。

### 二、技术方案（Method）
提出分层具身架构，将按需认知层与常开感知—动作核心 PerAction 解耦，通过自顶向下委派和自底向上升级协同。Cognition-Sys2 负责复杂任务与升级事件的审慎规划，Cognition-Sys1 将常规请求和子目标在当前场景中接地为 goal tokens，并缓存在控制环外。PerAction 在潜在 Mixture-of-Transformers 主干中统一三个专家：目标盲的 Perception Expert、目标条件的 Action Expert 用于控制与进度估计、动作条件且目标隔离的 Prediction Expert 在执行和待机时预测物理后果；当预测偏差或子目标完成时按需唤醒认知层重评估与重规划。模型家族在最多 30.6k 有效小时的跨具身机器人与人类数据上预训练。

### 三、结果（Result）
在连续真实世界运行中，该方法以 95% 成功率匹配周期轮询，同时将 Cognition-Sys2 的输入 token 率降低 74%，并以仅 5% 的空场景待机唤醒检测到全部场景事件。环外 goal 缓存使不同规模模型的动作延迟保持在 7.8–28.1 ms，快于所有对比的 VLA 与 WAM。RoboTwin 2.0 上，在 Cognition-Sys2 引导下旗舰模型达到 79.4% 平均成功率（Clean-to-Random 71.3%）且低延迟领先所有基线；真实机器人操作以 83.3% 对 66.7% 超过 π0.5 16.6 个百分点。

### 四、结论（Conclusion）
该工作表明，将常开感知—动作核心与按需认知层分层解耦，并以预测偏差和子目标完成驱动升级，可在保持高成功率与低事件漏检的同时显著降低认知调用和 token 成本。环外目标缓存带来的毫秒级动作延迟和跨基准领先结果，说明该架构适合持续交互式具身操作。

### 五、方法论与关键技术细节
关键实现点包括：用 30.6k 有效小时跨具身机器人与人类数据预训练；将 goal tokens 缓存在控制环外以压低延迟，实测 7.8–28.1 ms；以 Prediction Expert 的动作条件、目标隔离预测作为待机监测与升级触发器，实现 5% 空场景唤醒率和 74% 输入 token 率削减。方法依赖预测偏差校准与子目标完成判定，抽象未披露损失函数、具体超参和失败模式，跨场景覆盖与预测可靠性仍是主要约束。
