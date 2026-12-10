# Awomo-0.5 Technical Report

- 区域：精读区
- 排名：8
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Awomo-WAM Team
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11741v1) · [PDF](https://arxiv.org/pdf/2612.11741v1)

## TLDR
Awomo-0.5 is a world-action modeling framework that adapts pretrained image/video generators to robot control by representing actions as image-like patches and jointly generating future observations and action chunks, trained on over 36,000 hours of heterogeneous embodied data to achieve strong simulation and real-world performance, including compositional skill transfer.

## Abstract
We introduce Awomo-0.5, a world action modeling framework that adapts pretrained visual generators to robot control. Our primary model, Awomo-0.5I, represents robot actions as image-like patches and jointly generates a future image and an action chunk, reusing the image transformer's input and output patch projections. We also study Awomo-0.5V, a video-based variant that jointly generates future video and actions through a learned action interface. Both models are pretrained on over 36000 hours of real-robot trajectories, simulated demonstrations, public and in-house egocentric video, and UMI recordings, and our training data is organized around atomic skill families. A unified action representation and source-specific validity masks enable joint training across embodiments while retaining visual supervision from data without action labels. We further introduce the Real-World Atomic Skill Benchmark on Piper, designed to assess transfer from atomic-task supervision to unseen conditions and held-out skill compositions. Evaluation spans five simulation benchmarks and this real-world benchmark. Awomo-0.5I achieves a 95.9% category mean on LIBERO-Plus, 64.4% overall success on RoboCasa365, and 79.7% overall success across 69 real-world evaluation entries. With Piper adaptation using only atomic-task demonstrations, it succeeds on five of six held-out compositional entries (83.3%). These results support direct reuse of image-generation interfaces for robot action learning and demonstrate skill composition in the evaluated real-world tasks.


## 精读解读（中文）
### 一、研究动机
机器人策略需跟随语言指令并适应对象、场景、视角与任务变化，世界动作模型借助预训练视觉生成器联合学习动作及其视觉后果。核心设计问题是动作生成能在多大程度上直接复用预训练视觉生成组件，并在异构具身数据上实现跨具身泛化与技能组合。

### 二、技术方案（Method）
将控制建模为对未来视觉潜变量与动作块的联合条件流生成，条件包括具身提示、当前多视角观测和机器人状态；Awomo-0.5I将每个动作向量表示为图像式patch，复用图像Transformer的输入与输出patch投影，与未来图像联合去噪生成动作块；Awomo-0.5V在共享视频-动作Transformer中通过学习到的动作编解码接口联合生成未来视频和动作。训练数据超过36000小时，涵盖真实机器人轨迹、仿真演示、公开与内部第一视角视频及UMI记录，按原子技能族组织并将长程片段分解为原子段；状态和动作映射到80维统一空间，按数据集分位数归一化后散射到固定槽位，并用来源特定有效性掩码标记可用维度，多相机视图拼接为单幅mosaic，无动作标签的第一视角视频仅提供视觉监督。推理时共享Transformer迭代去噪视觉与动作token，生成的动作块按同一索引映射收集并反归一化为原机器人命令。

### 三、结果（Result）
Awomo-0.5I在LIBERO-Plus取得95.9%类别均值，在RoboCasa365取得64.4%总体成功率，在Real-World Atomic Skill Benchmark的69个真实评测条目上总体成功率为79.7%。仅使用Piper原子任务演示适配后，模型在6个留出组合条目中成功5个，达到83.3%。评估覆盖五个仿真基准及真实世界原子技能基准。

### 四、结论（Conclusion）
结果表明可直接复用图像生成接口进行机器人动作学习，并在所评估真实任务中展现从原子技能监督到未见条件与技能组合的迁移。统一动作表示与来源有效性掩码支持跨单臂、双臂、灵巧手和移动平台的联合训练，视频变体Awomo-0.5V提供了额外架构参照。

### 五、方法论与关键技术细节
关键实现包括80维统一动作与状态空间、按数据集分位数归一化与固定槽位散射、来源特定有效性掩码、具身提示、多视角mosaic及共享流时间下的视觉-动作联合去噪；真实机器人轨迹和UMI记录同时监督视觉与可用动作坐标，无可靠动作标签的第一视角视频只参与视觉目标。真实基准含3921条演示、5类原子任务和69个评测条目，其中44个已见原子条目、19个留出原子条目、6个组合条目，Piper适配仅用单任务目标演示，组合指令仅用于评测。潜在限制是组合评测仅6条、真实平台主要为Piper，且预览未给出完整超参与计算复杂度，外推需谨慎。
