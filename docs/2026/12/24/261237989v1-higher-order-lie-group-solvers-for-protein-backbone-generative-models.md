# Higher-order Lie group solvers for protein backbone generative models

- 区域：精读区
- 排名：6
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Barbora Barancikova, Cristopher Salvi
- 机构：Imperial College London
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.37989v1) · [PDF](https://arxiv.org/pdf/2612.37989v1)

## TLDR
This paper shows that higher-order Lie group solvers—especially Adams–Bashforth and new exponential Runge–Kutta–Munthe-Kaas variants—can sample pretrained protein backbone flow matching models with several times fewer network evaluations than first-order Lie–Euler steps on the trained ODE, although this speed-up is smaller under inference annealing.

## Abstract
Samples from flow matching models of protein backbones are obtained by evaluating a large network repeatedly along the solution of an ODE on a Lie group. In Euclidean diffusion and flow matching models, higher-order solvers are widely used to reduce the number of network evaluations. Motivated by this, we study higher-order Lie group solvers for pretrained backbone models, namely Runge-Kutta-Munthe-Kaas methods, two new exponential versions of them, and Lie group Adams-Bashforth methods. We measure the per-sample convergence of these solvers on five pretrained models. A higher-order solver is however only useful in practice if it also reaches the distribution of converged samples with fewer function evaluations, which we measure with FrameSig-MMD. We study each solver on the ODE as trained and under inference annealing of the rotations, the inference-time modification which these models currently need to reach a competitive designability, at the cost of skewing the sampled distribution towards fewer and more regular backbone shapes. On the ODE as trained, the best of the Adams-Bashforth and exponential methods match converged samples in distribution with typically several times fewer evaluations than first-order Lie-Euler steps on the same ODE. Under inference annealing, the ODE is harder to integrate accurately for every method, and the advantage is smaller on most models. Multistep and exponential Lie group solvers therefore bring a sampling speed-up similar to the one observed for Euclidean diffusion models, though it is likely to be most beneficial upon the natural reduction or elimination of inference-time modifications as backbone models improve.


## 精读解读（中文）
### 一、研究动机
蛋白主链流匹配模型（如 FoldFlow、FrameFlow、ReQFlow）的采样需要在 Lie 群 SO(3)^N×R^{3N} 上反复评估大网络并积分 ODE，默认的一阶 Lie–Euler 采样器通常需要数百次函数评估，推理成本高。欧氏扩散与流匹配模型已广泛使用高阶求解器减少网络调用，但面向预训练主链模型的 Lie 群高阶求解器此前尚未被系统提出和比较，且实践中还需考虑这些模型常用的旋转推理退火会改变 ODE 行为。因此，本文旨在评估无需重训练的高阶 Lie 群求解器能否在样本收敛和分布意义下以更少函数评估逼近收敛样本。

### 二、技术方案（Method）
作者在五个预训练流匹配主链模型（FoldFlow-Base、FoldFlow-OT、FoldFlow-2、FrameFlow 以及以 QFlow 场作为训练场的 ReQFlow）上，将采样视为 Lie 群上的左平凡化 ODE，并比较一阶 Lie–Euler、Runge–Kutta–Munthe–Kaas 方法（RKMK-2/Heun 与 RKMK-4）、两种由欧氏指数积分器推广得到的新型指数型 Lie 群方法以及二/三阶 Lie 群 Adams–Bashforth 多步法（AB2、AB3）。由于网络使用自条件化，作者将自条件输入固定为网络在同一状态下的零输入预测 f_θ(t,g,0)，从而得到良定义的一阶 ODE 场，但每次场评估需两次网络调用。评估包括逐样本与由同一先验样本充分积分得到的收敛样本比较，以及用 FrameSig-MMD 衡量生成分布逼近收敛样本分布所需的函数评估次数；同时分别在训练场和将旋转方程中的 1/(1−t) 替换为常数 10 的推理退火场上进行测试。

### 三、结果（Result）
在训练得到的 ODE 场上，表现最好的 Adams–Bashforth 与指数型 Lie 群求解器在分布意义下匹配收敛样本时，通常比同一 ODE 上的一阶 Lie–Euler 少用数倍网络函数评估；逐样本收敛性也被用于验证这一优势。启用旋转推理退火后，ODE 对所有方法都更难精确积分，且大多数模型上高阶方法的相对优势明显缩小。不同预训练模型和不同求解器之间存在差异，但总体结论是在未退火的训练场上多步法和指数法能稳定带来采样加速。

### 四、结论（Conclusion）
研究表明，无需任何重训练，多步与指数型高阶 Lie 群求解器即可为预训练蛋白主链流匹配模型带来与欧氏扩散模型类似的数量级采样加速，并显著减少网络函数评估次数。然而，当前主链模型为获得有竞争力的可设计性往往依赖推理退火，而退火会使 ODE 更难积分、削弱高阶求解器的优势，并把生成分布推向更少且更规则的主链形状。因此，这些求解器最有益的时机是随着主链模型进步而自然减少或取消推理时修改。

### 五、方法论与关键技术细节
关键实现点包括：在乘积 Lie 群上以指数映射局部参数化 σ，将 RKMK 方法写成 σ 的向量空间积分；多步 Adams–Bashforth 需先把历史评估通过 log(g_n^{-1}g_{n−j}) 与右 Jacobian 逆变换到当前切空间；SO(3) 上 dexp 的可逆性要求单步旋转角小于一整圈，因此步长不能任意大；自条件化固定为 f_θ(t,g,0) 会增加评估成本；FrameSig-MMD 对旋转平移不变且无需预训练网络，使用 529 条 PDB 真实链和 102 条独立校准链，并由 pySigLib 计算；实验以其他先验抽取的收敛样本模拟数据分布，且未直接优化可设计性。局限性在于推理退火下加速收益缩小、计算负担因自条件化而上升，且结论依赖当前五个预训练模型与 PDB 分布。
