# DOLA: Latent Action Representation Learning from Delta Observations

- 区域：精读区
- 排名：4
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Zichen Jeff Cui, Gaoyue Zhou, Pierrick Rugery, Hengkai Pan, Bowen Tan, Yann LeCun, Lerrel Pinto
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06391v1) · [PDF](https://arxiv.org/pdf/2612.06391v1)

## TLDR
DOLA learns compact latent action representations from the differences between consecutive observation embeddings using a jointly trained visual encoder and inverse dynamics model, enabling efficient, transferable visuomotor learning and zero-shot real-robot execution of video plans.

## Abstract
Latent action models aim to learn action representations from video, enabling visuomotor learning beyond action-labeled demonstrations. Since actions cause state changes, their representations should reflect the visual changes they produce. We present DOLA (Delta-Observation Latent Actions), which builds this prior into a jointly learned visual encoder and inverse dynamics model: latent actions are constructed from differences between consecutive observation embeddings, with autoregressive forward prediction and action grounding shaping the representation. We then evaluate latent action models as action representation learners using two standard measures: linear probing of frozen representations, and downstream task performance of policies trained in latent action space. On simulated benchmarks, DOLA achieves the lowest linear probe error on three manipulation benchmarks, and strong downstream policy performance across all four environments, using less than 7% of the parameters of the strongest baseline. Trained on unpaired demonstrations from two robot embodiments, DOLA learns shared action structure that supports cross-embodiment transfer. On a real Franka arm, a single model trained on random task-agnostic calibration data enables zero-shot execution of generated video plans across diverse manipulation tasks, including language-conditioned object pickup in clutter. Videos are available at https://dola-ssl.github.io


## 精读解读（中文）
### 一、研究动机
潜动作模型希望仅从视频中学习动作表示，从而摆脱对动作标注演示的依赖，支持视觉运动学习。由于动作会导致状态变化，动作表示应反映其造成的视觉变化，DOLA 将这一先验显式引入表示学习。

### 二、技术方案（Method）
输入为无动作标签的连续观测或演示视频；视觉编码器将每帧映射为嵌入，并以相邻观测嵌入之差构造潜动作；逆动力学模型对该差值进行动作 grounding，自回归前向预测则利用潜动作预测后续嵌入，编码器与逆动力学模型联合训练。评测采用冻结表示的线性探测，以及在下游任务中于潜动作空间训练策略，并在仿真基准、跨具身演示和真实 Franka 机械臂上验证。

### 三、结果（Result）
在三个操作基准上，DOLA 取得最低的线性探测误差，并在全部四个环境中获得较强的下游策略性能，且参数量不足最强基线的 7%。使用两个机器人具身的非配对演示训练时，它能学到支持跨具身迁移的共享动作结构；在真实 Franka 上，仅用随机、任务无关的校准数据训练的单一模型即可零样本执行生成的视频计划，包括杂乱场景中语言条件的目标抓取。

### 四、结论（Conclusion）
DOLA 表明，将相邻观测差异作为潜动作的构造先验，并结合前向预测与动作 grounding，可得到紧凑、可迁移且可用于真实机器人控制的动作表示。该方法为无动作标签视频中的视觉运动学习提供了有效路径，并展现出较强的参数效率与跨具身、真实场景应用潜力。

### 五、方法论与关键技术细节
关键实现是以连续观测嵌入差作为潜动作，联合学习视觉编码器与逆动力学模型，并用自回归前向预测和动作 grounding 共同塑造表示；训练数据可来自无动作标签演示，跨具身实验使用两个具身的非配对演示，真实实验使用随机任务无关校准数据。论文强调不足最强基线 7% 的参数效率和零样本视频计划执行，但摘要未给出具体损失权重、训练超参、数据规模及失败模式，需查阅正文复现细节。
