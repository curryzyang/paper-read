# LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps

- 区域：精读区
- 排名：8
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Michal Lewkowicz, Aryan Naveen, Nick Walker, Nicholas Roy, Andreea Bobu
- 机构：Massachusetts Institute of Technology
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04646v1) · [PDF](https://arxiv.org/pdf/2612.04646v1)

## TLDR
LangSteer decouples language understanding from motion generation by using a vision-language model to convert instructions into 3D value maps whose gradients steer a frozen generative robot policy at inference time, improving robustness to language variation without retraining.

## Abstract
A robot helping a person in unstructured environments must adapt the same skill to many situations to align with the person's directed preference. Natural language is an intuitive interface for this kind of guidance, yet the dominant approach to language-conditioned manipulation fuses semantic interpretation with motion generation into a single learned model. Such a model must cover a combinatorial space of scene constraints and phrasings, and adapting to new situations or wordings typically requires retraining or fine-tuning the policy. Our key insight is that semantic task specification and low-level motion generation should be decoupled, so that resolving an instruction against the scene happens outside the policy and does not compromise action generation. We introduce LangSteer, an inference-time steering framework that uses a vision-language model to convert each instruction into a set of value maps over the 3D scene, and injects gradients of those maps into the policy's denoising loop. On CALVIN, across both $π_{0.5}$ and 3DDA, LangSteer stays within at most 3.1 percentage points of its unperturbed success rate under four systematic instruction perturbations, while the language-conditioned baseline loses up to 50.4 points and falls as low as 16.3% on the hardest axis. Additional experiments demonstrate LangSteer's ability to satisfy scene-grounded spatial and rotational preferences in simulation and on real hardware. Code is available at https://github.com/MIT-CLEAR-Lab/LangSteer.


## 精读解读（中文）
### 一、研究动机
语言条件操作策略通常把语义理解与动作生成耦合在同一个模型中，导致面对新场景约束、改写或省略信息时需要重训练或微调，且难以区分是理解失败还是执行失败。作者认为语义任务指定与底层运动生成应解耦，让指令在策略外部与场景对齐，同时保留预训练生成策略的接触丰富运动能力。

### 二、技术方案（Method）
LangSteer在推理时用一个VLM composer读取原始指令、场景RGB快照和带语义类别的3D边界框，生成短程序构造三类引导：吸引区域affordance map、避让区域avoidance map和SO(3)目标朝向；位置代价为C_pos=1-归一化V_+ + λ_a归一化V_-，朝向代价用SLERP构造逐路点目标并以6D旋转残差度量。对扩散或流匹配策略，每个去噪步先用Tweedie公式从当前噪声轨迹预测干净轨迹，反归一化到世界坐标后评估代价，再将代价对预测轨迹的梯度通过分类器引导注入噪声或速度预测，并以η、s(i)和Tweedie雅可比因子调节；可选在早期去噪步关闭引导、在引导窗口内线性衰减，并用stage switcher按子任务切换值图。策略权重保持冻结，VLM composer还可将原指令蒸馏为仅保留技能和物体类别的短指令作为策略原生语言条件，以降低原始指令与场景引导的冲突。

### 三、结果（Result）
在CALVIN的34个任务上，对π_{0.5}和3DDA两种策略施加四类系统性指令扰动时，LangSteer相对无扰动成功率最多仅下降3.1个百分点；语言条件基线最多下降50.4个百分点，在最难扰动轴上低至16.3%。额外仿真和真实Franka硬件实验表明，该方法能根据场景满足空间与旋转偏好，并与基于关键点的引导表示进行比较。

### 四、结论（Conclusion）
LangSteer证明可将语言理解外置为稠密3D值图，并在不重训练、不修改基座策略权重的条件下于推理时把冻结生成策略引导到符合场景约束和用户偏好的执行模式。该解耦提升了语言变化下的鲁棒性，同时保留学习策略的底层操作能力，为语言引导操作提供了可检查、可动态更新的接口。

### 五、方法论与关键技术细节
关键实现包括：输入为RGB-D点云、机器人位姿、语言指令及检测到的3D框；VLM生成可执行程序以按物体框构造稠密值图，场景变化时重跑程序；位置和朝向代价加权为λ_a与λ_r，引导强度为η并用s(i)调度，3DDA中旋转梯度经独立旋转噪声头及其噪声调度雅可比注入；引导仅作用于预测干净轨迹，早期预测不可靠时可跳过。局限性在于依赖VLM常识先验、感知与3D框质量，指令蒸馏可能丢失有用条件，早期去噪预测误差和超参数选择会影响引导，且推理时需VLM调用、程序执行与梯度计算带来额外开销。
