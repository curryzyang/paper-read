# Uncertain-Input Wiener-Laguerre Models

- 区域：精读区
- 排名：9
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Rahul Manavalan, Filip Tronarp
- 机构：Lund University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13740v1) · [PDF](https://arxiv.org/pdf/2612.13740v1)

## TLDR
The paper proposes an uncertain-input Wiener–Laguerre model that propagates a Gaussian-process posterior over noisy inputs through a random-feature nonlinearity with Bayesian linear readout to obtain closed-form predictive moments and an uncertainty decomposition, validated on Wiener, Hammerstein, and parallel Wiener–Hammerstein systems.

## Abstract
We study predictive uncertainty quantification for nonlinear system identification with noisy inputs. A Gaussian- process posterior for the latent input is propagated through a Wiener-Laguerre model with a random-feature nonlinearity and Bayesian linear readout. The resulting feature moments provide closed-form predictive moments and a decomposition of uncertainty into coefficient, input, interaction, and residual terms. Numerical experiments on Wiener, Hammerstein, and parallel Wiener-Hammerstein systems show accurate estimation of both predictive mean and variance, including under structural model mismatch.


## 精读解读（中文）
### 一、研究动机
在非线性系统辨识中，输入常由实验者设定而被视为无噪声，但动力总成控制、神经科学等场景中输入本身经测量且含噪。已有Wiener系统概率辨识多关注参数或过程扰动，或把含噪输入当作errors-in-variables问题处理，较少量化含噪外部输入如何传播为预测输出的不确定性。由于非线性映射会使潜输入后验经推演后变成非高斯且状态相关，仅用平滑后的单条输入轨迹会丢弃应传播的不确定性。

### 二、技术方案（Method）
论文建立不确定输入Wiener-Laguerre模型，对含噪输入和输出测量分别建模，并用高斯过程得到潜输入后验u|ũ~N(m_u,C_u)。从该后验抽取M条完整输入轨迹，逐条通过Laguerre状态递推z_{k+1}=A_λz_k+B_λu_k，再构造由常数项、状态和随机特征tanh非线性组成的特征ψ_k，并计算特征的样本均值与协方差Γ_k。随后采用贝叶斯线性读出y_k=ψ_k^T w+ε_k，先验w~N(0,τ^2I)、变分后验q(w)=N(μ,S)，由全方差公式给出预测均值和由系数、输入、交互、残差四项组成的预测方差。训练时以输出重建不确定性C_y与模型预测方差构成有效协方差，最小化高斯负对数似然加β倍KL(q||p)，并可选地用split-conformal在校准集上仅缩放预测区间。

### 三、结果（Result）
在合成Wiener系统上，提出方法的预测均值RMSE为0.1173，优于不确定输入线性基线的0.2593；方差RMSE为0.0138，显著优于基线的0.0794，平均方差0.0615接近oracle的0.0495。Hammerstein系统中提出方法均值RMSE为0.1586，优于基线的0.3450，方差RMSE为0.0153，接近校准后线性基线的0.0109但均值预测明显更好。并行Wiener-Hammerstein系统中提出方法均值RMSE为0.0962、方差RMSE为0.0125，均优于基线及校准基线，说明在中等结构失配下仍能给出较准确的状态相关预测方差。

### 四、结论（Conclusion）
结果表明，含噪输入的不确定性应通过非线性系统传播，而不是先坍缩为单条重建轨迹；所提方法在正确设定和中等结构失配下均能同时改善预测均值与方差估计。其方差精度来自概率模型本身而非仅靠conformal重标定，因为校准可修正整体尺度但不改变均值预测。未来需在更广泛非线性系统和实测数据上验证，并分析优化收敛性、超参数敏感性及更高阶矩或滤波框架的必要性。

### 五、方法论与关键技术细节
实现上使用高斯过程输入后验、Laguerre基线性动态、随机特征tanh非线性及贝叶斯线性读出，预测方差显式分解为ψ̄^T Sψ̄、μ^TΓμ、tr(SΓ)和σ_model^2四项。训练损失为带有效协方差C_y+diag(v)的高斯负对数似然加闭式KL正则，KL项对维持有意义的系数不确定性很重要，去掉后预测方差会系统性偏小。关键假设包括w与传播特征不确定性独立，且只用传播特征分布的前两阶矩；随机特征数、Laguerre阶数、λ、KL权重和轨迹数M需选择，实验为合成数据且提供oracle矩用于评估，尚未系统开展超参数敏感性、非高斯后验或实测数据验证。
