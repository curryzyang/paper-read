# Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA

- 区域：精读区
- 排名：6
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Olivier Sagit
- 机构：Independent researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49238v1) · [PDF](https://arxiv.org/pdf/2612.49238v1)

## TLDR
The paper introduces OS-JEPA, a modular MiniGrid agent trained only in empty rooms whose frozen learned reflexes and episodic subgoal graph—paired with a compact JEPA encoder but never querying the forward predictor during control—achieve strong zero-shot transfer, showing that accurate latent prediction and effective control are distinct capabilities.

## Abstract
Can compact latent prediction, learned motor reflexes and episodic planning be decoupled without sacrificing zero-shot transfer? We study this question with OS-JEPA, a modular agent trained in MiniGrid exclusively in empty rooms, with no demonstrations, no hand-coded navigation rules and no test-time weight updates, and find that its reference controller never needs the predictor at control time. A reward-free world model pairs a patch encoder with a gated local predictor (60,680 weights on RGB images). A simplified anticipatory classifier system (ACS2-ego) learns 27 to 35 readable egocentric rules by trial and error in a small empty room, then freezes them. An episodic graph assigns adjacent subgoals to these frozen reflexes and triggers a generic interaction primitive without object labels. On five fresh seeds, evaluated with success criteria fixed in advance, the agent solves 100% of test episodes on all eight non-FourRooms tasks and reaches 64.0% (symbolic) and 66.8% (RGB) on FourRooms, whereas a PPO baseline and a frozen LeJEPA (SIGReg) + PPO baseline trained on the same empty room remain at 0.0% on all DoorKey and Unlock tasks. The only active neural module is the 7,760-weight RGB encoder. Ablations show that a one-step predictor prior degrades control, whereas a softly localised egocentric state removes classifier fragility. Accurate latent prediction and effective control are therefore distinct properties: on safe worlds without costly contact, frozen reflexes and episodic memory suffice, and prediction should matter in risky worlds or imagined rollouts. Full-grid observations, grid-specific engineering and non-matched baseline budgets define the scope of these results.


## 精读解读（中文）
### 一、研究动机
论文追问紧凑潜在预测、习得运动反射与情节规划能否解耦且不牺牲零样本迁移，并指出精确的潜在预测与可靠控制是两种不同能力。作者在完全可观测的 MiniGrid 中仅用空房间训练、无示范、无手写导航规则且测试时不更新权重，检验参考控制器是否需要预测器。

### 二、技术方案（Method）
OS-JEPA 采用模块化流程：先在 Empty-8×8 的无奖励随机游走数据上，以逆动力学训练分块编码器（符号输入 1,232 权重，RGB 输入 7,760 权重），冻结编码器后用五步开环 rollout 训练带门控残差更新的局部预测器（符号 75,168 权重，RGB 60,680 权重）。System 1 为简化 ACS2-ego，在 Empty-Random-5×5 中通过试错学习相邻子目标到导航动作的可读规则（27–35 条），输入为相对朝向的软定位自我状态编码，训练后全部冻结。System 2 每回合从潜在网格重建情节图，用 BFS 选择可达显著目标或前沿单元的相邻子目标交给 System 1，并对受阻显著单元触发不含对象标签的通用交互原语（先 pickup 后 toggle）；控制时仅编码器作为神经网络运行，预测器不被调用。

### 三、结果（Result）
在五个全新训练种子上按预先固定的成功标准评估，智能体在八个非 FourRooms 任务上均达到 100% 成功率，在 FourRooms 上符号输入为 64.0%、RGB 为 66.8%；相同空房间训练的 PPO 基线和冻结 LeJEPA（SIGReg）+PPO 基线在所有 DoorKey 与 Unlock 任务上均为 0.0%。消融显示，将预测器的一步障碍先验加入控制会拉长路径并降低 FourRooms 成功率，而把硬性异中心位姿改为软定位自我中心状态可消除 RGB 输入下的分类器脆弱性。

### 四、结论（Conclusion）
结果说明，在无高代价接触的安全世界中，冻结反射与情节记忆足以实现零样本分层控制，预测器并非控制所必需；作者据此认为准确潜在预测与有效控制应被区分为不同性质，预测更可能在风险世界或想象 rollout 中发挥作用。该结论的适用范围受全网格观测、网格特定工程以及未匹配的基线预算限制。

### 五、方法论与关键技术细节
关键实现包括：观测为完整俯视网格，RGB 使用 tile_size=8 且关闭高亮；编码器按单元独立处理以支持任意网格尺寸；符号编码器用 VICReg 方差与协方差项辅助正则，RGB 编码器用运动加权池化和局部像素到潜在等距损失；预测器采用门控残差使静态单元倾向保持；System 1 在 600 回合、每回合至多 30 步、探索率 0.2 下训练，内在奖励为完成奖励减步数惩罚加曼哈顿距离改善项，并通过 16 邻域状态校验；潜在感知通过自校准朝向原型和基于稀有度的显著度筛选目标；System 2 以前沿评分选择未访问单元，失败前向移动直接标记阻挡，交互后潜在变化超过 0.1 才重新开放单元。局限性包括预测器不参与参考控制、未解决有效秩仅 1.2–1.8/16 的维度坍缩、交互原语和图启发式仍含领域工程，以及基线训练预算未与所提方法匹配。
