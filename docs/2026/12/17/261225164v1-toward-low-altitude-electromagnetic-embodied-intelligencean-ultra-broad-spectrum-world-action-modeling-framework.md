# Toward Low-Altitude Electromagnetic Embodied Intelligence:An Ultra-Broad-Spectrum World Action Modeling Framework

- 区域：精读区
- 排名：9
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Baolin Chong, Fuhui Zhou, Qihui Wu, Guojun Cao
- 机构：Nanjing University of Aeronautics and Astronautics
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25164v1) · [PDF](https://arxiv.org/pdf/2612.25164v1)

## TLDR
This paper proposes an ultra-broad-spectrum world action modeling (UBS-WAM) framework for low-altitude electromagnetic embodied intelligence that unifies persistent cross-spectrum world cognition, action-conditioned future prediction, and task-driven multi-UAV action generation in a closed loop, improving robustness under electromagnetic observation degradation.

## Abstract
Emerging low-altitude demands are driving networks from connectivity infrastructure toward task-oriented embodied intelligent systems. As heterogeneous electromagnetic capabilities converge on unmanned aerial vehicle (UAV) platforms, the coordinated use of ultra-broad-spectrum (UBS) information provides new opportunities for robust environmental cognition and task-oriented action. However, heterogeneous observations, dynamic observability, and task requirements remain insufficiently connected within a unified predictive process. To address this issue, we propose a UBS world action modeling (WAM) framework for low-altitude electromagnetic embodied intelligence. The framework maintains a persistent cross-spectrum world state from heterogeneous electromagnetic observations, predicts how candidate electromagnetic and spatial actions affect future environments and observations, and generates task-driven multi-UAV actions through a unified prediction-action closed loop. The case study shows that UBS complementarity improves task robustness under individual observation degradation, while UBS-WAM further outperforms current-state-driven and analytical predictive planning methods under combined degradation, demonstrating the value of unifying cross-spectrum world cognition, future prediction, and embodied action formation.


## 精读解读（中文）
### 一、研究动机
低空网络正从连接基础设施转向任务导向的具身智能系统，无人机平台汇聚的异构电磁能力使超宽带谱协同成为可能，但异构观测、动态可观测性与任务需求尚未在统一预测过程中有效连接。论文旨在构建一种能够持续维护跨谱世界认知、预测候选动作对未来环境和观测的影响，并生成任务驱动多无人机动作的框架。

### 二、技术方案（Method）
论文提出UBS-WAM框架，包含世界建模与动作建模两个分支。世界建模先将RF、毫米波雷达、光学观测及无人机平台状态进行时间同步、空间映射和实体关联，形成由动态实体、空间场和认知不确定性组成的持久跨谱世界状态，再对候选电磁与空间动作进行有限时域推演，预测未来环境状态、跨谱可观测性及预测置信度。动作建模将任务目标、约束和信息需求结构化为任务要求，从可复用动作单元组合生成包含电磁工作模式、空间移动和多无人机角色分配的候选动作序列，并依据任务贡献、预测置信度和可执行性进行滚动时域选择；动作执行后新观测回写世界状态并触发下一轮预测-动作闭环。

### 三、结果（Result）
在城市低空数字孪生案例中，256 m×256 m×60 m场景包含3架协作无人机、地面通信节点和1个移动未知目标，任务由区域巡逻与通信保障切换为目标发现、确认和持续三维跟踪；每回合60 s、每2 s更新策略。结果表明UBS互补性在单模态观测退化下提升任务鲁棒性，而UBS-WAM在组合退化下进一步优于当前状态驱动和解析预测规划方法：组合严重退化时任务成功率分别为67.67%、36.00%和55.00%，连续准确跟踪率分别为83.55%、75.73%和79.95%；洁净条件下UBS-WAM任务成功率为99.67%、跟踪率为98.81%。

### 四、结论（Conclusion）
案例研究说明，将跨谱世界认知、未来预测和具身动作生成统一到闭环预测过程中，可在异构电磁观测退化时提升任务成功率和连续跟踪能力，为低空电磁具身智能提供可行框架。论文进一步指出可扩展电磁能力集成、长时域世界动作建模和可规模化多无人机协同是后续发展方向，尚需更多场景与真实系统验证。

### 五、方法论与关键技术细节
关键实现点包括：以OSM建筑布局生成城市数字孪生和Radio Map；UBS观测覆盖RF、雷达、光学及平台运动/工作状态；世界状态显式建模动态实体、空间场和认知不确定性；动作空间联合电磁模式、空间位置和多无人机协同；通过预测置信度和预测-观测差异修正后续推演，并采用滚动时域闭环执行。对比方法包括RF/雷达/视觉单模态反应式、UBS反应式和UBS解析规划器，评价指标为任务成功率和连续准确跟踪率。论文预览未给出具体网络结构、损失函数、训练超参数和计算复杂度，且案例为单一仿真场景，结论外推需谨慎。
