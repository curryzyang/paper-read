# Neural Posterior Inference by Bayesian-Informed Losses

- 区域：精读区
- 排名：3
- 匹配度：5.1/10
- 来源：arxiv
- 作者：Adrian Schlosser, Maximilian Lewald, Adrian P. Schirra, Anton Nöbauer, Marie E. Diesenberger, Lion Niedermeier, Torsten Ensslin, Sebastian Dorn
- 机构：Ludwig-Maximilians-Universität München, Technical University of Applied Sciences Augsburg, Max Planck Institute for Astrophysics, Excellence Cluster ORIGINS, TUD Dresden University of Technology, Technology Transfer Center (TTC) for Data Science Landsberg am Lech, Deutsches Zentrum für Astrophysik
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.25367v1) · [PDF](https://arxiv.org/pdf/2612.25367v1)

## TLDR
This paper introduces a deterministic deep-learning framework trained with Bayesian-informed losses—without ground-truth reconstruction targets—that efficiently learns Wiener posterior means, posterior covariance-vector products, and nonlinear MAP estimates, achieving accurate Bayesian reconstruction and uncertainty quantification with up to 1000× speedups over iterative inference.

## Abstract
Bayesian inverse problems provide principled image reconstruction together with posterior uncertainty estimates, but accurate inference often requires computationally expensive iterative solvers. We introduce a deterministic deeplearning framework that uses Bayesian-Informed losses during training and does not require precomputed reconstruction targets (ground truth). In the linear-Gaussian setting, our models learn both the Wiener posterior mean and posterior covariance vector actions. We further extend this principle beyond linear-Gaussian inference to MAP estimation for generic nonlinear inverse problems. Experiments on masking, convolutional responses, and lognormal signals show close agreement with conventional state-of-the-art reference solutions, achieving reconstruction peak signal-to-noise ratios (PSNRs) of approximately 60 dB, strong Fourier-domain agreement, and over 95% agreement for covariance-vector products. At 1024 x 1024 resolution, the learned inference operators provide speedups of up to 1000 compared with iterative reference inference. These results demonstrate that objective-driven neural networks can provide fast approximations of both Bayesian reconstruction and uncertainty while retaining the structure of the underlying inference problem.


## 精读解读（中文）
### 一、研究动机
贝叶斯逆问题可同时提供图像重建与后验不确定性，但精确推断通常依赖计算昂贵的迭代求解器；现有深度学习方法又常依赖预计算重建目标、对测量条件变化敏感或不确定性信息不足。为此，作者希望构建一种无需ground truth、直接以贝叶斯目标训练的确定性深度学习框架，在保持推断问题结构的同时快速逼近后验重建与协方差作用。

### 二、技术方案（Method）
将逆问题建模为d=R(s)+n，训练网络从含噪观测d直接输出重建y=fθ(d)或fθ(d,R)，并以负对数后验作为MAP损失；在高斯噪声下损失为(1/2)(R(y)-d)^T N^{-1}(R(y)-d)-log p_s(y)，线性高斯情形唯一最小化 Wiener 后验均值F_W d，并可将R作为条件实现跨掩膜摊销推断。协方差网络输入任意向量v并输出y=fθ(v)，以(1/2)y^T D^{-1}y-v^T y训练，唯一最小化Dv，从而避免显式存储完整协方差矩阵；通过标准基向量e_i输入可得到像素标准差和协方差图。对非线性逆问题，网络直接学习MAP估计，并以Laplace近似在MAP处用负对数后验Hessian定义局部协方差精度，再以相同协方差损失训练协方差-向量乘积。

### 三、结果（Result）
在掩膜、卷积响应和log-normal信号实验中，模型与NIFTy等参考解高度一致：固定高斯卷积下模型与NIFTy重建的PSNR为60.5±0.7 dB、SSIM为0.999937±0.000008、RMSE为(0.32±0.02)×10^{-3}；整体重建PSNR约60 dB，Fourier域一致性强，协方差-向量乘积一致率超过95%。在1024×1024分辨率下，学习推断算子相对迭代参考推断实现最高约1000倍加速，其中Wiener滤波单实例GPU加速最高约900倍，协方差-向量乘积超过1000倍。

### 四、结论（Conclusion）
研究表明，以贝叶斯目标驱动的神经网络可以在不依赖预计算重建标签的情况下，快速且高精度地近似Wiener后验均值、后验协方差作用以及非线性MAP估计。该方法在保持底层贝叶斯推断模型结构的同时显著降低高分辨率推断成本，为需要重建与不确定性量化的科学成像提供可扩展方案。

### 五、方法论与关键技术细节
线性实验用NIFTy生成高斯先验样本，协方差由各向同性功率谱P(k)=P0(1+(k/k0)^2)^(-γ/2)定义，参数为k0=5、γ=4、P0=2×10^4；噪声为白高斯噪声，σ_n=0.1×sqrt(E[s^2])。掩膜每样本含1–9个随机矩形区域、边长2–4，网络以掩膜或响应算子为条件；固定卷积实验使用高斯点扩散响应。训练无需ground truth，仅需可微先验密度、噪声密度和前向模型；协方差估计依赖正定精度矩阵，非线性协方差采用MAP处Laplace近似。局限在于非高斯后验不确定性仅作局部高斯近似，且方法要求可微的贝叶斯模型并针对给定或条件化前向算子训练。
