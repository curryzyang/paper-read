# Vehicle-Dynamics-Aware Motion Planning for Pothole-Hazard Mitigation

- 区域：精读区
- 排名：1
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Xiang Wang, Scott Piersall, Zihang Zou, Liqiang Wang, Rongjie Yu
- 机构：Tongji University, Optixway AI, University of Central Florida
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.35065v1) · [PDF](https://arxiv.org/pdf/2611.35065v1)

## TLDR
This paper proposes a vehicle-dynamics-aware hierarchical reinforcement learning motion planning framework that jointly coordinates proactive in-lane lateral maneuvering and adaptive speed control—using tire–pothole impact mechanics, quarter-car vertical dynamics, and curriculum-based Soft Actor-Critic training—to mitigate pothole impacts while balancing structural safety, ride comfort, efficiency, and rear-end collision risk.

## Abstract
Potholes, recognized as the second most frequent pre-crash event, compromise traffic safety, vehicle structural integrity, and ride comfort. Existing countermeasures, primarily active suspension control and longitudinal speed regulation, struggle to mitigate structural impacts without increasing multi-vehicle conflict risks, particularly rear-end collisions. Leveraging extended preview information on pothole geometry and location through vehicle-to-everything (V2X) communication, this study proposes a vehicle-dynamics-aware motion planning framework incorporating proactive intra-lane lateral maneuvering to extend conventional mitigation strategies. The framework integrates microscopic tire-pothole impact mechanics, vertical quarter-car dynamics, and car-following behaviors within a unified closed-loop simulation environment. Curriculum learning is incorporated into the Soft Actor-Critic (SAC) algorithm to progressively increase task complexity, mitigating training instability caused by abrupt and sparse physical impact penalties. Comprehensive simulations across diverse pothole geometries, preview distances, speed ranges, and car-following interactions validate the framework. For geometrically avoidable hazards, the trained policy executes proactive lateral bypassing, achieving 95.8% impact-load compliance while reducing pothole-passage travel time by approximately 50%. Under unavoidable conditions, adaptive speed regulation achieves 46.7% impact-load compliance while reducing rear-end collisions from 13.3% to 1.7% compared with braking-heavy baselines. These results demonstrate the potential of integrating low-level physical dynamic constraints into motion planning frameworks to enhance localized hazard mitigation.


## 精读解读（中文）
### 一、研究动机
坑洞是第二常见的预碰撞事件，会威胁结构安全、乘坐舒适性和交通流安全。现有主动悬架控制和纵向速度调节难以在不增加多车冲突尤其是追尾风险的情况下有效降低结构冲击，并且较少利用车道内横向机动冗余。V2X提供的扩展预视信息使车辆能够提前获知坑洞几何与位置，从而支持兼顾横向绕行与纵向调速的主动缓解策略。

### 二、技术方案（Method）
提出车辆动力学感知的分层运动规划框架：输入为V2X预视的坑洞几何/位置、自车状态及跟车交互信息，统一闭环仿真环境集成微观轮胎-坑洞边缘冲击力学、2自由度四分之一车垂向动力学和跟车行为。高层Soft Actor-Critic智能体在预视到危险后输出单步战术动作，即目标速度与目标车道内横向偏移，底层执行层据此生成并执行可行轨迹，随后评估物理结果并终止回合。训练采用最大熵SAC并结合课程学习，逐步增加坑洞几何、预视距离、速度范围和跟车交互复杂度，以缓解稀疏冲击惩罚导致的训练不稳定。

### 三、结果（Result）
在几何上可避让的坑洞场景中，训练后策略执行主动横向绕行，达到95.8%的冲击载荷合规率，并将通过坑洞的行程时间缩短约50%。在不可避让条件下，自适应速度调节达到46.7%的冲击载荷合规率，同时将追尾碰撞率从13.3%降至1.7%，优于制动偏重的基线策略。

### 四、结论（Conclusion）
结果表明，将低层物理动力学约束嵌入运动规划框架，能够协同优化结构安全、乘坐舒适性、通行效率与交互安全，提升局部坑洞危险的缓解能力。该框架在多样坑洞几何、预视距离、速度范围和跟车交互的仿真中验证有效，展示了车辆动力学感知强化学习在坑洞风险处理中的潜力。

### 五、方法论与关键技术细节
关键实现包括：四分之一车模型含弹簧、非对称阻尼和限位块非线性，轮胎力由刚度/阻尼描述；轮胎-坑洞边缘冲击采用Hunt-Crossley型法向接触与Coulomb摩擦，并将峰值轮毂载荷作为结构安全指标。战术决策被建模为预视触发的回合式单步优化，SAC输出目标速度与横向偏移，课程学习用于克服稀疏冲击反馈和异构坑洞几何；主要局限是依赖V2X预视精度与距离、冲击/车辆模型参数校准，且验证限于闭环仿真而非实车。
