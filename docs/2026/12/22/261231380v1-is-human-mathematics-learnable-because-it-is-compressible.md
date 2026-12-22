# Is Human Mathematics Learnable Because It Is Compressible?

- 区域：精读区
- 排名：7
- 匹配度：4.3/10
- 来源：arxiv
- 作者：Masahito Yamazaki
- 机构：University of Tokyo, RIKEN
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.31380v1) · [PDF](https://arxiv.org/pdf/2612.31380v1)

## TLDR
Training about 12,000 mostly small transformers on controlled synthetic math tasks, this paper finds that the compressibility of human mathematics—especially the explicit reuse of intermediate definitions and lemmas—mainly helps when data are scarce and can improve learning of hard high-weight coordinates and novel compositions, suggesting that stating reusable intermediate results in training data may help neural networks learn mathematics.

## Abstract
Human mathematics uses definitions and lemmas to state long formal deductions concisely. We ask whether this compressibility helps neural networks learn mathematics, training about 12,000 networks, mostly small transformers, on synthetic tasks. (1) At fixed entropy, excess loss on flat controls is up to 34 times that on hierarchical corpora for small training sets. (2) In group word problems, growth degree and the number of possible answers predict sample complexity poorly; among nilpotent groups, higher nilpotency class generally requires more data in models with 0.8M to 85M parameters. (3) In UT_4, a model trained to predict the lower-weight coordinates learns the highest-weight coordinate more reliably, even when it predicts that coordinate first; given them as input instead, it needs eight times as many examples at L=8. (4) In a synthetic corpus calibrated on Mathlib's dependency graph, training on intermediate statements lowers the negative log-likelihood of novel compositions by up to 36%; at 25M parameters the gain is less consistent. Stating reusable intermediate results in training data may therefore help models learn mathematics.


## 精读解读（中文）
### 一、研究动机
人类数学通过定义、引理和定理把很长的形式推导压缩成短表达。本文追问这种可压缩性以及训练语料中显式给出可复用中间结果，是否能帮助神经网络更省数据地学习数学，这对理解大语言模型如何学习形式数学也相关。

### 二、技术方案（Method）
作者从零训练约1.2万个网络（多数为小型Transformer，并测试0.8M至85M参数规模），在三个具有真值的受控合成测试平台上开展实验。其一，由宏库生成层级语料，并与在精确熵、码字长度和码字频率上匹配的平坦对照比较，考察不同描述长度下的超额损失。其二，构造群词问题，将生成元字符串映射为群元素，比较不同增长度、幂零类、输出坐标以及等式分类任务，并用随机游走回报概率证明记忆型学习器的下界、估计有限长度覆盖基线。其三，构建按Mathlib依赖图校准的合成链式语料，比较训练数据是否包含中间陈述、是否对部件使用随机重命名时，模型对新组合的预测表现；训练采用固定步数和早停两类协议，以样本复杂度N*、超额交叉熵、贪婪顶层坐标准确率与负对数似然评估。

### 三、结果（Result）
在固定熵下，小训练集的平坦对照超额损失最高可达层级语料的34倍，且差距随深度扩大，但随着样本量增加两者都趋近源熵，因此复用主要缓解少数据瓶颈而不改变极限。群词问题中，增长度和可能答案数不能很好预测样本复杂度；在所比较的幂零群中，幂零类越高通常需要越多数据，呈现Z^6<H_3<UT_4<UT_5的顺序。UT_4中同时监督低交换子权重的坐标会使最高权重坐标更可靠地被学到，即使模型先预测顶层坐标；把低层作为输入帮助较小，在L=8时需要约8倍样本。按Mathlib依赖图校准的合成语料中，加入中间陈述可使新组合的负对数似然最高降低36%，但在25M参数下收益不够一致。

### 四、结论（Conclusion）
结果支持修正后的假设：数学可学习既因为其具有由可复用部件构成的短描述，从而在数据稀缺时降低样本需求，也因为数学语料明确陈述了可复用的中间定义和引理，从而帮助模型学习高权重坐标及新组合。训练数据中是否显式给出可复用中间结果，可能是提升模型数学学习效率的重要设计因素。

### 五、方法论与关键技术细节
方法关键点包括：层级语料与平坦对照在精确熵、码字长度和频率上严格匹配，以隔离复用结构本身；对仅记忆答案的学习器证明了随群增长度d和词长L变化的L^{d/2}量级下界，但Transformer并未遵循该界，且有限长度覆盖基线也不能解释样本复杂度。局限在于沿UT_n比较时幂零类与生成元数、输出坐标数共同变化，因此结果只是所比较群之间的排序而非幂零类的一般因果依赖；UT_4中线性探针虽能部分恢复权重2层，但其因果作用未检验，顶层单目标训练的成功率随随机种子变化。Mathlib校准语料仍远浅于真实Mathlib，且25M参数下大样本量时增益不一致；多数模型不超过5M参数，词长L≤32，结果依赖容量、拟合长度范围与训练协议，早停协议下某些大N配置的N*可比固定步数协议高2至2.5倍。
