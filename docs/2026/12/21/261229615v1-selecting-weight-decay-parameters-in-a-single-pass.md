# Selecting Weight Decay Parameters in a Single Pass

- 区域：精读区
- 排名：9
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Camille Castera, Yann Traonmilin, Jean-François Aujol
- 机构：Univ. Bordeaux
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.29615v1) · [PDF](https://arxiv.org/pdf/2612.29615v1)

## TLDR
The paper proposes MoAD, a single-pass gradient-descent algorithm that alternates model and regularization-parameter updates to select the largest Tikhonov/weight-decay parameter satisfying a loss suboptimality threshold inspired by Morozov’s discrepancy principle, proving linear convergence for least squares and showing empirically that it matches costly grid search and accelerates grokking without tuning.

## Abstract
We propose an algorithm that selects the parameter of Tikhonov regularization, or weight decay, in a single pass of gradient descent, instead of solving the regularized problem for many values. Taking inspiration from Morozov's discrepancy principle, we fix a threshold on the sub-optimality of the loss and look for the largest regularization parameter that satisfies it, alternately updating the model and the regularization parameters. We prove linear convergence to the optimal parameter for least squares, and show empirically that the method extends to general losses and mini-batch approximations. In machine learning, it efficiently matches a costly grid-searched weight decay and accelerates grokking without tuning.


## 精读解读（中文）
### 一、研究动机
Tikhonov正则化或权重衰减中的λ通常需对大量候选值反复求解正则化问题或做网格搜索，代价高且在grokking等需长训练的現象下尤其困难。作者希望仅用一次梯度下降过程就选出合适的λ，并避免依赖验证集网格调参。

### 二、技术方案（Method）
将问题表述为在损失次优性约束下寻找最大λ，即λ*=max λ s.t. L(θ*_λ)-L*≤η，并在凸性与非退化条件下等价为约束最小化 min R(θ) s.t. L(θ)-L*≤η，其中R(θ)=||Rθ||²、权重衰减对应R=I。提出MoAD算法：先用λ=0做梯度下降直至进入子水平集E_η；之后每步先做无正则梯度步tildeθ=θ-μ∇L，取方向d=-μ∇R，再选使更新仍留在E_η内的最大λ_n。二次情形有闭式根λ=(-b+√(b²+4ac))/(2a)，其中a=½⟨d,∇²L(tildeθ)d⟩、b=⟨∇L(tildeθ),d⟩、c=η-(L(tildeθ)-L*)；一般损失下用插值保障步骤检查并修正λ_n，最后更新θ=tildeθ+λ_n d。算法还给出小批量版本，η可由噪声水平、分类训练精度或验证损失开始上升等准则设定。

### 三、结果（Result）
在线性最小二乘加权重衰减情形下，迭代有限步到达子水平集边界并保持其上，λ_n与约束解分别线性收敛到最优λ*(η)和对应解。实验表明该方法可扩展到一般二次可微损失与小批量近似，在逆问题和机器学习任务上接近最优λ*(η)，且无需调参即可匹配昂贵网格搜索得到的权重衰减效果，并加速grokking。

### 四、结论（Conclusion）
MoAD把正则化参数选择转化为单遍交替下降过程，无需对每个λ求解内层正则化问题，每步仅需O(d)开销，能够以一次训练同时完成模型优化与权重衰减选择。其理论保证主要针对线性最小二乘，但经验上对一般损失、小批量训练和深度学习中的权重衰减选择均有效，并可利用验证准则自动确定η。

### 五、方法论与关键技术细节
关键先验是Morozov偏差原理的约束形式及η对损失次优性的控制；二次闭式更新依赖局部Hessian二次近似，非二次损失需用插值保障避免越出子水平集；算法需估计或已知L*且η选择影响最终λ；线性收敛结论限于线性最小二乘并需凸性、非退化等假设，一般损失和小批量仅有经验验证；小批量变体中梯度噪声会影响λ估计稳定性；整体复杂度为每步O(d)，无需SVD或Krylov基存储，但无法保证在非凸深度学习情形下全局最优。
