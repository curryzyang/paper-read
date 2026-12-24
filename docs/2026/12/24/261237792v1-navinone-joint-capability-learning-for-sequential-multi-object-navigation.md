# NavInOne: Joint Capability Learning for Sequential Multi-Object Navigation

- 区域：精读区
- 排名：9
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Jing Zuo, Hongcan Xiao, Wanqi Yin, Beichen Wen, Oscar Qian, Liang Pan, Lei Yang, Zhongang Cai, Yonggang Qi
- 机构：SenseTime Research, Nanyang Technological University, Beijing University of Posts and Telecommunications, ACE Robotics
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37792v1) · [PDF](https://arxiv.org/pdf/2612.37792v1)

## TLDR
NavInOne is an all-in-one multimodal navigation framework that jointly learns action selection, spatial understanding, goal organization, and completion assessment—supported by persistent spatial memory and visual stop verification—to improve full-episode success in long-horizon, sequential multi-object navigation, outperforming separately trained modular models and strong baselines on LHPR-VLN and MultiON 2.0.

## Abstract
Completing a sequence of object searches requires more than choosing the next movement: an agent must carry useful experience from one search to the next and decide whether each target has been reached. Learning these decisions separately can overlook their dependence on the same evolving observations and task context. We present NavInOne, an all-in-one agentic navigation framework built around joint supervision of action selection, spatial understanding, goal organization, and completion assessment. These capabilities share a single multimodal model, whose predictions guide subsequent searches through persistent spatial memory and a visual check before each proposed stop is accepted. A runtime harness maintains this memory and task state and executes the model's decisions. For training, we develop NavInOne-Spatial: 19,977 exploration trajectories spanning 212 spatially annotated indoor scenes, paired with five question-answer tasks that connect exploratory behavior with spatial and task-level judgments. On LHPR-VLN, joint training yields 11.40% full-episode success versus 4.39% for separately trained capability-specific models operating within the same harness, a 2.6$\times$ success rate. NavInOne outperforms the strongest evaluated LHPR-VLN baseline by 6.14% and MOPA by 7.81%-12.57% across four MultiON 2.0 settings. Experiments with larger models and additional training data also yield higher full-episode success. These findings highlight the potential of joint capability learning for long-horizon, multi-goal navigation. Code and data will be released.


## 精读解读（中文）
### 一、研究动机
顺序多目标导航不仅要求智能体选择下一步动作，还要求在连续多次搜索之间保留有用经验，并自行判断当前目标是否已到达；而完整指令只在回合开始时给出一次，执行过程中没有任何子目标成功与否的反馈。既有方法要么把动作选择与目标完成判定分开学习，要么由外部专门模型或技能库分别承担规划、建图和执行，忽略了这些决策其实共同依赖同一组持续变化的观测与任务上下文。本文因此追问：能否把获取证据、保留经验并据此行动的能力放在一起联合学习，从而提升整条目标序列的完成成功率。

### 二、技术方案（Method）
NavInOne 用单个多模态模型 π_θ 在统一对话接口和因果语言建模损失下联合学习五类问答任务：动作预测、子目标分解、语义区域识别、同区域判断与目标可见性判断。训练数据 NavInOne-Spatial 包含 212 个带空间标注的室内场景（126 个 HM3D 与 86 个 MP3D，均排除测试场景）和 19,977 条 DFS 引导的探索轨迹；标注流程先在楼层俯视图上人工标注区域实例与范围，再与导航网格关联，导出区域级拓扑图，然后根据该拓扑做深度优先探索，收集目标出现前的探索演示，并把多视角全景按区域实例配对，生成同区域判断的正负样本，由成功 STOP 前后的时间窗对可见性标签进行弱监督。训练时冻结视觉编码器，仅更新语言模型与多模态投影层，对 LHPR-VLN 与 MultiON 两类数据源按等有效采样权重、五类任务按各自采样率混合。推理时，运行时 harness 在回合初始化阶段让模型把整条指令分解成有序子目标序列；在每个动作块边界，模型先用当前三视图与历史画面识别语义区域，再把当前全景与该类别候选区域节点存储的全景比对，以区分同类别的不同房间实例，据此在持久记忆 M_t 中新增节点或匹配已有节点，并把跨区域转移记录为边；随后模型以当前子目标、当前观测、历史前视图和记忆文本为条件预测最多 5 步的动作块（前进、左转、右转或 STOP），由 harness 逐条执行；在真正执行 STOP 前，同一模型还要对最近至多 5 个时刻的三视图做目标可见性校验，若判定不可见则丢弃剩余动作缓冲并重新请求动作块，若确认可见才执行 STOP 并进入下一子目标，同时保留空间记忆。

### 三、结果（Result）
在 LHPR-VLN 上，联合训练取得 11.40% 的整回合成功率，而同一运行时 harness 下分别训练的能力专用模型只取得 4.39%，相当于约 2.6 倍提升，直接验证了联合训练中互补监督的贡献。NavInOne 在该基准上比所评估的最强基线高出 6.14%，在 MultiON 2.0 的四个设置下比 MOPA 高出 7.81% 至 12.57%。此外，模型规模扩大与训练数据增加时，整回合成功率持续上升，显示出方法具备扩展性。

### 四、结论（Conclusion）
结果表明，把动作选择、空间理解、目标组织和完成判定纳入同一多模态模型的联合监督，并配合持久空间记忆与 STOP 前的视觉复核，能够有效缓解长时程多目标搜索中因经验无法跨目标复用、以及过早或过晚切换子目标而造成的失败，说明联合能力学习是长时程多目标导航的一条有效路径。作者同时指出仍有明显改进空间，因为整回合绝对成功率还处在较低水平，代码与数据将开放。

### 五、方法论与关键技术细节
关键实现与约束：动作以长度 1 至 5 的动作块输出，STOP 无论成败都会结束当前子目标，动作预算耗尽也会结束回合，且执行过程中不提供子目标成功反馈或新指令；空间关联使用在 30 度间隔下采集的 12 视角全景，但不消耗导航动作；可见性校验使用最近至多 5 个时刻的三视图，被拒后丢弃剩余动作缓冲并重新规划。训练-推理存在一处不一致，训练时的记忆文本由轨迹标注构建，推理时的记忆由模型自身的区域判断累积而成。同区域判断的正样本取自同一区域实例的不同位置全景，负样本取自同一语义类别的不同实例，以区分同类但不同实例的房间，避免把重访误判为进入新的同类房间。可见性采用弱监督，仅把成功 STOP 附近的窗口标为正、较早窗口标为负并剔除中间过渡带；而且“最近画面中看到目标”并不等价于满足评测器的距离阈值，这是该复核机制的固有限制。评测使用 LHPR-VLN-114 子集，即从 205 个测试回合中剔除标注目标在真值终点不可见的回合后保留 114 个，每回合最多允许 2000 步，并与官方定义的 SR、ISR、CSR、CGT 指标对齐。
