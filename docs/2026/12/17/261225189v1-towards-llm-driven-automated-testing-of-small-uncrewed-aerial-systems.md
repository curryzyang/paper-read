# Towards LLM-Driven Automated Testing of small Uncrewed Aerial Systems

- 区域：精读区
- 排名：4
- 匹配度：5.1/10
- 来源：arxiv
- 作者：Ankit Agrawal, Bohan Zhang, Michael Vierhauser, Michael Prokop, Lucas Griesser
- 机构：Saint Louis University, University of Innsbruck, Northeastern Illinois University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25189v1) · [PDF](https://arxiv.org/pdf/2612.25189v1)

## TLDR
This paper interviews drone practitioners to identify key gaps in simulation-based validation—weak requirement-to-evidence traceability, fidelity limitations, and fragmented automation—and proposes a practitioner-informed architecture using specialized LLM agents, BDD specifications, and a shared knowledge base to coordinate traceable, automated testing of small uncrewed aerial systems.

## Abstract
Autonomous small Uncrewed Aerial Systems (sUAS), or drones, are increasingly driven by complex AI components and deployed in safety-critical missions. Their behavior emerges from interactions among mission logic, flight controllers, onboard autonomy, vehicle configuration, and uncertain environments, making conventional validation, including simulation testing, difficult to apply systematically. To understand these challenges in practice, we conducted 14 online and 8 in-person semi-structured interviews with drone practitioners from academia and industry. The study identified three recurring gaps: weak traceability between requirements and test evidence, limitations in representing realistic operating conditions, and fragmented automation across the testing workflow. Based on these findings, we frame simulation-based validation as a Software Engineering workflow rather than an isolated testing activity. Our primary contribution is a practitioner-informed architectural vision that combines specialized LLM agents, BDD-based specifications, and a shared organizational knowledge base to coordinate scenario generation, simulation execution, result interpretation, and traceability management. Early prototypes demonstrate the feasibility of selected scenario-generation and analytics capabilities, providing initial support for this architectural vision. Although this vision may apply to other safety-critical autonomous systems, its generalization beyond drones remains a direction for future research.


## 精读解读（中文）
### 一、研究动机
小型无人机日益由复杂AI组件驱动并用于安全关键任务，其行为由任务逻辑、飞控、机载自主、车辆配置与不确定环境交互涌现，传统验证和仿真测试难以系统化。作者通过访谈发现需求与测试证据追溯弱、真实运行条件表征受限、测试流程自动化碎片化三大缺口，因此主张将仿真验证视为软件工程工作流而非孤立测试活动。

### 二、技术方案（Method）
研究先对22名学术界与产业界无人机从业者开展14场线上和8场线下半结构化访谈，采用归纳式主题分析并达成共识。在此基础上提出由专用LLM智能体、BDD规范与共享组织知识库组成的架构：知识库连接需求、危害分析、事件报告、仿真资产、日志、场景和验证报告并建立显式证据链；场景生成智能体检索需求、危害、法规和历史失败，生成Given/When/Then BDD场景并转为仿真器可用工件，场景验证智能体检查一致性并反馈，人工审阅后由仿真配置智能体调用PX4 SITL/Gazebo或AirSim等工具链执行，数据分析智能体通过MCP连接日志处理、指标提取、异常检测与历史案例比对工具生成可追溯证据。

### 三、结果（Result）
访谈归纳出三类反复出现的缺口：需求与验证证据之间追溯性弱、仿真保真度限制导致部分条件性需求无法可信验证、以及场景生成、执行、遥测分析和报告之间自动化碎片化而非完全缺失。作者强调大量仿真运行本身不足，保真度应被视为需求问题，自动化重点在于整合而非单点工具。早期原型展示了场景生成与基于工具/检索的数据分析能力可行，但未给出大规模定量基准。

### 四、结论（Conclusion）
论文提出并初步验证了以组织知识基础设施为支撑、LLM智能体协调场景生成、仿真执行、结果解释与追溯管理的人机协同验证愿景，认为其可缓解C1-C3三类缺口。该愿景可能扩展到其他安全关键自主系统，但超越无人机的泛化仍需未来研究。

### 五、方法论与关键技术细节
访谈共22人、约40分钟、线上线下同核心问题并追问，两名研究者归纳主题；BDD作为人类可读且下游可执行的中间表示；知识基础设施建议采用文档库、向量数据库与知识图谱混合架构，并用元数据/本体标准化车辆、环境、故障模式、指标和法规约束；智能体通过RAG和MCP调用工具，支持不同仿真工具链并自动配置运行时监控；局限性包括仅早期原型覆盖部分场景生成与分析能力、缺乏大规模评估、仿真到外场保真度差距及跨领域泛化未验证，且场景批准、环境选择和证据评估仍保留人工反馈。
