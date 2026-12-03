# SympNO: Intrinsic structure-preserving symplectic neural operator for Hamiltonian PDEs

- 区域：精读区
- 排名：1
- 匹配度：5.7/10
- 来源：arxiv
- 作者：Weijun Zhang, Chenyu Zeng, Jitong Zhu, Daniel Zhengyu Huang, Pengzhan Jin
- 机构：Peking University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02462v1) · [PDF](https://arxiv.org/pdf/2612.02462v1)

## TLDR
SympNO is an intrinsically symplectic neural operator that extends G-SympNet with FNO-style functional gradient modules to learn Hamiltonian PDE flow maps while preserving symplecticity, with proven approximation guarantees and better one-step and long-time prediction accuracy than G-SympNet, FNO, and SNO on several Hamiltonian PDE benchmarks.

## Abstract
We propose an intrinsically structure-preserving symplectic neural operator for learning the flow maps of Hamiltonian PDEs. Conventional symplectic neural networks, such as G-SympNet, preserve symplecticity by composing maps that alternately update either the coordinate or the momentum variable using the gradient of a scalar potential. Originally designed for finite-dimensional Hamiltonian ODEs, G-SympNet performs poorly in our experiments when applied to spatial discretizations of Hamiltonian PDEs. To accommodate mappings between infinite-dimensional function spaces, we extend the G-SympNet construction into an operator setting by replacing the finite-dimensional gradient module in each symplectic shear map with an FNO-style functional gradient module, and refer to the resulting symplecticity-preserving neural operator architecture as SympNO. We further prove that SympNO can approximate the fixed-time flow maps of autonomous Hamiltonian PDEs to arbitrary accuracy under certain assumptions. The numerical experiments on Hamiltonian PDEs, including the wave equation, the Klein--Gordon equation, and the Schrödinger equation, show that SympNO outperforms G-SympNet, FNO, and another recent symplectic neural operator (SNO) in terms of both one-step and long-time prediction accuracy.


## 精读解读（中文）
### 一、研究动机
传统辛神经网络如 G-SympNet 主要面向有限维 Hamiltonian ODE，通过标量势梯度构造交替剪切映射来保持辛结构；但将其直接用于 Hamiltonian PDE 的空间离散时表现较差，因为目标是学习无限维函数空间之间的流映射。PDE 神经算子在自回归长时预测中会累积单步误差，因此需要既能在函数空间工作、又由结构内在保证辛性的算子模型。

### 二、技术方案（Method）
SympNO 在 Hilbert 相空间 X×X 上构造：用标量泛函梯度的上、下辛剪切映射交替更新坐标 q 与动量 p，并将多层剪切复合为固定时间步 τ 的流映射。为适配函数空间，作者把 G-SympNet 的有限维梯度模块替换为 FNO 风格泛函梯度模块 gθ(v)=K*[a⊙σ(Kv+b)]，其中 K 是含 Fourier 分析/空间参数化的算子、K* 是其精确 Hilbert 伴随，使模块对应某标量势的泛函梯度并保持 Hessian 自伴。训练使用相隔 τ 的状态对学习 z_{n+1}=Ψ^τ(z_n)，推理时反复复合该算子进行自回归长时预测。

### 三、结果（Result）
理论方面，论文证明功能梯度模块可在紧集上一致逼近连续变分梯度，并进一步证明有限深度 SympNO 在若干假设下可一致逼近足够光滑、全局定义的自治 Hamiltonian PDE 的固定时间流映射。实验在一维线性波、线性薛定谔、非线性 Klein-Gordon 和二维非线性波四个周期 Hamiltonian PDE 基准上进行；与 G-SympNet、SNO、FNO 和 residual FNO 相比，SympNO 在所有四次长时 rollout 中终端相对状态误差最小，最大相对 Hamiltonian 偏差也最小，且单步与长时预测精度均更优。

### 四、结论（Conclusion）
结果表明，把 G-SympNet 的辛剪切构造推广为 FNO 风格函数空间梯度模块，可在不依赖后处理投影的情况下获得内在保辛的神经算子，并改善 Hamiltonian PDE 的单步与长期预测稳定性。该工作为保结构神经算子提供了从变分梯度逼近到 Hamiltonian 流映射逼近的理论支撑，并在多类周期 Hamiltonian PDE 上验证了相对现有辛算子与非辛算子的优势。

### 五、方法论与关键技术细节
关键实现是每个剪切模块使用 FNO 风格分析算子 K 与其精确伴随 K*，配合可学习向量 a、b 和 C1 激活 σ，模块形式对应势函数 Eθ(v)=Σ a_j φ((Kv)_j+b_j) 且 φ'=σ，因此辛性由结构内在保证。理论保证依赖光滑性、全局定义流和紧集一致逼近等假设，实验局限于周期域和固定时间步长的状态对监督学习；长期复合误差仍可能累积，具体损失权重、网络宽度、层数及谱截断等超参需参考正文附录。
