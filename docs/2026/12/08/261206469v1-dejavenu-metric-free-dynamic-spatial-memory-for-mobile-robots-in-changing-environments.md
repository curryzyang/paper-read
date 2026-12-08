# DejaVenu: Metric-Free Dynamic Spatial Memory for Mobile Robots in Changing Environments

- 区域：精读区
- 排名：7
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Juexiao Zhang, Luca Macesanu, Yanheng Zhu, Mohammed K Imam, Yaxi Wang, Greta Perez-Haiek, Prem Sukhadwala, Xinhao Liu, Jing Zhang, Chen Feng
- 机构：New York University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06469v1) · [PDF](https://arxiv.org/pdf/2612.06469v1)

## TLDR
DejaVenu is a metric-free, RGB-only dynamic spatial memory that organizes visual observations into feature-space place cells with object visit histories, enabling efficient localized recall, update, and forgetting while outperforming geometric and topological memories in changing environments.

## Abstract
Long-term robot autonomy requires spatial memory that persists over time and adapts as the environment changes. Most robotic systems build this memory on dense 3D geometric maps, which are costly to keep semantically up-to-date and degrade as pose and depth errors accumulate over large scenes and long deployments. We argue that precise global geometry as spatial memory is no longer a prerequisite: with today's open-vocabulary perception, vision-language understanding, and learned navigation policies, a memory carefully organized in feature space can be an effective format of robot's spatial memory, and an even better one for long-term deployment in dynamic environments. We present DejaVenu, a metric-free dynamic spatial memory built solely from RGB observations. DejaVenu incrementally consolidates visual experiences into a set of semantic place cells that encode places and associated objects as compact visual-semantic representations. These cells form a graph-structured memory that supports efficient and localized recall, update, and forgetting without expensive global re-mapping or dense semantic-geometric integration. We also introduce DejaZoo, a real-world benchmark of 12 scenes traversed repeatedly with scripted object additions, removals, and relocations. On DejaZoo, DejaVenu outperforms eleven geometric and topological memories in change-aware object state estimation by 14.3 F1 points, with the best retrieval accuracy among RGB-only methods. It also matches memories built from ground-truth depth and pose on GOAT-Bench and, in real-world navigation, improves three navigation policies on two robots.


## 精读解读（中文）
### 一、研究动机
长期自主机器人在动态环境中需要持久、可检索且能随环境变化更新的空间记忆，而主流基于稠密3D几何地图的记忆依赖SLAM位姿与深度，长场景和长期部署中误差累积会污染语义并带来高昂的全局重映射成本。随着开放词汇感知、视觉语言理解和学习型导航策略成熟，作者主张精确全局几何不再是空间记忆的前提，特征空间中的紧凑记忆更适合长期动态部署。

### 二、技术方案（Method）
DejaVenu仅用RGB观测构建无度量图记忆：每帧经视觉位置识别编码为地点嵌入，按余弦阈值eps_p分配到当前地点单元，低于阈值时全局检索回环，无匹配则新建单元并与上一单元连边。每个地点访问期间缓存物体分割嵌入，离开时按eps_o贪心分组并与物体库一对一匹配，匹配项用归一化均值递归平均更新并记录sightings；访问结束时为每个物体写入是否被看到的0/1访问历史。查询时用文本嵌入检索物体及最新sighting帧，按阈值tau和最新访问位判断从未见、当前存在或曾见但已消失，并可用同单元邻近物体重排序；导航则在图上的地点单元间以1减去地点嵌入余弦相似度为边权做最短路，将路径关键帧和物体帧作为图像子目标交给局部导航策略。

### 三、结果（Result）
在12个真实室内外场景、165至950平方米、每个场景三次遍历并脚本化增删移物体的DejaZoo上，DejaVenu在变化感知物体状态估计上比11种几何与拓扑记忆平均高14.3个F1点，并在仅RGB方法中取得最佳检索准确率。它在GOAT-Bench上作为即插即用记忆匹配使用真值深度和位姿构建的记忆，在真实机器人上还能提升三种导航策略。

### 四、结论（Conclusion）
实验表明，无需精确全局几何、以地点为中心的特征空间图记忆能够在动态环境中有效支持开放词汇物体检索、变化感知状态判断和导航，并在静态场景中与几何记忆相当。该工作说明空间记忆可以从稠密度量重建转向紧凑、局部更新、可遗忘的特征图，从而更适合长期部署。

### 五、方法论与关键技术细节
DejaZoo将三次遍历作为连续视频输入且隐藏遍历边界，含约8000个标注、50余个物体，3个验证场景用于调参、9个测试场景报告结果，检索测试含198个查询；方法关键超参包括地点阈值eps_p、物体匹配阈值eps_o和状态判定阈值tau。物体更新是无历史观测数加权的递归平均，每次更新中物体库条目至多匹配一次；0访问位保留嵌入和sightings以表达曾见但缺失，连续多个0后可剪枝控制规模。局部更新使错误主要局限在单个地点单元，但方法依赖地点与物体嵌入匹配及阈值选择，不维护全局度量几何，地点外观剧变时会新建单元并使旧单元自然过时。
