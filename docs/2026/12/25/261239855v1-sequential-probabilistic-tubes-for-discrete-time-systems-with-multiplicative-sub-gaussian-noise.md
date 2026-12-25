# Sequential Probabilistic Tubes for Discrete-Time Systems with Multiplicative Sub-Gaussian Noise

- 区域：精读区
- 排名：8
- 匹配度：4.5/10
- 来源：arxiv
- 作者：Daniel Owusu Adu, Zuhui Xiao, Yongxin Chen
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.39855v1) · [PDF](https://arxiv.org/pdf/2612.39855v1)

## TLDR
This paper develops two sequential probabilistic reachable-tube constructions for discrete-time nonlinear systems with multiplicative sub-Gaussian noise—a direct propagation method and a stopping-time localized AMGF method—that certify simultaneous finite-horizon reachability without a small-gain feasibility restriction, establish radius ordering and boundedness, and prove that the worst-case confidence exponent \(T/2\) is unavoidable and attained by both.

## Abstract
We study probabilistic reachable tubes for discrete-time nonlinear systems with multiplicative sub-Gaussian noise. State-dependent noise couples deviation from a nominal trajectory with future noise amplitude and can produce heavy-tailed states. We develop two sequential constructions under shared assumptions. Direct propagation uses one-step norm concentration and the triangle inequality to give a simple, transparent radius recursion. Stopping-time localized AMGF propagation uses more elaborate moment analysis to preserve quadratic propagation, yielding no larger certified radii under identical parameters. Both constructions certify simultaneous reachability at every finite horizon and confidence level without a small-gain feasibility restriction. We establish their radius ordering and sufficient finite-horizon boundedness conditions. A Gaussian multiplicative example proves that the worst-case confidence exponent $T/2$ at a fixed horizon $T$ is unavoidable and is attained by both constructions. Nonlinear multidimensional dynamics and an advertising-response model illustrate the methods' applicability,


## 精读解读（中文）
### 一、研究动机
在随机离散时间非线性系统的规划中，仅给出标称轨迹或逐时刻的单独置信区间不足以支撑安全验证，需要一条在单一高概率事件下覆盖全时域所有时刻的联合可达管。乘法次高斯噪声使噪声增益依赖状态，偏离量会与未来噪声幅值形成放大回路，即使新息是轻尾的也可能产生重尾状态偏差，导致无局部化的 AMGF 传播失效甚至矩生成函数无穷大。现有常数局部化方法需要全局自洽不等式即小增益可行性检验，该检验可能失败，因此需要不依赖小增益条件、可计算的前向递推管；广告响应模型中的比例型冲击与容量阈值检查提供了具体应用动机。

### 二、技术方案（Method）
研究系统 X_{t+1}=f_0(X_t,d_t,t)+G(X_t,t)w_t，假设漂移关于状态 L_t-Lipschitz（对输入仅连续）、增益满足线性增长界 ||G(x,t)||≤g_{0,t}+g_{1,t}||x||、噪声独立零均值且投影满足次高斯指数矩界（代理方差 σ_t²），并预先固定初始状态与输入序列，以无噪声标称轨迹 x_t 定义偏差递推 e_{t+1}=β_t(e_t)+G(x_t+e_t,t)w_t。构造两条在同一假设下的序列化管线：直接传播先用 AMGF 作工具做一步范数集中得到 ||H_k w_k||≤sqrt(K)σ_k ρ_k，再用三角不等式与对 T 步的首出概率求和（每步预算 δ/T）得到半径递推 r^{dir}_0=0、r^{dir}_{k+1}=L_k r^{dir}_k+sqrt(K)σ_k(b_k(x_k)+g_{1,k}r^{dir}_k)，其中 b_k(x_k)=g_{0,k}+g_{1,k}||x_k||、K=K_{δ/T}=K_δ+(2/ε²)log T。停时局部化 AMGF 传播则用停时（首出事件指示 1_{E_k}）沿确定性时变管截断随机噪声增益，使条件 AMGF 递推中的增益界变为确定性量，从而保留二次型传播而非线性累加，并把同一个集中不等式与并集界用于单次实现的全时域事件。

### 三、结果（Result）
在相同参数下两条构造的半径满足序关系，停时局部化构造的认证半径不大于直接构造，同时二者都不需要小增益可行性检验即可对任意有限时域 T 和任意置信水平 1−δ 给出同时可达性认证，并给出保证半径有限界增长的充分条件。高斯乘法噪声示例证明固定时域 T 下最坏置信指数 T/2 不可避免且两条构造都能达到，说明该代价是紧的而非分析松弛产物。多维非线性向量基准（包含非收缩漂移界）验证了一般性并暴露出所给方法的保守性，单变量单调广告响应模型中两条标称轨迹给出耦合可达集的经验证外近似，可直接对照销售目标与容量阈值。

### 四、结论（Conclusion）
该工作表明，对带无界状态相关增益的乘法次高斯噪声，无需小增益自洽条件也能构造可显式前向递推的、依赖标称轨迹的联合概率管，直接法以透明换保守，停时局部化法以更精细的矩分析在不增加假设下获得不更差的半径。高斯乘法示例确定了 T/2 置信指数这一本质极限，说明时域联合保证的代价不可再降；数值与广告模型示例表明方法可用于规划前的安全验证与容量评估。局限在于输入序列与初始状态需事先固定，自适应/反馈策略不在当前框架内，且认证管是相对标称轨迹的几何管、保守度随 ε 与局部化设计变化。

### 五、方法论与关键技术细节
关键实现要点包括：集中不等式给出 r=ρ sqrt(K_δ)，K_δ=(n/ε²)log(1/(1−ε²))+(2/ε²)log(1/δ)，维度 n 计入向量范数的球面平均效应，ε∈(0,1) 为确定性调节参数，δ 越小半径越大；时域联合通过 K_{δ/T}=K_δ+(2/ε²)log T 与每步首出概率 δ/T 的并集界实现，多步代价呈 log T 量级。AMGF 定义为对单位球面均匀方向的平均 Φ_λ(z)=E_ℓ exp(λ⟨ℓ,z⟩)，其条件传播引理要求 H 关于当前 σ-代数可测且 ||H||≤ρ 几乎处处、w 独立，直接法中取 H_k=1_{E_k}G(X_k,k) 以把随机增益替换为确定性界。代理量 ρ² 只是指数矩界并非真实方差，半径通过 sup 替换会丢失位置与噪声幅值的耦合，耦合并集需另做外近似；σ_k ρ_k=0 时增量几乎处处为零的退化情形需单独处理。增益线性增长假设使 b_k 依赖标称轨迹范数，从而半径依赖初始状态与输入调度；算法复杂度为线性前向递推（O(T) 步），但常数依赖维度 n 与 ε，且局部化的效果取决于时变管半径的选取与停时事件的定义。
