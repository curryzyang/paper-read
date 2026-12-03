# Automatic Discovery and Exact Certification of Lyapunov Functions for Homogeneous Sliding-Mode Algorithms

- 区域：精读区
- 排名：2
- 匹配度：5.3/10
- 来源：arxiv
- 作者：Martin Zapf, Jaime A. Moreno, Martin Horn
- 机构：Siemens Healthineers AG, Graz University of Technology, Universidad Nacional Autónoma de México
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.02656v1) · [PDF](https://arxiv.org/pdf/2612.02656v1)

## TLDR
The paper presents a framework that automatically discovers generalized-form Lyapunov functions for homogeneous sliding-mode algorithms via a sum-of-squares program over a gain box and certifies them exactly in rational arithmetic, yielding the first finite-time stability proofs for Levant’s second- and third-order differentiators at standard tunings as well as new Lyapunov certificates for twisting, PID-like sliding-mode, super-twisting, and continuous twisting algorithms.

## Abstract
We present a framework that finds Lyapunov functions for homogeneous sliding-mode algorithms automatically and certifies them in exact arithmetic. The candidates are generalized forms whose terms are drawn from a library derived from the vector field. One sum-of-squares program designs the function for a whole box of gains, and an exact rational check turns the numerical solution into a stability proof for every gain in the box and every measurable disturbance up to a given bound. To our knowledge, the framework gives the first proof that Levant's differentiator of orders two and three is exact in finite time at its standard tunings, which had been checked only by simulation. It also gives an explicit continuously differentiable Lyapunov function for the twisting algorithm that, at the chosen gains, covers every disturbance bound for which the algorithm is stable, and a Lyapunov proof that the PID-like sliding-mode controller is finite-time stable at a published gain set and its design disturbance bound. Further certificates cover super-twisting and continuous twisting.


## 精读解读（中文）
### 一、研究动机
齐次滑模控制与微分器能精确补偿有界匹配扰动并有限时间收敛，但给定增益下的收敛性通常依赖Lyapunov函数；现有函数多靠手工选取项，常一次只覆盖一个算法或一组增益，导致实践中常用调参（尤其Levant二阶/三阶微分器标准调参）缺乏严格证明。本文动机是自动构造并精确验证覆盖整盒增益与扰动界的Lyapunov函数，把数值SOS设计转化为可机检的稳定性证明。

### 二、技术方案（Method）
输入为满足齐次性与有理系数假设的闭环向量场 f(x;λ)=g0+Σλj gj、膨胀权重 r、有理角点增益盒 B 与扰动界 δ0；先将Filippov微分包含按2^n个正交象限处理。由向量场指数自动导出变量替换 x_i=s_i y_i^{μ_i}（μ为提升）和有限广义形式项库（有符号/绝对幂乘积），在该库上建立一个SOS/半定规划，对增益盒内所有增益统一设计候选V的系数；随后对SDP数值解在每个象限的关联形式与Gram矩阵上做有限次有理算术检查，将数值误差吸收到正性裕度中，从而证明V正定且沿Filippov包含严格递减。若精确检查通过，即得到覆盖盒内每个增益和每个|δ(t)|≤δ0的可测扰动的严格Lyapunov证书。

### 三、结果（Result）
框架给出据作者所知首个证明：Levant二阶和三阶微分器在其标准调参下有限时间精确收敛；此前仅有仿真/一阶super-twisting的后期证明。还为twisting算法给出显式连续可微Lyapunov函数，在所取增益下覆盖该算法稳定的所有扰动界；并证明PID-like滑模控制器在已发表增益集和设计扰动界下有限时间稳定。另给出super-twisting与continuous twisting的证书。

### 四、结论（Conclusion）
该工作把广义形式+SOS的自动构造与有理精确认证结合，使数值求解结果成为整盒增益和给定扰动界上的严格稳定性证明，而非单点数值证据。它弥补了手工Lyapunov函数难以覆盖常用调参的缺口，并为滑模算法标准增益的严格验证提供通用流程。其证明强度取决于齐次性/有理系数等假设和精确检查是否通过。

### 五、方法论与关键技术细节
关键点包括：广义形式需 admissible（有符号因子指数≥1，绝对因子指数为0或>1），取次数m>max r_i保证连续可微与对角正定项；提升取μ=k r时每个项变为多项式，V正定等价于2^n个关联形式在非负正交象限除原点外为正。SOS证书采用偶次形式的Gram矩阵Q⪰0并带ε裕度，精确认证把SDP数值误差纳入有理正性裕度，有限次检查覆盖整个增益盒；无理增益用有理区间括住，扰动以区间[-δ0,δ0]进入Filippov包含。限制/成本是：方法依赖向量场的齐次性和有理系数结构，候选项库由向量场指数生成，SOS/Gram矩阵规模及2^n象限检查随状态维数和次数增长，且只有精确检查通过时才构成证明。
