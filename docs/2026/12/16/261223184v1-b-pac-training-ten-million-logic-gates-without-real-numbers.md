# B-PAC: Training Ten Million Logic Gates Without Real Numbers

- 区域：精读区
- 排名：4
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Huzi Cheng, Thomas Weber, Xiaodong Ren, Xiaoyu Cheng, Jiachen Zhao
- 机构：Transfinis Quantum AI
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.23184v1) · [PDF](https://arxiv.org/pdf/2612.23184v1)

## TLDR
B-PAC is a floating-point-free method that trains logic gate functions and wire connections directly in {0,1}, scaling to 10.24M gate slots with dramatically lower memory than continuous relaxation while enabling zero-DSP on-chip FPGA learning.

## Abstract
Logic gate networks run fast at inference with multiplier-free bitwise operations, yet training them typically relies on floating-point optimization. Continuous relaxations can require tens of gigabytes of memory at million-gate scale, whereas many existing discrete $\{0, 1\}$ methods either use a single gate primitive or have been demonstrated only on circuits with a few thousand gates. We present \textbf{\method}\anon{\codefootnote}{} (\textbf{B}oolean \textbf{P}ropagation, \textbf{A}ccumulation, and \textbf{C}onsolidation), a method that learns gate functions and wire connections directly in $\{0, 1\}$ without floating-point weights. Each step propagates exact bit-flip effects (preserving co-flips across reconvergent paths and reducing to an $O(D)$ reverse \texttt{AND} sweep on single-wire spines), scores candidate edits in closed form from four truth-table buckets, and consolidates edits on a fixed holdout split. Using scalar loss differences at the output, in-memory \method trains $10.24\text{M}$ deep gate slots to $58.64\%$ on CIFAR-10 in $1.9\text{ GB}$ of GPU memory (versus $59.61\%$ and $12.0\text{ GB}$ for $200$-epoch continuous relaxation), while raw-image streaming lowers peak GPU memory to $56\text{ MB}$ at $57.45\%$ accuracy. Allocating slots to four-layer width reaches $30.80\%$ on CIFAR-100 at $10.24\text{M}$ slots (versus $30.60\%$ for relaxation) and retains $10.84\text{M}$ active LUT-2 gates after pruning in $2.1\text{ GB}$. Replacing scalar loss differences with binary margin masks eliminates floating-point arithmetic ($54.45\%$ streaming at $10.24\text{M}$ slots), enabling a zero-DSP FPGA trainer that learns $1{,}000$-gate MNIST circuits on-chip to $92.85\%$ accuracy in $7.1\text{ s}$.


## 精读解读（中文）
### 一、研究动机
逻辑门网络推理时可用无乘法器的按位运算高速运行，但训练通常依赖浮点优化；连续松弛在百万门规模下需要数十GB显存，而现有离散{0,1}方法多局限于单一门原语或仅数千门电路。因此需要一种直接在{0,1}中学习门函数和连线、可分片扩展到千万门且适合片上训练的方法。

### 二、技术方案（Method）
B-PAC将电路表示为整数连线索引E和4位LUT-2真值表T，无浮点权重；每步先做精确的位翻转传播，用布尔差分公式保留重汇聚路径上的共翻转项，并在单线脊结构上化为O(D)反向AND扫描。随后从四个真值表桶闭式累计候选门函数与输入线编辑的评分，再在固定留出集上按条带顺序合并编辑，使后续门组看到更新后的类别投票。深层采用左输入隐式的打包表示，并通过束内兄弟通道允许学习特征交互，配合Proj_A初始化避免深层信息丢失。

### 三、结果（Result）
在10.24M深度门槽的CIFAR-10上，内存内训练达到58.64%，峰值GPU显存1.9GB，而200轮连续松弛为59.61%、12.0GB；原始图像流式训练将峰值显存降至56MB并达到57.45%。CIFAR-100上将槽位分配给四层宽度达到30.80%，略高于连续松弛的30.60%，剪枝后仍保留10.84M个有效LUT-2门且占用2.1GB。用二值间隔掩码替代标量损失差后完全消除浮点运算，流式训练为54.45%，并实现零DSP的FPGA片上训练，在1000门MNIST电路上以7.1秒达到92.85%。

### 四、结论（Conclusion）
B-PAC的核心贡献是证明逻辑门网络可以在无浮点权重条件下，以精确位翻转传播、桶式闭式评分和留出集合并直接学习门函数与连线，并在10.24M门规模上以远低于连续松弛的显存达到接近精度。其纯整数读出与流式训练还使零DSP FPGA片上学习成为可能，但纯二值变体存在精度折中，且方法依赖束状/脊结构和固定留出集等离散搜索约束。

### 五、方法论与关键技术细节
关键点是以LUT-2真值表桶而非浮点梯度表示信用，以精确共翻转传播修正F2-RDA在线性规则下漏掉的交互项，并在固定留出集上顺序验证条带编辑以避免投票碰撞；电路采用拓扑序整数索引、4位真值表和可选束通道，首层排除常量门、深层排除忽略左输入的四种门，深层默认Proj_A直通。读出可用输出端标量损失差或纯二值间隔掩码，后者消除浮点运算但精度下降。实验覆盖CIFAR-10/CIFAR-100、10.24M门槽、内存内与原始图像流式、剪枝后有效门统计以及FPGA片上MNIST训练。局限包括纯二值变体相对标量损失差有精度损失，离散顺序合并依赖固定留出集，且千万门级训练仍需特定束状/脊结构约束而非任意稠密DAG。
