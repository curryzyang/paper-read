# An Interactive Self-driving Laboratory for Robot Component Discovery: Fingertip Design as a Case Study

- 区域：精读区
- 排名：10
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Johannes Ringwald, Sami Haddadin
- 机构：Mohamed bin Zayed University of Artificial Intelligence, Technical University Munich
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45486v1) · [PDF](https://arxiv.org/pdf/2612.45486v1)

## TLDR
The paper introduces CRDS, an interactive human–AI self-driving-laboratory paradigm that uses exogenous artificial physical evolution with real-world synthesis and task-grounded fitness feedback, demonstrated via REACTOR to automate discovery of robot fingertips for contact-rich deformable manipulation while bypassing sim-to-real limitations and suggesting ~150× design acceleration.

## Abstract
Robot deployment in contact-rich real-world tasks remains constrained by a slow, error-prone, and sim-to-real gap-plagued hardware design process. To address this challenge, we introduce Cooperative Robot Discovery and Synthesis (CRDS) as an interactive expert-centered paradigm for robot and engineering embodiment discovery, combining human expertise with AI design assistance and experiment outcome-based feedback for exogenous physical evolutionary optimization. CRDS extends the self-driving laboratory paradigm from automated scientific experimentation to expert-centered engineering embodiment discovery, merging continuous human creative guidance with computational scalability, while tunneling the sim-to-real gap through task-grounded real-world synthesis and fitness feedback, leveraging the concept of Artificial Physical Evolution (APE). As an instantiation of CRDS, we introduce REACTOR, to our knowledge, the first domain-specific self-driving engineering laboratory that realizes exogenous APE as its operational principle to automate physical synthesis, testing, and evolutionary optimization of robot fingertips for deformable object manipulation, within human-guided APE cycles. Within REACTOR, exogenous APE discovers novel fingertips that enable a robot arm to accurately press unknown spring-loaded buttons with 3 mm travel depth. The resulting designs allow for firm one-arm or bimanual pulling of unknown materials, including strings with up to 50 N and six of the seven tested fabrics with up to 52 N, without observed slipping or material damage. Adopting CRDS points to a shift in how robot design and synthesis can be performed at scale. A complementary modeling analysis suggests a design and synthesis acceleration potential of approximately 150x for a CRDS system with 10 AI design assistants operating at 10x human design speed.


## 精读解读（中文）
### 一、研究动机
机器人部署在接触丰富真实任务中仍受慢、易错且存在仿真到现实差距的硬件设计流程制约，尤其灵巧操作中的物理 embodiment 成为瓶颈。现有仿真优化、生成式设计、人机交互工具和真实进化实验多为碎片化概念验证，缺少将人类专家、AI设计辅助与真实实验闭环反馈统一起来的系统级方法。

### 二、技术方案（Method）
论文提出以专家为中心的交互式自驱动实验室范式 CRDS，将人类创造力与AI设计辅助、基于实验结果的 exogenous 物理进化优化结合，并以 REACTOR 作为机器人指尖发现的领域级自驱动工程实验室实现。REACTOR 在人类指定的设计模板与任务目标下，由进化优化生成候选指尖 x_D(k)，ProtoBot 拾取指基并由3D打印单元将指尖打印到指基上，随后转入指匣，由 GuineaBot 通过定制 QFE 装载并在测试站执行可变形物体抓取/操作与任务适应度测试，测得的 p(k) 反馈给进化算法以生成下一设计。

### 三、结果（Result）
REACTOR 通过外源人工物理进化发现的新型指尖可使机械臂准确按压未知弹簧加载按钮，行程深度为3 mm；所得设计可稳定完成未知材料的单臂或双臂拉拽，包括承受最高50 N的线绳，以及7种测试织物中的6种在最高52 N下未观察到滑脱或材料损伤。互补建模分析进一步估计，在10个以10倍人类设计速度运行的AI设计助手配置下，CRDS 的设计与合成加速潜力约为150倍。

### 四、结论（Conclusion）
CRDS 将自驱动实验室范式从自动化科学实验扩展到专家中心的工程 embodiment 发现，通过任务锚定的真实世界合成与适应度反馈绕开仿真到现实差距。REACTOR 的指尖案例验证了外源人工物理进化在接触丰富、可变形物体操作设计中的可行性，并表明机器人组件设计可转向可扩展的人机协同闭环发现流程，但系统级推广仍主要是路径性论证。

### 五、方法论与关键技术细节
关键实现是外源适应度直接来自真实任务实验而非仿真，闭环包含自动合成、自动装载、自动测试与进化更新；当前计算设计辅助采用进化优化而非通用AI设计模型，且依赖人类给定设计模板与目标。验证任务包括3 mm按钮按压、最高50 N线绳与最高52 N织物拉拽，结果报告未观察到滑脱或材料损伤；局限在于需要物理实验室硬件和专家参与，150倍加速来自互补建模分析而非大规模实测，向完整机器人系统级设计推广仍需进一步验证。
