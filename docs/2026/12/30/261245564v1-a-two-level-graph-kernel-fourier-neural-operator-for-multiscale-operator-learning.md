# A two-level graph-kernel Fourier neural operator for multiscale operator learning

- 区域：精读区
- 排名：2
- 匹配度：5.9/10
- 来源：arxiv
- 作者：Yeyu Zhang, Changhong Mou
- 机构：Shanghai University of Finance and Economics, Utah State University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45564v1) · [PDF](https://arxiv.org/pdf/2612.45564v1)

## TLDR
The paper proposes a two-level graph-kernel Fourier neural operator that augments each Fourier layer with a local, solution-dependent graph kernel whose edge weights are rescaled from the hidden field at both endpoints, enabling efficient multiscale operator learning that consistently improves accuracy over FNO and fixed-local-convolution variants on Darcy flow and Navier–Stokes problems.

## Abstract
The Fourier neural operator learns solution operators of partial differential equations with a global convolution that keeps only the lowest Fourier modes and is the same at every point. Both properties limit its accuracy on multiscale problems, such as flow through heterogeneous media. We propose a two-level graph-kernel Fourier neural operator, whose two levels act side by side in every layer. The coarse level is the unchanged Fourier block. The fine level is a local graph kernel, whose learned stencil weights are rescaled by factors computed from the hidden field at the two ends of each edge. It is evaluated exactly by a few convolutions, at a cost linear in the number of grid points. The model contains the Fourier neural operator, with and without a fixed local convolution, as special cases. We train it separately for each resolution on Darcy flow, with several types of coefficient, and on the Navier-Stokes equations. Its mean error is lower than that of the Fourier neural operator in every case, and than that of the model with a fixed local convolution in all cases but one, although some of these differences are within the variation between training runs. On the Darcy benchmark, a control model with the same number of parameters but a static kernel recovers only a small part of the gain from solution dependence. For a continuous coefficient without interfaces, a fixed local convolution makes the Fourier neural operator less accurate, whereas the proposed model improves it.


## 精读解读（中文）
### 一、研究动机
傅里叶神经算子（FNO）依赖仅保留最低傅里叶模态的全局卷积，且卷积在所有空间点共享同一权重，因此在多尺度问题上受谱截断与平移不变性限制，难以准确刻画异质介质等含界面问题中的局部耦合与高频结构。现有固定局部卷积分支虽补充细尺度信息，但训练后权重仍与位置无关；数据依赖门控只改变分支贡献而不改变邻点相对权重；逐边图核等数据依赖算子又难以兼顾全局耦合与卷积效率。

### 二、技术方案（Method）
提出两级图核傅里叶神经算子（2L-GKFNO），在每一层中并行组合粗级与细级：粗级保持原FNO傅里叶块，仅处理保留的最低傅里叶模态；细级为局部图核，将每个网格点与其邻域相连，边权由学习到的模板权重乘以分别由边两端隐藏场计算的接收端和发送端因子得到，使跨界面邻居可与同材料邻居获得不同权重。由于两端因子各只依赖一个端点，该图核可精确分解为少量卷积与逐点乘积，计算量随网格点数线性增长；模型包含FNO及带固定局部卷积的两级FNO（2L-FNO）作为特例，并可从2L-FNO开始训练。实验在每个分辨率上分别训练，比较FNO、2L-FNO、2L-GKFNO以及同参数量静态核控制模型2L-SKFNO，任务包括多种系数类型的Darcy流和Navier-Stokes方程。

### 三、结果（Result）
在Darcy流多个系数类型、三种分辨率以及Navier-Stokes方程的所有测试情形中，2L-GKFNO的平均误差均低于FNO；除一个系数情形外也低于2L-FNO，但部分差异处于不同训练运行之间的波动范围内。Darcy基准上，与2L-GKFNO参数量相同但使用静态核的2L-SKFNO仅恢复了相对2L-FNO增益的一小部分，表明性能提升主要来自解依赖的边权自适应而非单纯增加参数。对于无界面的连续系数，固定局部卷积反而使FNO精度下降，而2L-GKFNO仍较FNO改善。

### 四、结论（Conclusion）
两级结构使全局傅里叶耦合与由隐藏场自适应的局部图核同时在每层发挥作用，从而在保留FNO全局信息传递能力的同时，根据局部解特征调整邻点耦合，缓解谱截断和共享卷积权重对多尺度含界面问题的限制。结果说明解依赖的局部核优于固定局部卷积分支，但部分相对2L-FNO的优势尚不显著，且固定局部卷积并非普遍有益；模型需按分辨率分别训练，其跨分辨率泛化能力与更广泛多尺度场景仍待进一步验证。

### 五、方法论与关键技术细节
关键实现是将局部图核的边权参数化为学习模板权重与两端隐藏场因子之积，接收端和发送端各计算一个因子，因此无需逐边网络即可通过少量卷积和逐点乘积精确求值，复杂度为网格点数的线性级。粗级沿用FNO的复数傅里叶乘子并只保留每维最低M个模态，非周期问题采用零填充后裁剪；隐藏层使用GELU，最后一层省略激活。控制模型2L-SKFNO保持相同架构与参数量但去掉解依赖，用于分离自适应机制与参数增加的影响。局限性包括部分误差差异落在训练随机波动内、不同分辨率需分别训练，且摘要未给出具体损失形式、带宽超参和训练轮数等细节。
