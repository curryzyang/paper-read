# Deep convolutional neural networks based on the special affine Fourier transform

- 区域：精读区
- 排名：6
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Radha Ramakrishnan, Amritha Varrier
- 机构：Indian Institute of Technology Madras
- 链接：[arXiv / Source](http://arxiv.org/abs/2611.34993v1) · [PDF](https://arxiv.org/pdf/2611.34993v1)

## TLDR
This paper develops deep convolutional neural networks based on the special affine Fourier transform, proves their asymptotic \(\mathcal{A}\)-translation invariance and deformation insensitivity under suitable conditions, analyzes layerwise energy propagation, and shows that a discrete SAFT-based model improves MNIST digit classification over a conventional fully connected network.

## Abstract
The aim of this paper is to investigate the deep convolutional neural networks (DCNN) associated with the special affine Fourier transform (SAFT). We show that the corresponding network can be made asymptotically $\mathcal{A}$-translation invariant by an appropriate choice of pooling factors. We further prove that the feature extractor is deformation-insensitive for $\mathcal{A}$-bandlimited functions and cartoon functions. We also study the propagation of energy through the layers. Finally, we define the discrete SAFT and apply it for the digit classification on the MNIST dataset. In particular, we evaluate the accuracy, training behavior and sensitivity of the model to the parameters of the affine transform against conventional methods.


## 精读解读（中文）
### 一、研究动机
现有深度卷积网络多基于小波、Gabor或分数阶Fourier等变换，而特殊仿射Fourier变换（SAFT）更一般，可统一涵盖Fourier变换、分数阶Fourier变换和Fresnel变换等情形。作者希望把DCNN推广到SAFT框架，系统研究其平移不变性、形变稳定性、能量传播以及在实际分类任务中的表现。

### 二、技术方案（Method）
论文先将一维SAFT通过张量积推广到n维，定义相应的A-平移、A-调制和chirp调制算子，并利用A-平移构造半离散系统，给出其成为L2框架的刻画。随后以该半离散框架、A-卷积、非线性和pooling构建SAFT-DCNN，并通过选择pooling因子分析渐近A-平移不变性；理论上讨论A-带限函数和cartoon函数的形变不敏感性及逐层能量传播。最后定义离散SAFT（DSAFT），用Haar小波生成的半离散框架C_{a/b}D_sψ进行Python实现，并将DSAFT表示用于MNIST手写数字分类训练，与常规全连接网络比较。

### 三、结果（Result）
作者证明在适当选择pooling因子时，SAFT-DCNN可渐近具有A-平移不变性；对A-带限函数和cartoon函数，特征提取器具有形变不敏感性。能量分析表明能量可在层间传播，且能量余项在相应框架逆尺度变换下对dilation变化保持不变。MNIST实验显示，基于离散SAFT的模型取得高于传统全连接网络的分类准确率，并评估了训练行为及模型对仿射变换参数的敏感性。

### 四、结论（Conclusion）
SAFT为DCNN提供了一个更一般的变换域分析框架，其网络不变性并非自动成立，而需通过pooling设计实现渐近A-平移不变。离散SAFT可作为神经网络中的有效表示机制，在MNIST分类上优于常规全连接网络，说明该推广兼具理论价值和初步实证优势。

### 五、方法论与关键技术细节
关键实现细节包括SAFT参数A={a,b,c,d,p,q}满足ad-bc=1且b≠0，n维变换由一维SAFT张量积构成；框架刻画依赖上下界C1、C2，数值实现采用由C_{a/b}D_sψ生成的半离散框架，其中ψ为Haar小波并考察不同a、b、s取值。理论分析覆盖A-带限函数、cartoon函数、scattering propagator及与可逆算子X相关的D^A_{X,p}算子；实证仅在MNIST上评估，且结论中的不变性为渐近意义，性能比较主要针对传统全连接网络。
