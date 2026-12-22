# Lyapunov-Razumikhin Functions and Uniform Partial Boundedness of Solutions with Partial Control of Prehistories

- 区域：精读区
- 排名：4
- 匹配度：4.9/10
- 来源：arxiv
- 作者：K. S. Lapin, S. V. Lapin
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31413v1) · [PDF](https://arxiv.org/pdf/2612.31413v1)

## TLDR
This paper derives a Lyapunov–Razumikhin sufficient condition for uniform partial boundedness of solutions to retarded functional-differential equations under partial control of prehistories, with corollaries yielding sufficient conditions for uniform partial boundedness and uniform boundedness.

## Abstract
In this paper, for functional-differential equations of retarded type, in terms of Lyapunov-Razumikhin functions, a sufficient condition for uniform partial boundedness of solutions with partial control of prehistories is obtained. As corollaries, in terms of Lyapunov-Razumikhin functions, sufficient conditions for uniform partial boundedness and uniform boundedness of solutions are obtained.


## 精读解读（中文）
### 一、研究动机
滞后型泛函微分方程的解有界性理论已有Yoshizawa基于Lyapunov-Krasovsky泛函的框架，而常微分方程领域已有带初始条件部分控制的部分有界性理论。论文旨在用Lyapunov-Razumikhin函数建立滞后型泛函微分方程在预历史部分控制下的一致部分有界性判据，从而同时推广上述两类理论。

### 二、技术方案（Method）
针对滞后型方程 xdot(t)=F(t,x_t)，以连续预历史空间 C([-h,0],R^n) 及范数 max 为相空间，定义解片段 x_t 和沿方程的上右导数。论文构造Lyapunov-Razumikhin函数并施加Razumikhin型条件，将当前函数值与预历史的部分分量 φ^(m) 联系起来，证明前 k 个变量 y=(x_1,…,x_k) 的一致部分有界性；再令 m=n 或 k=m=n 得到一致部分有界和一致有界的推论。

### 三、结果（Result）
论文得到预历史部分控制下一致部分有界性的充分条件Theorem 3.2，并给出两个推论Corollary 3.2和Corollary 3.3，分别对应Lyapunov-Razumikhin函数框架下的一致部分有界与一致有界判据。文中还给出一个含正常时滞的具体微分方程系统作为Theorem 3.2的应用示例；核心结论为定性充分判据，预览未提供数值指标。

### 四、结论（Conclusion）
该工作把Yoshizawa的滞后型泛函微分方程有界性理论与Lapin的常微分方程部分有界性理论统一到Lyapunov-Razumikhin函数框架中，能够处理仅控制前m个预历史分量而只要求前k个变量有界的情形。当k=m=n时可退化为经典一致有界性结论，因而具有理论推广意义。

### 五、方法论与关键技术细节
关键设定包括连续映射F满足局部Lipschitz条件以保证解存在唯一，预历史范数取最大范数，导数采用上右导数，函数类K为非降函数，指标满足1≤k≤m≤n。背景中的Lyapunov-Krasovsky定理使用b(||φ^(k)(0)||)≤V≤a(||φ^(m)||_C)且Vdot≤0等增长与耗散条件，而本文主结果改用Lyapunov-Razumikhin函数和Razumikhin条件；所得条件为充分而非必要，且预览未展示Theorem 3.2的完整显式条件与示例数值细节。
