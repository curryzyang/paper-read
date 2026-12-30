# Agentic Interactive Real-to-Sim for Robotic Manipulation

- 区域：精读区
- 排名：8
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Jiaxin Yang, Zofie Christian, Pranay Thangeda, Wanxin Jin, Yifan Zhu
- 机构：University of Illinois Urbana-Champaign, University of Illinois Chicago, Arizona State University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45572v1) · [PDF](https://arxiv.org/pdf/2612.45572v1)

## TLDR
This paper introduces Sim2SimBench and evaluates whether frontier AI agents can actively control a robot manipulator to gather information and build a faithful simulated twin, finding that agents improve geometry, mass, and appearance estimates through interaction but still struggle with friction, contact forces, and predicting motion under unseen actions.

## Abstract
Images and video alone often fail to provide enough information to be able to faithfully recover a scene in its entirety, as occlusions hide geometry, and physical parameters such as mass and friction cannot be identified without interaction. Traditional active-perception methods select informative actions by maximizing expected information gain, which is intractable for the high-dimensional parameters of a full simulation. In this work, we examine whether frontier AI agents, drawing on common-sense knowledge and 3D understanding, can instead plan and execute their own information-gathering interactions by controlling a robot manipulator and building a faithful simulated twin of the scene. We evaluate agents on both a dynamic sim-to-sim benchmark, Sim2SimBench, which generates fresh source worlds with hidden ground truth, and real-to-sim experiments on physical tabletop scenes using the same API. The scenes are created with intentional challenges to test the capabilities of frontier agents, with visual occlusions, complex textures and lighting, and diverse objects and physical parameters. Preliminary results suggest that while agents can substantially improve their estimates of geometry, mass, and appearance through interactions, they still struggle with friction, contact forces, and predicting motion under unseen actions.


## 精读解读（中文）
### 一、研究动机
仅凭图像或视频无法完整恢复场景：遮挡会隐藏几何，质量、摩擦等物理参数必须通过交互才能辨识。传统主动感知通过最大化期望信息增益选择动作，但对完整仿真的高维参数不可行，因此论文检验前沿 AI 智能体能否依靠常识与三维理解，自行规划并执行信息采集交互，构建忠实的场景仿真孪生。

### 二、技术方案（Method）
智能体通过统一机器人 API 控制机械臂，读取校准 RGB-D 图像、100 Hz 机器人位姿、夹爪宽度和腕部力/力矩，并在每轮维护离散场景结构 h_t（物体实例、形状类别、光源、关节结构）和连续参数 θ_t（物理、形状、纹理、光照参数）；它选择交互动作并依据新观测更新场景模型，直到在接触动作、自由移动、观测次数和总时长预算内提交冻结的仿真孪生及可离线回放的 runner。评估同时覆盖动态 sim-to-sim 基准 Sim2SimBench 和真实桌面 real-to-sim：前者由带密钥的公开生成器按需生成含遮挡、复杂材质、关节和隐藏物理参数的新场景，并按难度因子打分；后者使用 7 自由度桌面机械臂和单个固定相机，且两者采用相同 API、动作原语和相近预算。提交后，评估器在未见过的推动与抓取抬起动作、固定与持出视角上比较预测、外观和参数三类指标，并要求每个参数附带不确定性区间及 observed/inferred/assumed/unidentified 状态标签。

### 三、结果（Result）
在 5 个隐藏 sim-to-sim 场景（每场景 7–10 个物体，预算为 24 次接触、60 次自由移动、400 次观测、最多 6 次重置）中，交互显著改善了几何、质量、外观和部分留出动作预测：41 个物体中找回 39 个，Chamfer 距离中位数 2.6–5.5 mm，直接吊起称重的质量较准；外观 PSNR 提升到规范视角 18.2–24.0 dB，但 18 个光源中仅 7 个定位在 10 cm 内。相反，6 个通过推动拟合的摩擦系数误差达 30–83%，接触力和未见过动作的动力学仍差：留出动作位置误差中位数 7.0–20.2 mm，而重放智能体自身动作仅 2.3–5.0 mm，说明重放会高估保真度；最终孪生仍优于静态孪生（40.7–47.6 mm）并在 4/5 场景优于无交互基线，执行状态匹配率 76–96%。在 3 个真实桌面场景中，交互改善了外观和少数实测质量，但未能可靠预测留出运动：21 个物体仅称重 5 个，场景 1 的笔筒实际滑动 78–94 mm 而孪生仅 20–23 mm，腕力 35 N 对 0.4 N；场景 2 的罐子孪生滑动 41 mm 而真实为 30 mm，场景 3 则因接触点提前量建模不一致导致多处预测失败。

### 四、结论（Conclusion）
交互式智能体能够利用常识性探测明显改进几何、质量和外观估计，并优于无交互基线与静态孪生，但仍难以辨识摩擦与接触力，也难以泛化到未见动作，因而尚不能稳定构建可忠实施展操作的 real-to-sim 孪生。论文的主要贡献是提出防泄漏的动态 sim-to-sim 基准 Sim2SimBench，并给出 sim-to-sim 与真实桌面场景下对智能体探测策略、估计校准和失败模式的系统评估。

### 五、方法论与关键技术细节
关键设计包括不显式计算信息增益，而由智能体依据当前模型和交互历史选择动作；提示词要求渲染像素必须来自仿真、每个估计标明 observed/inferred/assumed 并给出假设理由、每次动作前记录信念与理由，且最终 runner 在任何真值发布前冻结。基准通过公开生成器加秘密密钥生成不可预知场景，排除互穿和不稳定场景，并用杂乱度、隐藏物理未知量、先验宽度、物体耦合、关节和隐藏状态六因子计算场景难度；真实场景的几何、摩擦和质心缺少易测真值，因此只评估秤测质量和卡尺/卷尺尺寸。实现上可用 Isaac Sim/PhysX、MuJoCo/MJX 或 Newton 做物理，用 Blender/Cycles 或 Isaac Sim RTX 渲染；主要限制是仿真器和渲染器保真度、真实实验无重置且预算有限、智能体有时完全不探测某些物体，以及自身动作重放不能代表未见动作下的泛化性能。
