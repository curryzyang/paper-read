# Just Add Noise: Renoise-Denoise is a Universal Primitive for Generative Control

- 区域：精读区
- 排名：6
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Emile Anand, Sarah Liaw, Richard Hoffmann, Jan van den Brand, Jacob Abernethy
- 机构：Georgia Tech, Google Research, Harvard University, Caltech
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11776v1) · [PDF](https://arxiv.org/pdf/2612.11776v1)

## TLDR
The paper proposes **renoise-denoise**, a training-free universal generative-control primitive that partially corrupts an existing sample and resumes conditional sampling with the same pretrained diffusion/flow model—balancing accuracy to a new condition against faithfulness to the original—with optimal-transport analysis and demonstrations across images, video, language, and robotic policy steering.

## Abstract
Pretrained diffusion and flow models typically generate every sample from noise, even when an existing one already satisfies much of a new condition. In this work, we study $\textit{generative control}$, the problem of updating a sample so that it meets a new condition while staying close to the original. We propose a simple training-free procedure that addresses this problem across modalities: partially corrupt the sample, then resume sampling under the new condition with the same pretrained model. Here, the amount of corruption balances accuracy to the new condition against faithfulness to the original sample. We analyze this process with tools from optimal transport and characterize the tradeoff between target accuracy and source faithfulness. We show how nested corruption channels reduce the divergence between source and target distributions, giving an explanation for the role of the noise level. Finally, our experiments, which sweep across image, video, and language generation, and robotic policy steering, show how pretrained generators can reuse existing samples across tasks and modalities, demonstrating the effectiveness of renoise-denoise for generative control.


## 精读解读（中文）
### 一、研究动机
预训练扩散与流模型通常从噪声重新生成每个样本，即使已有样本已满足新条件的大部分要求；生成控制要求更新样本以符合新条件，同时保持接近原样本。重新从噪声采样虽满足新条件，却会丢弃已有正确信息并支付完整生成成本；直接保留原样本又忽略新条件。现有 SDEdit、文本编辑和扩散规划等方法分散于不同模态，缺少统一框架，也未充分解释腐蚀强度如何权衡目标准确性与源保真度。

### 二、技术方案（Method）
提出免训练的 renoise-denoise 流程：给定源样本 X、目标条件 c' 和重噪强度 s，先用嵌套腐蚀通道 K_s 部分破坏样本；对图像、视频潜变量和动作序列采用高斯通道 Y=(1-s)X+sε，对应流时间 1-s，对掩码扩散语言模型采用 token 擦除通道。随后用同一预训练条件流模型从该时刻按新条件恢复采样，即求解 dx/dt=vθ(x,t,c') 至 t=1 得到 X'；s=0 返回原样本，s=1 为完全重生成。理论分析用最优传输与 KL 散度刻画源/目标中间噪声分布差异，证明嵌套腐蚀使中间 KL 随腐蚀增强而收缩，并在目标分布正则假设下给出由源目标 Wasserstein 距离约束的准确性-保真度下界；利用源条件与目标条件速度场在重噪点的期望不一致，给出无需训练选择 s 的规则。实验在 FLUX.1 文生图、LTX-Video 文生视频、LLaDA 掩码扩散语言生成和扩散策略机器人控制上扫描 s，并用任务验证器按目标满足度与源保真度选择腐蚀水平。

### 三、结果（Result）
在图像“猫改为花园中的老虎”示例中，s=0.8–0.88 时重噪样本视觉上已接近纯噪声，但去噪输出仍保留源样本的姿态和背景并满足新条件；s=1 完全重生成则丢失源信息。跨图像、视频、语言和机器人策略引导的实验表明，同一免训练过程可复用现有样本完成条件更新，且计算成本约为一次完整生成的 s 比例；腐蚀强度提供连续可调的准确性-保真度权衡，验证器可用于选择 s。理论结果给出中间 KL 随腐蚀增强而收缩，以及当源与目标分布 Wasserstein 距离较远时任何控制器都难以同时实现低准确性误差和低保真度误差的结论。

### 四、结论（Conclusion）
renoise-denoise 是跨模态通用生成控制原语，通过部分腐蚀和条件重采样将已有样本适配到新目标，无需重新训练，并统一了图像/文本编辑与扩散规划中的相关操作。其意义在于把预训练生成模型的一次性噪声到数据生成扩展为可复用的测试时变换；目标不是超越单模态专用编辑器，而是证明一个参数可解释的简单流程可广泛适用于图像、视频、语言和机器人计划。

### 五、方法论与关键技术细节
关键实现点包括仅需预训练模型采样器与嵌套腐蚀通道：高斯噪声适用于图像、视频潜变量和动作序列，token 掩码/擦除适用于掩码扩散语言模型；流匹配以 CFM 损失训练速度场，模型可由 xhat=x+(1-t)vθ 估计干净样本，重噪到 s 即从流时间 1-s 开始。评价指标为 law(X') 与 p_c' 的 KL 准确性误差及 E||X'-X||^2 保真度误差，主要超参是 s，可由速度场差异或任务验证器选取；计算成本约为完整生成的 s 比例。局限在于准确性-保真度权衡原则上不可避免，理论依赖目标分布正则性与嵌套腐蚀等假设，方法本身不追求单模态 SOTA，实际部署仍需可靠验证器或选择策略确定 s。
