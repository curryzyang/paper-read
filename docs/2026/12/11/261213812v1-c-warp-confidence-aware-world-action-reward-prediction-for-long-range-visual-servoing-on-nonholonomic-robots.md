# C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots

- 区域：精读区
- 排名：3
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh, Volkan Isler
- 机构：The University of Texas at Austin
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.13812v1) · [PDF](https://arxiv.org/pdf/2612.13812v1)

## TLDR
C-WARP is a long-range visual servoing method for nonholonomic robots that localizes a goal image in a SLAM map, learns a distance-adaptive confidence model to decide when to pursue the estimated goal pose, and otherwise uses monocular-depth-based information-gain prediction to actively seek views that improve goal-pose certainty.

## Abstract
Imagine a mobile robot equipped with a camera is given a single image and must drive to the pose implicitly specified by the image. As the robot moves, the scene in the image can go out of sight, and non-holonomic motion constraints make this problem hard for classical visual servoing methods. We present C-WARP (Confidence-Aware World-Action-Reward Prediction), a long-range visual servoing method that decides when to pursue an estimated goal pose, when to seek better visual evidence, and when to stop. C-WARP localizes the goal image in a visual SLAM map, so the estimate survives visibility loss and improves as views accumulate. Early estimates can be wrong, however, and neither match count nor pose covariance tells the robot which ones to trust. We therefore learn a model that predicts the probability that an estimate lies within a given distance of the goal. The robot pursues an estimate when it is confident of the goal pose. When no estimate qualifies, the robot uses monocular depth from the goal image as a world model to predict the information-gain reward of each candidate action, and takes the most informative one. In contrast to existing methods which focus solely on the target-pose covariance, C-WARP actively seeks out poses which simultaneously improve feature quality and reduce goal-pose uncertainty. Across 1,200 start-goal pairs in two Gaussian Splatting scenes, C-WARP succeeds 15.0 percentage points (pp) (84.3% vs. 69.3%) and 16.7 pp (77.7% vs. 61.0%) more often than our baseline method. We also deploy C-WARP on a 1/5-scale car-like robot with all computation onboard and demonstrate its practical applicability.


## 精读解读（中文）
### 一、研究动机
面向非完整约束的轮式机器人长距离视觉伺服，机器人仅凭一张目标图像需驶向隐含位姿；运动约束会导致目标特征离开视野，经典方法要么为保持视野而走长路径，要么在丢失视野后无法判断目标位姿估计是否可信。本文要解决的核心问题是机器人何时应追逐估计目标位姿、何时应主动寻找更好视觉证据、以及何时应停止。

### 二、技术方案（Method）
C-WARP在行驶中构建视觉SLAM地图，并将目标图像视为待重定位图像：每个新关键帧用RoMa与目标图稠密匹配，经ORB角点和地图点建立2D-3D对应并累积到集合中，再用PnP-RANSAC估计目标位姿及协方差，使估计在目标不可见时仍保留并随视角增加而改进。随后用小型MLP根据PnP内点数、内点空间分布和协方差半径预测目标位置误差落在十个距离区间内的概率；当P(error≤α)>0.7且α取机器人到估计的距离时进入追逐，到达后用α=0.5 m、β=0.7做停止校验，不通过则剔除该估计。若无估计可追逐，则进入主动目标定位：以目标图像的单目深度作为世界模型，用MPC对候选可行驶轨迹评分，预测各动作带来的信息增益/目标位姿协方差下降，并选择同时改善特征质量和降低不确定性的动作，同时利用负证据降低相应视野内假设的概率。整体由状态机在停止、追逐、覆盖新视角和主动定位之间切换。

### 三、结果（Result）
在两个Gaussian Splatting场景的1200组起止位姿对上，C-WARP成功率分别达到84.3%和77.7%，比基线SLING的69.3%和61.0%高15.0和16.7个百分点。其距离自适应置信分类器在未见过的Cathedral场景上比PnP协方差判断准确率高8.7个百分点；主动目标定位在Courtyard和Cathedral上分别带来10.0和5.2个百分点的成功率提升。目标位姿估计可改善到约5 cm和0.2度，且方法已在计算全机载的1/5比例车形机器人上部署验证。

### 四、结论（Conclusion）
C-WARP表明，长距离视觉伺服的关键不只是提高单帧匹配质量，而是学习目标位姿估计的距离相关置信度，并据此在追逐、探索和停止之间做自适应决策。通过将目标图像重定位到SLAM地图并主动规划降低目标位姿不确定性的视角，机器人可以在不始终保持目标可见的情况下走更短路径并提高成功率。该方法在仿真大规模评测和真实小车平台上均展示了实用性。

### 五、方法论与关键技术细节
实现上不依赖预建地图，目标图像不加入SLAM地图，2D-3D对应存储地图点以跟随地图修正；RoMa匹配阈值τ=0.3，目标角点取8像素内最近ORB角点，地图点重投影容差3像素，PnP-RANSAC输出位姿与协方差。置信模型为两层16单元隐藏层的小MLP，误差分箱边界为0.25、0.5、1、2、3、5、10、15、20 m，追逐阈值0.7，停止阈值0.5 m与0.7，并剔除未通过停止校验的估计。主动定位用目标图单目深度作为世界模型预测信息增益，MPC按单一目标切换探索与追逐而无需手工调权；局限包括单目深度预测误差、主要在Gaussian Splatting场景和1/5比例机器人上验证，以及依赖SLAM关键帧与匹配质量。
