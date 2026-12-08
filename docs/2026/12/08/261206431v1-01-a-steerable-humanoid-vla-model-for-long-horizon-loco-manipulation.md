# $Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation

- 区域：精读区
- 排名：3
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Hongyi Jing, Jionghao Wang, Songlin Wei, Weiduo Yuan, Liang Heng, Haoyi Lin, Yunwan Fu, Junsoo Kim, Andrew Park, Xiawei Liu, Muchen Xu, Xin Li, Wenping Wang, Di Huang, Yue Wang
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06431v1) · [PDF](https://arxiv.org/pdf/2612.06431v1)

## TLDR
Ψ0.1 is a hybrid humanoid vision-language-action foundation model that uses a time-conditioned image world model to steer a VLA planner in action space, enabling real-time, steerable whole-body loco-manipulation for up to five minutes and outperforming baselines on long-horizon, out-of-domain tasks.

## Abstract
Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid foundation model with unprecedented steerability that enables up to five minutes of autonomous execution on long-horizon, whole-body loco-manipulation tasks. Specifically, we first train a predictor: a time-conditioned image world model that predicts a future image to steer task execution. We then re-purpose an existing VLA model, which predicts actions from only the current observation, to also condition on a future image. It acts as a planner in action space, steering the humanoid from the current observation toward the future image. Finally, we implement a real-time execution pipeline that streams actions to a whole-body controller, enabling more diverse motions, such as kicking and bending, that are challenging for a decoupled controller. To obtain steerability, we draw on priors from the existing image generation model and further condition it on the time horizon and language instruction. In addition, we pretrain the VLA model with variable-length action chunk prediction, allowing it to better understand the dynamics between the current observation and future image. Compared with baselines, $Ψ_{0.1}$ generalizes better, follows language instructions more reliably, and succeeds more often on long-horizon tasks. Across seven real-world tasks, our model achieves the highest overall performance, outperforming the strongest baseline by 25% in success rate in novel scenes with unseen objects and layouts, and by 43% in task progress on cross-task transitions, supporting whole-body loco-manipulation tasks lasting up to five minutes.


## 精读解读（中文）
### 一、研究动机
现有视觉-语言-动作模型能高效预测动作块，但面对域外任务时容易盲目跟随训练轨迹；世界模型泛化更稳健，却因推理较慢难以满足人形机器人实时移动作业需求。论文希望结合二者优势，提升长时程全身移动-操作任务的可操控性、泛化性与实时执行能力。

### 二、技术方案（Method）
方法先训练一个以时间为条件、并受语言指令约束的图像世界模型作为预测器，生成未来图像以引导任务执行；随后改造现有VLA模型，使其在仅依赖当前观测预测动作的基础上同时以未来图像为条件，在动作空间中充当规划器，把机器人从当前观测导向未来图像。系统还实现实时执行流水线，将动作流式发送给全身控制器以支持踢腿、弯腰等更丰富动作，并用变长动作块预测预训练VLA，以更好理解当前观测与未来图像之间的动态关系。

### 三、结果（Result）
在七个真实世界任务中，Ψ0.1取得最高总体性能；在新场景、未见物体与布局下，成功率比最强基线高25%，跨任务切换时任务进度高43%，并支持最长约五分钟的自主长时程全身移动-操作执行。

### 四、结论（Conclusion）
结果表明，将时间条件未来图像预测器与未来图像条件化的VLA动作规划器结合，并配合实时全身控制执行流水线，可显著提升人形机器人在长时程移动作业中的可操控性、语言指令遵循与泛化成功率。该混合基础模型为实时人形VLA提供了一条兼顾世界模型泛化性与动作模型效率的实用路线。

### 五、方法论与关键技术细节
关键实现包括以当前观测、语言指令和时间跨度/时间条件生成未来图像，并利用现有图像生成模型先验增强可操控性；VLA以当前观测和未来图像为输入预测动作，且通过变长动作块预训练学习观测到未来图像的动力学；推理时将动作流式传给全身控制器以满足实时性并支持耦合全身动作。局限与约束在于世界模型推理延迟对实时人形控制仍构成挑战，实验覆盖七个真实任务和最长五分钟执行，摘要未给出具体模型规模、损失权重与完整超参数。
