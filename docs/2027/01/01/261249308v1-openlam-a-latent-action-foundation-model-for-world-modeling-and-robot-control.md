# OpenLAM: A Latent Action Foundation Model for World Modeling and Robot Control

- 区域：精读区
- 排名：8
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Zuojin Tang, Yunchuan Peng, Jingzhou You, Zeyu Guo, Yechi Liu, Renwen Cui, Siyi Lang, Feifan Luo, Haisen He, Tiancai Jiao, Yifan Bai, Xizhou Bu, Bin Liu, De Ma, Zhengqin Lai, Xinpan Meng, Haoyun Liu, Zihao Liu, Songlin Dong, De Cheng, Zhijie Kang, Hanqi Zhang, Chunsen Huang, Gangcheng Zhang, Xinyuan Chang, Zhiheng Ma, Gang Pan
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.49308v1) · [PDF](https://arxiv.org/pdf/2612.49308v1)

## TLDR
OpenLAM is a family of latent action foundation models pretrained on ~22,000 hours of unlabeled human, robot, and simulated video to learn a shared latent action space that provides motion supervision for both world modeling and cross-embodiment robot control.

## Abstract
Latent action models (LAMs) infer actions from visual changes between video frames, enabling robot learning from unlabeled video. We introduce OpenLAM, a family of foundation models that learn a shared latent action space across embodiments. We pretrain OpenLAM on approximately 21,968 hours of egocentric human video, robot demonstrations, and simulated interactions without action labels. Given two frames, an encoder infers a continuous latent action that a decoder uses to reconstruct the second frame from the first. To study scaling, we train four models ranging from 1B to 14B parameters on the same sequence of frame pairs with a fixed latent dimension. Early in pretraining, each increase in model size improves action regression and classification. With longer training, the gaps narrow and different model sizes lead on each metric, while the largest model achieves the highest mean success rate in real-world control. We then use the same frozen encoder to annotate videos offline. Its latent actions enable a world model to reproduce demonstrated motion in new scenes and improve command-conditioned video prediction. In closed-loop control, policies learn to predict latent actions alongside embodiment-specific commands. With this additional supervision, a world action model achieves higher average success rates in simulation, especially on unseen goals, and a vision-language-action policy performs better on physical robots under both standard and out-of-distribution conditions. We also observe promising initial results in dexterous manipulation. These results show that OpenLAM can provide shared motion supervision for both world modeling and robot control. Code is available at https://github.com/primotion-ai/OpenLAM


## 精读解读（中文）
### 一、研究动机
现有VLA与WAM通常依赖与机器人指令同步的视频，这类数据需要遥操作与反复重置场景，采集成本高，且关节位置、末端位姿等标签难以跨本体共享。虽然人类视频与机器人视频中动作的视觉后果相似，但并非所有帧间变化都源于动作，相机抖动等无关变化会干扰重建式潜动作学习。作者希望从无标签视频中学习一个跨本体共享的潜动作空间，并验证其是否能同时支撑世界建模与机器人控制。

### 二、技术方案（Method）
OpenLAM以条件变分自编码器形式从两帧同一视角视频学习潜动作：编码器与解码器均为基于patch的时空Transformer，编码器在每帧前拼接K个可学习动作token，采用帧内空间注意力与因果时间注意力使后帧汇总前后两帧信息，读出这些token经两个共享线性头输出K个d维槽位的后验均值与对数方差，并用重参数化采样得到连续潜动作；解码器将采样槽位与前一帧patch投影到同一宽度后经空间Transformer重建后一帧。预训练使用约21,968小时人类自我中心视频、真实机器人与仿真交互及交互视频，共约7200万帧对，不使用任何动作标签，并以相同帧对序列和固定潜维度训练1B、至14B四种规模模型。下游分两类用法：冻结编码器离线为视频打潜动作标签，用于微调Wan2.2世界模型（17帧窗口、16个潜动作条件）实现示范运动迁移与指令条件视频预测；闭环控制中WAM与VLA策略用flow matching同时预测共享空间潜动作与本体特定指令，部署时无需编码器。

### 三、结果（Result）
预训练早期，模型规模增大持续提升探针上的机器人动作回归与分类性能；随训练延长不同规模差距收窄、各指标领先者不同，但最大模型在真实机器人控制的平均成功率最高。冻结编码器的潜动作可驱动世界模型在新场景中复现示范运动，并提升指令条件或车辆位姿条件视频预测质量。闭环控制中，加入潜动作监督的WAM在仿真中平均成功率更高，尤其在未见目标上；VLA策略在真实机器人标准与分布外条件下均取得更好表现，并在灵巧手操作上获得积极的初步结果。

### 四、结论（Conclusion）
OpenLAM表明，仅从无动作标签的大规模人类与机器人视频即可学得跨本体共享的潜动作空间，该空间可作为统一运动监督同时服务于世界模型与机器人控制，并随模型规模增大而改善真实世界控制表现。

### 五、方法论与关键技术细节
数据构建以约0.4秒为目标时间间隔（10Hz取4帧、30Hz取12帧），有可用时间戳时按时间戳对齐，否则按标注帧率，两帧经过相同RGB转换与缩放，重叠片段映射回原始时间线并按录制、相机与帧索引去重，同转场多相机视图计为独立帧对但录制时长只计一次；数据占比为人类视频约60.85%、真实机器人21.13%、仿真15.46%、交互视频2.56%。潜动作槽位不与特定关节或物体绑定，所有槽位联合学习，训练时固定潜维度以隔离规模效应。世界模型微调覆盖七组来源（机器人操作、游戏、开放场景、自动驾驶、具身导航等），3000次更新、每次32窗口共96,000窗口与1,536,000帧对，采样回放显示仅来自88,983条训练条目中的31,436条。局限在于重建目标仍可能编码与任务无关的变化（如整体相机运动），且人类视频与机器人指令之间未做显式动作翻译。
