# Partial backpropagation for efficient neural network training and adaptation

- 区域：精读区
- 排名：7
- 匹配度：4.4/10
- 来源：arxiv
- 作者：Osmar Pinto Neto
- 机构：California State University San Marcos
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11777v1) · [PDF](https://arxiv.org/pdf/2612.11777v1)

## TLDR
Partial backpropagation can meaningfully reduce neural network training and adaptation time—for example, loss-gated partial backpropagation with Adam moment continuation saved 10.24% on CIFAR-10 ResNet-18 within a 1-point accuracy margin, and prefix freezing saved 34.96% on Oxford-IIIT Pet within a 0.30-point margin—but its practical value is highly context-dependent and can fail accuracy criteria under other update schedules and settings.

## Abstract
Omitting gradients from early network layers can reduce computation, but the resulting time savings depend on how omitted updates affect learning. We examined how update scheduling, optimizer-state treatment, and execution conditions influenced this tradeoff across convolutional neural network (CNN) and Vision Transformer (ViT) training and adaptation. In a prespecified nine-seed CIFAR-10 ResNet-18 confirmation, loss-gated partial backpropagation with Adam moment continuation (LGPB-MC) reduced training time by 10.24% relative to full Adam, with an accuracy difference of -0.548 percentage point within the 1.0-point noninferiority margin. CNN controls favored continuing prefix motion over freezing by 0.577 point; offline rate-matched schedules remained competitive. In a 300-epoch ViT experiment, loss gating incurred a 14.705-point accuracy deficit, compared with 1.227 points for matched periodic selection at comparable time savings. During five-epoch adaptation of trained ViT checkpoints, periodic updates saved 19.69-20.84% of complete time beyond optimized bfloat16 (BF16) execution, although one of two sources exceeded the 0.30-point accuracy screen. A prespecified Oxford-IIIT Pet evaluation used an ImageNet-pretrained ResNet-18, 24 fresh adaptation seeds, and an untouched official test set. Primary periodic-r4 refreshing saved 25.83% but failed the accuracy criterion (-0.558 point). Secondary prefix freezing saved 34.96%, with an accuracy difference of -0.114 point (95% CI -0.262 to +0.035), meeting the joint quality/time criterion. Partial backpropagation therefore provided useful savings under specific conditions; its practical value depended on the update policy and the training or adaptation setting.


## 精读解读（中文）
### 一、研究动机
省略网络早期层梯度虽能减少反向计算，但实际节省的时间取决于被省略更新如何影响学习，包括更新调度、优化器状态处理和执行条件。作者希望在CNN与ViT的训练和适应场景中，检验部分反向传播何时能在预设精度范围内缩短训练或适应时间。

### 二、技术方案（Method）
将网络参数分为早期前缀和其余后缀，后缀每次更新都计算当前梯度；核心方法LGPB-MC用前向已得损失相对指数滑动平均的损失门控决定是否省略前缀梯度，衰减系数ρ=0.95，当前一更新为完整更新且当前损失不高于旧参考时执行部分更新，且每次部分更新后必接一次完整更新。部分更新时对前缀显式传入零梯度以延续Adam一阶和二阶矩及更新计数，并与冻结前缀、位移重放、周期更新和离线速率匹配调度对照。实验覆盖CIFAR-10 ResNet-18-GN九种子确认、六块ViT 300轮从头训练、已训练ViT检查点五轮适应，以及Oxford-IIIT Pet上ImageNet预训练ResNet-18的24个新种子15轮迁移适应，报告配对精度差和实测墙钟时间。

### 三、结果（Result）
CIFAR-10九种子确认中，LGPB-MC相对完整Adam缩短训练时间10.24%，精度差为-0.548个百分点，落在1.0个百分点非劣性边界内；CNN对照中延续前缀动量比冻结平均高0.577个百分点。ViT从头训练300轮时，损失门控在相近时间节省下精度差为-14.705个百分点，而匹配周期选择仅-1.227个百分点；已训练ViT五轮适应中，周期更新在优化BF16执行之外再节省19.69%至20.84%的完整时间，但两个来源之一超过0.30个百分点精度筛查。Pet预注册评估中，周期r4节省25.83%但精度差-0.558个百分点未达标，前缀冻结节省34.96%，精度差-0.114个百分点（95% CI -0.262至+0.035），满足联合质量与时间标准。

### 四、结论（Conclusion）
部分反向传播只在特定更新策略和训练或适应设置下带来可用节省，不能视为普遍等价于完整反向传播的加速方案。其实际价值取决于前缀更新策略、优化器状态语义、架构与预训练/迁移设定，需以实测时间和预设精度边界共同评价。

### 五、方法论与关键技术细节
关键实现包括：ResNet-18前缀为stem和第一残差阶段，约占1.34%参数；Pet前缀为stem、layer1和layer2，占6.10%可训练参数；ViT从头训练省略前2/6块，已训练ViT适应省略3/6块。LGPB-MC使用ρ=0.95损失参考、Adam β1=0.9、β2=0.999，显式零梯度使前缀矩继续衰减并推进优化器年龄，而未定义梯度会暂停参数、矩、年龄和权重衰减；周期调度不做损失校准。实验采用配对种子、共享权重与数据流、排除预热时间的墙钟计时，执行侧使用BF16自动混合精度、FP32主参数与优化器矩、显式FP32交叉熵、fused AdamW、channels-last且无编译，RTX 5080、PyTorch 2.11.0、CUDA 12.8。局限是架构、初始化、预训练、数据集和训练预算未独立变化，无法识别单一因果因素；0.30个百分点筛查和固定前缀策略较敏感，离线速率匹配控制依赖参考省略profile，结论外推需谨慎。
