# PINN-Based Aerodynamic Load Reconstruction and Differentiable Surrogate Modeling for Aircraft Stability Analysis

- 区域：精读区
- 排名：3
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Zhen Zhang, Shanqing Liu, Jérôme Darbon, George Em Karniadakis, Arjuna Flenner, Matt Vacanti
- 机构：Brown University, GE Aerospace
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.15564v1) · [PDF](https://arxiv.org/pdf/2612.15564v1)

## TLDR
This paper presents a trajectory-based framework that uses a physics-informed neural network to reconstruct aerodynamic loads from maneuver data, trains a differentiable neural-network surrogate for global force/moment prediction, and exploits its Jacobians to perform trim and linear stability analysis across flight conditions, demonstrated on a simulated F-16.

## Abstract
Conventional aerodynamic modeling and stability assessment often rely on point-by-point flight testing, which is costly and provides only local information near selected operating conditions. This work presents a trajectory-based framework for global aerodynamic modeling and stability analysis from maneuver data. Aerodynamic forces and moments are first approximated along individual trajectories using a physics-informed neural network constrained by the six-degree-of-freedom flight-dynamics equations. These approximated loads are used to train a global neural-network surrogate model that estimates a mapping from flight states, control inputs, and atmospheric variables to aerodynamic forces and moments. We use the differentiability of the surrogate model to compute local Jacobians and perform trim and linear stability approximation over a broad range of flight conditions. We use JSBSim to demonstrate the procedure on a simulated F-16 aircraft, and validate the linearized stability predictions against independent nonlinear free-response simulations, which confirm the recovered phugoid frequency and damping within the training envelope. Compared with recently explored Gaussian process models for accelerated flight testing, the neural-network surrogate delivers higher accuracy and superior scalability. The results highlight the potential of trajectory-based aerodynamic reconstruction and differentiable surrogate modeling as an efficient complement to traditional flight-test methodologies.


## 精读解读（中文）
### 一、研究动机
传统气动建模与稳定性评估依赖逐点飞行试验，成本高且只在选定工作点附近提供局部信息；随着状态、控制和大气变量维度增加，构建全包线局部模型负担显著。本文旨在利用机动轨迹数据实现全局气动建模，并复用可微代理模型进行稳定性分析。

### 二、技术方案（Method）
以JSBSim F-16机动数据为输入，记录位置、速度、姿态、角速率、舵面控制和密度；先对每条轨迹用受六自由度飞行动力学方程约束的PINN反演隐藏的气动力/力矩时间历程，利用完整时序（含非平衡与瞬态段）而非仅配平点。再将重建载荷作为监督，训练全局神经网络代理，学习从约化状态z=[u,v,w,p,q,r]、控制uc=[δe,δa,δr]和密度ρ到六个气动系数(CX,CY,CZ,Cl,Cm,Cn)（进而得到力/力矩）的映射。随后把该可微代理嵌入飞行器运动方程，在配平点（平飞与协调转弯）用自动微分求局部Jacobian，对姿态增广的九状态ξ=(ν,ω,Φ)线性化并做特征值/模态分析。最后用独立非线性自由响应仿真校验线性化稳定性预测。

### 三、结果（Result）
在JSBSim F-16算例中，该流程能在平飞和协调转弯等广泛条件下完成配平与局部稳定性近似，识别局部稳定/不稳定模态；线性化预测与独立非线性自由响应仿真对比，在训练包线内复现了长周期模态的频率与阻尼。与近期用于加速飞行试验的高斯过程模型相比，神经网络代理取得更高精度和更好可扩展性。

### 四、结论（Conclusion）
结果表明，基于轨迹的PINN气动载荷重建与可微神经网络代理可形成端到端框架，从机动数据获得全局力/力矩模型并直接用于配平与线性稳定性分析。该方法可作为传统逐点飞行试验方法的高效、可扩展补充，尤其适合在较大飞行包线内快速筛选稳定性特征。

### 五、方法论与关键技术细节
关键实现是把气动响应对惯性位置和姿态的依赖消去，仅用约化状态、舵面和密度作为代理输入；气动力/力矩通过动压、参考面积、翼展和平均气动弦长由六个系数无量纲化。PINN以六自由度Newton-Euler方程残差为物理约束反演潜载荷，代理模型则用重建载荷监督训练，并依靠自动微分提供Jacobian，无需有限差分。局限包括未建模风、仅保留大气密度作为环境变量、Euler角运动学要求cosθ≠0，且验证限于JSBSim仿真F-16及训练包线内；文摘未给出具体损失权重、网络超参数和复杂度数值。
