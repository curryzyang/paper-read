# Generative Auto Encoders via Picard Iterated Wasserstein Gradient Flows

- 区域：精读区
- 排名：5
- 匹配度：4.7/10
- 来源：arxiv
- 作者：Sai Sanjay Narayanan, Gautham Govind Anil, Karthikeya Polisetty, Dheeraj Nagaraj, Sanjay Shakkottai, Karthikeyan Shanmugam
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.35692v1) · [PDF](https://arxiv.org/pdf/2612.35692v1)

## TLDR
The paper introduces PC-VAE, an autoencoder-based generative model that aligns latent distributions to a Gaussian by learning latent-space trajectories via Picard iteration on a smoothed KL-divergence Wasserstein gradient flow, with convergence guarantees, single-decoder-evaluation generation, and empirical validation on CelebA-HQ, LSUN Church, and LSUN Bedroom.

## Abstract
Variational Auto-Encoders are trained to reconstruct inputs accurately from latents and to match the latent distribution to a desired prior (typically standard Gaussian). Due to the tradeoff between reconstruction and prior regularization in ELBO-based training, the latent distribution is far from the desired prior, which can result in poor generative quality. Motivated by the problem of shaping a latent distribution to the Gaussian, we introduce the smoothed KL divergence, a geodesically non-convex functional on the space of probability distributions and consider its Wasserstein Gradient Flow (WGF). This WGF requires only the score function of the smoothed distribution and is easily learned via denoising score matching. We prove that it converges to the target distribution (Gaussian) via a Lyapunov decay argument, bypassing Polyak-Lojasiewicz type conditions usually used in this context. We apply the smoothed KL WGF to derive a novel generative modeling algorithm based on autoencoders, called PC-VAE (Picard-Corrected VAE). Our algorithm introduces a time-parameterized neural network in the latent space to represent trajectories, and during training we iteratively update the entire family of trajectories using Picard iteration, to align them with the WGF. Simultaneously, we adapt the decoder to reconstruct from the end-points of the trajectories using autoencoder reconstruction losses. Once trained, generation requires only a single decoder evaluation on a Gaussian sample. We show theoretical guarantees for convergence of the WGF to Gaussian and convergence of the Picard iterates to the WGF solution, under mild assumptions on the initial latent distribution. We also provide a theoretical guarantee for the robustness of Picard iteration to approximation errors. We empirically establish the efficacy of our method on the unconditional datasets CelebA-HQ, LSUN Church and LSUN Bedroom.


## 精读解读（中文）
### 一、研究动机
基于 ELBO 的变分自编码器在重建项与先验正则项之间存在固有权衡，训练得到的潜在分布往往显著偏离目标标准高斯，导致从先验采样生成时质量下降。作者因此把“将潜在分布塑形为高斯”本身视为核心问题，寻求一种具有收敛保证的分布输运式训练框架，而非仅依赖软性 KL 惩罚来近似先验。

### 二、技术方案（Method）
作者在概率分布空间上引入平滑 KL 散度（smoothed KL divergence），将其视为测地非凸泛函并研究其 Wasserstein 梯度流（WGF）；该流的漂移项只依赖平滑分布的 score 函数，因此可用去噪 score matching 直接学习。基于此提出 PC-VAE：在潜在空间中引入时间参数化神经网络表示一整族输运轨迹，训练时用 Picard 迭代反复更新整条轨迹使其对齐 WGF 解，同时用自编码重建损失把解码器适配到轨迹端点，编码器提供初始潜在分布；推理阶段只需从高斯采样一次并做单次解码器前向即可生成样本。

### 三、结果（Result）
理论上证明平滑 KL 的 WGF 在温和初始分布假设下以 Lyapunov 衰减论证收敛到目标高斯（绕开常用的 Polyak–Lojasiewicz 型条件），并证明 Picard 迭代收敛到 WGF 解且对近似误差具有鲁棒性。实验在无条件生成数据集 CelebA-HQ、LSUN Church 与 LSUN Bedroom 上验证了该方法相对于标准 VAE 式训练的有效性与生成质量提升。

### 四、结论（Conclusion）
将潜在分布对齐问题重构为 Wasserstein 梯度流并用 Picard 迭代求解，可以在保留自编码重建能力的同时把潜在分布真正推向高斯，从而缓解 ELBO 权衡造成的先验失配。PC-VAE 兼具收敛性理论保证与单次解码器评估的高效采样，为带理论支撑的生成式自编码器提供了新路径。

### 五、方法论与关键技术细节
关键实现要点包括：以平滑 KL（对目标高斯做平滑）构造非凸泛函，其 WGF 仅需 score 因而用去噪 score matching 估计漂移；用时间参数化网络参数化轨迹族，Picard 迭代在外层更新整条轨迹、内层联合最小化 score matching 与自编码重建损失；收敛性依赖 Lyapunov 泛函单调衰减而非 PL 条件，并给出 Picard 迭代对 score/函数逼近误差的鲁棒性界。推断复杂度仅为一次解码器前向，无需多步扩散式采样。局限在于理论假设要求初始潜在分布满足温和正则性条件，实验仅在无条件图像数据集上评测且未报告跨数据集统一的定量指标口径。
