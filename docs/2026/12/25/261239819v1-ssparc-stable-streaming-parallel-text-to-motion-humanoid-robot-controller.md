# SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller

- 区域：精读区
- 排名：9
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Jinyi Sun, Zuxing Lu, Yangsong Zhang, Han Zhou, Kangjie Ye, Ivan Laptev, Xingxing Zuo
- 机构：Zhejiang Chenjing Intelligent Technology Co., Ltd., Mohamed bin Zayed University of Artificial Intelligence
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39819v1) · [PDF](https://arxiv.org/pdf/2612.39819v1)

## TLDR
SSPARC is a unified framework that converts online multi-track natural-language timelines directly into physically executable whole-body humanoid motion using a robot-native streaming motion generator and a single unified whole-body policy that supports robust execution and autonomous fall recovery.

## Abstract
Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retargeting artifacts, while whole-body controllers often degrade on unfamiliar generated compositions and lack autonomous recovery from falls. We present Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller (SSPARC), a unified framework that translates online multi-track language timelines directly into physically executable whole-body humanoid motion. Our generator operates natively in humanoid motion space via a part-aware causal autoencoder and an interval-aware rectified-flow denoiser, refined with root-smoothness fine-tuning to suppress token-boundary discontinuities. To close the distribution gap between generated references and physical control, we augment the controller's motion library with streams from the frozen generator and train a single unified whole-body policy through a differentiable world model, integrating hidden-reference fall recovery with a fall-state curriculum. On HumanML3D-G1, our generator approaches ground-truth text alignment (R@3 of 0.866 vs. 0.876) and reduces FID by over $40\times$ relative to the strongest robot-native baseline (0.015 vs. 0.621). In physics simulation, SSPARC achieves 97.1% and 95.2% execution success on HumanML3D-G1 and BABEL-G1 with the lowest root-relative MPJPE (16.8 and 18.0 mm), and transfers zero-shot to a physical Unitree G1 for live streaming multi-track control, autonomous fall recovery, and motion resumption.


## 精读解读（中文）
### 一、研究动机
自然语言是人形机器人直观控制接口，但真实交互要求机器人能在运动中在线接收新指令，并同时协调不同身体部位的独立动作，即在线多轨时间线控制。现有生成器-跟踪器方案存在两大局限：运动学生成器难以直接在机器人空间联合支持流式与多轨组合且易产生重定向伪影，全身控制器又常在不熟悉的生成组合上退化并缺乏自主跌倒恢复能力。

### 二、技术方案（Method）
SSPARC将在线多轨语言时间线直接转换为物理可执行的全身人形运动：生成器在Unitree G1机器人运动空间中以部件感知因果自编码器压缩六个体段，并用区间感知整流流去噪器在滑动窗口内流式生成，随后通过根平滑微调抑制token边界不连续。生成器冻结后，其流式多轨输出与重定向动捕数据共同扩充控制器运动库，再用可微世界模型训练单一统一全身策略，并将隐藏参考跌倒恢复与跌倒状态课程融入同一策略，以平衡起身可靠性和爬行、躺卧等低姿态保真。部署时生成器以30 fps异步输出参考并保留约1.3 s前瞻缓冲，50 Hz控制器跟踪执行，实现新指令只更新未发射token的在线多轨控制。

### 三、结果（Result）
在HumanML3D-G1上，生成器文本对齐接近真值，R@3为0.866对0.876，并将FID相对最强机器人原生基线降低超过40倍，达到0.015对0.621。物理仿真中，SSPARC在HumanML3D-G1和BABEL-G1上的执行成功率分别为97.1%和95.2%，根相对MPJPE为最低的16.8 mm和18.0 mm。系统还零样本迁移到物理Unitree G1，完成实时流式多轨控制、自主跌倒恢复与运动恢复。

### 四、结论（Conclusion）
SSPARC表明，直接在机器人运动空间进行流式多轨生成，并用生成流增强统一全身控制器，可显著缩小生成参考与物理执行之间的分布差距。该框架在仿真中实现高成功率与低跟踪误差，并在真机上展示了在线多轨语言控制、跌倒后自主起身和继续执行时间线的可行性。

### 五、方法论与关键技术细节
关键实现采用30 fps、378维Unitree G1帧表示，其中根特征5维、身体特征373维，身体按运动链分为躯干、头、左右臂和左右腿六部分；每4帧组成7.5 Hz块，每部位压缩为8维latent，根保留20维，动作计划latent为16维，形成84维token。流式生成使用N个token的滑动窗口和逐token独立流时间，新到达指令只影响尚未发射的token，训练中包含每部位重建损失和根平滑微调。控制器以50 Hz运行，训练时使用L=32步可微世界模型想象rollout，并在track、rec和blend模式间切换，配合跌倒重置概率退火课程与隐藏参考恢复。局限是完整超参和规模化真机统计未在预览中给出，真机结果以零样本演示为主，且方法依赖冻结生成器与可微世界模型训练流程。
