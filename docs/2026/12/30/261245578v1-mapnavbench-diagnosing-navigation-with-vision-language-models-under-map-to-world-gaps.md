# MapNavBench: Diagnosing Navigation with Vision-Language Models under Map-to-World Gaps

- 区域：精读区
- 排名：9
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Muxin Zhou, Lechen Zhang, Dezhen Song
- 机构：Mohamed bin Zayed University of Artificial Intelligence (MBZUAI)
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45578v1) · [PDF](https://arxiv.org/pdf/2612.45578v1)

## TLDR
MapNavBench is a benchmark for diagnosing tool-calling VLM navigation under map-to-world gaps, showing success drops from 90% to 52% as maps become more abstract but recovers to 98% when the agent is given its position, indicating that grounding rather than navigation is the primary bottleneck.

## Abstract
Can a robot navigate Disneyland with only a visitor map, or locate victims after an earthquake using a map from before? Maps made for people, such as visitor maps, floor plans and hand-drawn sketches, could let a robot reach a named destination without first scanning the place. A vision-language model (VLM) that calls tools can steer such a robot, but the map is never the world: it is simplified, out of scale, or out of date. We present MapNavBench, a benchmark that makes this map-to-world gap measurable. We formalize the gap as two ladders: a Map Ladder M1-M5, from a to-scale top view down to a sketch of landmarks and their links, and a World Ladder W1-W5, in which one fixed map meets the same building at successive stages of its construction. We construct 75 ladder maps, 68 worlds and nine robot embodiments to cover diverse terrain and application tasks. We propose an agentic harness using the Model Context Protocol (MCP) to give every model the same atomic tools for looking and moving. Across 1,120 episodes, the success rate (SR) falls from 90% on M1 to 52% on M5; once told its position on the map, SR on M5 returns to 98%, indicating that frontier models lack grounding rather than navigation itself, and stale maps cause backtracking detours even when localized. Code, data and run records: https://muxin-zhou.github.io/MapNavBench


## 精读解读（中文）
### 一、研究动机
人类可读的地图（游客图、平面图、手绘草图）能让机器人无需预先扫描就前往指定目的地，但地图从不等于真实世界：它可能简化、失比例或过期。现有VLN和地图引导研究多依赖单一地图类型、已知初始位姿或口头路线，难以区分“地图漏了信息”“机器人没把视角与地图对上”和“世界已经改变”三类失败。本文因此提出可度量的 map-to-world gap 诊断基准，检验地图抽象与世界变化下地图效用由什么决定。

### 二、技术方案（Method）
MapNavBench 将地图到世界的偏差形式化为两条正交阶梯：地图阶梯 M1–M5 固定世界，从等比例俯视图逐级省略外观、尺度、通道和地点信息，降到只保留地标及其连接的手绘草图；世界阶梯 W1–W5 固定建图时的平面图，让同一建筑经历从主体结构到精装修的五个施工阶段。数据在 NVIDIA Isaac Sim 5.1 中构建，包含15个街景/住宅场景的75张阶梯地图、68个世界、9种机器人实体，以及每个实体可通行区域的真值way graph；每张地图同时提供渲染图像和匹配的文本图。任务要求机器人在无初始位姿条件下，仅凭地图与相机视图到达地图上唯一标记的目标。所有模型通过同一 MCP 服务器获得 observe（返回相机视图或地图）和 step（移动）两个原子工具，并在1120个回合上评估 Claude Opus 5.5 与 GPT-6 Astra，另设直接告诉机器人在图上位置的位姿干预。

### 三、结果（Result）
在1120个回合中，无位姿时成功率SR从M1的90%降到M5的52%，说明地图越抽象、越缺少可对应内容，性能越差；一旦告知机器人在图上的位置，M5的SR回升到98%，几乎消除了抽象带来的损失。过期地图即使已经定位，也会引发回溯与绕路，表明世界变化会独立造成代价。结果可复现地表明：前沿VLM的主要瓶颈是把相机视图与地图对应的grounding，而不是导航、读图或路径规划本身。

### 四、结论（Conclusion）
人类可读地图在抽象和过期条件下仍能为具身导航提供有效引导，但其效用主要受限于VLM的地图—视角grounding能力；提供位姿可恢复绝大多数损失。MapNavBench通过地图阶梯与世界阶梯把“地图抽象”和“物理世界变化”解耦，使研究者能够区分漏路、未识别通道和通道已不存在等失败来源。因此结论是：前沿模型的瓶颈在grounding而非导航本身，而陈旧地图还需要地图更新或更强的鲁棒定位。

### 五、方法论与关键技术细节
偏差等级定义为 λ(M,W)=1+max(Ω∪{0})，Ω包含外观、度量尺度、通道/连接、地点四个有序维度，且“有效但省略”与“与真实世界矛盾”分开记录；任务假设单次行程环境静态、目标唯一标记且在参考世界中可达。数据包含75张阶梯地图、68个世界、9种机器人实体，地图以图像加文本图表示，真值由 Isaac Sim 5.1 中的可通行way graph给出；统一MCP接口只有observe/step两个原子工具，评估两个前沿VLM共1120回合，并以位姿干预作为诊断对照。局限性包括单回合静态假设、以2D地图和way graph为主、模拟环境与有限模型数量，尚未覆盖连续动态障碍和真实机器人部署。
