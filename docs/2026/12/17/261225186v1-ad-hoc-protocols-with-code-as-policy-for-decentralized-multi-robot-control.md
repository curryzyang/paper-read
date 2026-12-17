# Ad hoc Protocols with Code-as-Policy for Decentralized Multi-Robot Control

- 区域：精读区
- 排名：8
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Maksymilian Wolski, Eduardo Sebastián, Ajay Shankar, Amanda Prorok
- 机构：University of Cambridge
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25186v1) · [PDF](https://arxiv.org/pdf/2612.25186v1)

## TLDR
The paper introduces Protocols with Code-as-Policy (P-CaP), a decentralized framework in which robots use LLMs to negotiate task-specific communication protocols in natural language and then implement them as code inside their control loops, enabling faster, safer ad hoc multi-robot coordination under partial observability and asynchronous deployment.

## Abstract
Robots deployed in the wild will often need to collaborate with robots they have never encountered before. Successful coordination may require going beyond high-level planning to establishing coupled low-level control to overcome partial observability, information asymmetry, or heterogeneity, all while staying safe and robust to asynchronous and dynamic deployment conditions. To address this, we present Protocols with Code-as-Policy (P-CaP). P-CaP enables robots to develop and deploy ad hoc communication protocols according to task demands, achieving coordinated control while remaining fully decentralized. Each robot relies on an LLM that first negotiates the message schema and content with its peers in natural language. Then, each robot implements its side of the agreed protocol directly in its control code. Once deployed, policies and protocols run inside each individual robot's control loop, decoupled from the LLM, which keeps reasoning, renegotiating, and redeploying code as the task unfolds. We evaluate P-CaP on four asynchronous coordination tasks that involve private information and complementary sensing under partial observability. P-CaP matches or outperforms language-only and communication-free baselines on every task, solves time-critical situations, completes tasks faster than language-only coordination, and exhibits good performance when teams mix robots driven by different LLMs. Website --- https://www.proroklab.org/protocols-with-cap/


## 精读解读（中文）
### 一、研究动机
野外部署的机器人常需与从未见过的机器人协作，仅靠高层规划不足以建立耦合的低层控制来克服部分可观测、信息不对称与异构性，同时还要应对异步和动态部署并保证安全稳健。现有基于自然语言的多机器人协调多依赖少数非时敏通信轮次，而LLM高推理延迟难以直接驱动实时控制回路，因此需要让机器人在部署现场自主形成并持续更新临时通信协议。

### 二、技术方案（Method）
P-CaP是完全去中心化的框架，每个机器人先用自己的LLM与同伴以自然语言协商消息模式与内容，即协议中的消息模式M和发送规则C，再把协商结果直接实现为控制代码中的发送与接收逻辑。系统并行运行两个回路：低频推理回路中，Prompt Assembly把本地观测JSON、同伴LLM自然语言消息、命令输出、文件内容、记忆以及Policy Worker状态和错误汇总为提示，LLM输出带类型块并由Action Parser分派到对等通道、记忆、终端、文件系统或Policy Worker；机器人文件系统预置技能库和单一可部署脚本policy.py，LLM可创建、编辑、读取或移除文件、运行长任务、追加记忆、向同伴发消息并请求部署当前策略。高频控制回路由Policy Worker异步执行已部署的policy.py，按控制频率读取本地观测和同伴策略发来的结构化协议消息，输出动作并发送协议消息，同时把日志与错误反馈给推理回路；LLM全程在线，可在任务推进中重新协商并热替换策略。

### 三、结果（Result）
作者在四个涉及私有信息和互补感知、且处于部分可观测条件下的异步协调任务上评估P-CaP，并在四种LLM骨干、跨模型混用、两个基线以及仿真和真实实验中比较。结果显示P-CaP在每个任务上匹配或优于仅语言协调与无通信基线，能够处理时间关键情形，任务完成速度快于仅语言协调，并且在由不同LLM驱动的机器人混编团队中仍保持良好性能。

### 四、结论（Conclusion）
P-CaP表明，让机器人在线协商临时通信协议，并用Code-as-Policy把协议实现进各自控制回路，可以在完全去中心化条件下实现面向低层控制的协调，同时把慢速语言推理与高频实时执行解耦。该范式适用于部署现场临时相遇、异构且事先未共同设计的机器人团队，为开放环境中的多机器人协作提供了可动态更新协议与策略的途径。

### 五、方法论与关键技术细节
关键设计是只假设机器人共享自然语言和代码生成能力，并已知任务描述、自身观测与动作空间、协议概念及预置技能库；技能库提供导航、避障、部分可观测信念维护、消息解析和基础环境反应，Policy Worker还可封装ROS等无需LLM编辑的环境库。协议由消息模式与发送规则组成，必须在收发双方一致解释，发送规则决定何时发消息或发送空消息；部署后的策略和协议在控制回路中运行，与LLM推理解耦，LLM查询延迟λ通常远大于控制周期，而对等通信时延被假定可忽略。评估以任务成功谓词同时编码完成度与安全性，并记录成功回合完成时间，初始条件和事件时序随机化，比较对象包括仅语言协调与无通信基线，并测试四种LLM骨干及跨模型混用。局限性在于依赖共享语言与可生成代码，假定对等通信几乎无延迟，预置技能库和先验知识会影响可执行能力，且实际性能仍受LLM能力、部署失败诊断和任务复杂度影响。
