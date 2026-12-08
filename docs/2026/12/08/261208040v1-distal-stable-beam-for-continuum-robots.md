# Distal-Stable Beam for Continuum Robots

- 区域：精读区
- 排名：10
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Ryoichi Saito, Yuya Tanaka, Yasutaka Nakashima, Motoji Yamamoto, Ayato Kanada
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.08040v1) · [PDF](https://arxiv.org/pdf/2612.08040v1)

## TLDR
The paper presents a passive Distal-Stable Beam—two parallel rods plus one convergent rod constrained by guide disks—that combines intermediate compliance with distal stability, showing less than 1° end-to-end direction change under a 1.25-kg load and a 15.8-fold stiffness contrast, enabling an actuated continuum robot to extend and bend while preserving distal pose without active stiffness modulation.

## Abstract
Continuum robots offer compliance for interaction in constrained environments, but deformation of their compliant bodies under external loads can cause substantial distal pose errors. Existing approaches to increasing distal stiffness primarily address loads applied at the tip, while the response of the distal pose to loads acting on the compliant intermediate section has received less attention. This paper presents the Distal-Stable Beam, a passive structure designed to combine intermediate compliance with distal stability through geometric coupling among two parallel rods and one convergent rod constrained by guide disks. Geometric analysis establishes distal orientation preservation under ideal rod-length constraints and derives a bound on the change in the base-to-tip direction, identifying conditions for approximately straight-line tip motion. A linearized static model incorporating the finite axial rigidity of the rods predicts the stiffness distribution along the beam. Motion capture experiments with initially straight and pre-curved configurations showed that the end-to-end direction changed by less than 1$^\circ$ under a 1.25-kg load applied at different locations. Measured stiffness ranged from 0.20 N/mm in the intermediate region to 3.17 N/mm near the distal end, yielding a 15.8-fold stiffness contrast. Finally, an actuated continuum robot incorporating this structure demonstrated extension and bending while retaining distal stability without active stiffness modulation.


## 精读解读（中文）
### 一、研究动机
连续体机器人虽具顺应性，但在外部载荷下柔性体变形会造成显著末端位姿误差，尤其当载荷作用于中间柔性段时，末端朝向与位置稳定性仍缺乏结构层面的被动解决方案。现有变刚度机构需要额外驱动或切换时间，且会削弱非预期接触时的被动顺应性，因此需要一种无需主动调刚、兼顾中间柔顺与末端稳定的结构。

### 二、技术方案（Method）
提出由两根平行杆和一根汇聚杆组成、经固定间距导向盘约束的被动 Distal-Stable Beam，以参考曲线和法向偏移建立三杆几何模型，并由杆长约束推导末端朝向不变性与基-尖方向变化上界。数值上以截断傅里叶级数参数化曲率，用 SVD 求满足两个积分约束的变形方向并扫描变形幅值；力学上建立计入杆有限轴向刚度的线性化静力学模型预测刚度分布。实验制作初始直杆与预弯曲构型样机，用动作捕捉测量不同加载位置下末端位姿，并进行刚度测量，最后将该结构集成到可驱动连续体机器人中演示伸展与弯曲。

### 三、结果（Result）
数值验证中不同变形幅值下杆长保持不变，末端角始终为 30.0°，端到端方向变化最大仅 0.17°；动作捕捉实验表明在 1.25 kg 载荷作用于不同位置时，端到端方向变化小于 1°。测得中间区域刚度约 0.20 N/mm、近端部约 3.17 N/mm，形成 15.8 倍刚度对比；集成样机可在无主动刚度调制下实现伸展和弯曲并保持末端稳定。

### 四、结论（Conclusion）
该被动梁通过平行杆锁定末端朝向、汇聚杆约束平均切向角，使中间段可大幅变形而末端近似沿初始基-尖连线运动，从而同时获得中间柔顺性与末端稳定性。结果表明该结构可作为连续体机器人的被动结构单元，在不增加变刚度驱动的情况下改善载荷下的末端位姿保持能力。

### 五、方法论与关键技术细节
关键假设包括杆不可伸长、曲率满足小量一阶近似、局部角度偏差上界小于 π/2，以及导向盘固定螺距孔径提供的截面约束；实验涵盖初始直杆与预弯曲构型。线性化静力学模型纳入杆的有限轴向刚度以预测沿梁刚度分布，但未给出具体傅里叶截断阶数、材料参数与全部超参。局限性在于理想杆长约束、一阶近似与线性化可能低估大变形、非线性屈曲、摩擦和间隙影响，且结构为被动方案，末端位置仅近似稳定而非完全固定。
