# When the Ground Gives Way: Closed-Loop Foothold Planning with Predicted Foot Placement and Contact-Guided Recovery

- 区域：精读区
- 排名：10
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Hao Zhang, Yuping Yan, Yitian Hong, Luying Feng, Tianhong Wang, Fengqi Dai, Wei Chen, Yaochu Jin
- 机构：East China University of Science and Technology, Westlake University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.47421v1) · [PDF](https://arxiv.org/pdf/2612.47421v1)

## TLDR
This paper presents a closed-loop foothold planner that predicts foot placement and body motion for candidate steps and, when contact feedback indicates the ground is yielding, interrupts the step and returns the affected foot to a previously load-bearing reachable site, verifying stable support before resuming forward planning—enabling legged robots to recover and continue toward their goal on unreliable terrain.

## Abstract
A foothold that appears stable may sink or slide only when a legged robot transfers weight onto it. The robot may remain upright yet be unable to take another step. How can it withdraw the affected foot, restore support, and continue toward its original goal? We present a closed-loop foothold planner that uses the same fixed foothold-tracking controller for forward steps and recovery. The planner combines terrain geometry from depth images with recent motion and contact history. For each candidate step, it predicts foot placement, body motion, and the likelihood of landing near the target and sustaining load there. It uses these predictions to select a leg and a foothold while checking whether another leg can follow. Even after touchdown, the planner can revise its choice of foothold. If contact feedback indicates that the ground is giving way, it interrupts the step and plans a return to a reachable site where the same foot previously bore weight. It verifies stable support before resuming forward planning. We evaluated the planner on a simulated quadruped across three mixed-terrain layouts combining uneven stairs, transitions between single and paired beams, and irregularly spaced stepping stones. With mid-step recovery enabled, the robot regained support and completed a step with another leg after each of eight withdrawals. It reached its goal on all six routes with yielding footholds, compared with only one of six when recovery was delayed until the step ended.


## 精读解读（中文）
### 一、研究动机
落脚点在几何上看似稳定，但只有机器人把体重转移上去时才会下陷或打滑；此时机器人可能仍直立却已无法迈出下一步，因此核心问题是何时中断这一正在承重的落脚动作、把脚撤回何处，并恢复向原目标的推进。已有工作多在落脚前评估风险或等待整步结束后再处理：若延迟到步末，机器人在同样的接触告警下会把脚落回正在下陷的石块，虽然十秒内保持直立，却没有其他腿能完成任何一步。

### 二、技术方案（Method）
规划器与同一固定的落脚跟踪控制器配合，每次只执行一条指令 (i,p)，即腿与局部里程计坐标系下的三维目标点；前进时用拍摄时刻相机位姿反投影深度图，在局部地图上筛选足够大的可落脚区域并加入可达性、与其余脚间距及离已知失败点距离的约束，形成候选动作集。对一个24隐藏单元的网络输入指令、局部几何、估计的机体与足端状态以及近期运动与接触历史，预测足端落点误差、触地概率、合格落点概率，以及指令下达后0.20秒内的机体平移与横滚俯仰。合格落点要求指令完成、在距目标32mm内触地、并在50Hz下连续三个采样保持至少10N载荷；落点效用由合格概率、触地概率与首触误差加权组合，训练时以同一腿的匹配状态目标对（470对训练、86对验证）并引入按实测效用差加权的排序损失来学习比较不同落点。排序时对同一腿用相对最优目标的效用差，再叠加几何代价、支撑腿伸展惩罚（固定支撑脚并平移机体后，超出0.245m的偏差受罚）、步伐进度与使用次数项及支撑三角形符号裕度（裁剪在±0.08），权重固定为(20,4,4,0.3,2)，并用离线训练的树集成预测未来四步的机体与足端运动与支撑情况，检查下一腿是否也有可落脚点，必要时用基于深度重建表面的短时局部物理仿真重排或否决候选。触地后若接触反馈显示地面在承重中让位，规划器立即打断该步，转而把受影响腿的接触记忆按落点质量、移动距离与其他腿可达性排序，选出该腿此前确实承重过的可达站点作为返回目标，并在确认支撑稳定后才恢复前进规划；当逐步查询各腿的接触记忆时，机器人也能倒退通过已离开视野的落脚点。

### 三、结果（Result）
在仿真的四足机器人上，于三种混合地形布局（不平整台阶、单梁与双梁之间的过渡、间距不规则的踏步石）中评估：启用步中恢复后，八次撤步全部重新获得支撑并由另一条腿完成一次持续承重的步态转移，而把恢复延迟到步末时只有八次中的一次成功；在含屈服落脚点的六条路线上，步中恢复六条全部到达目标，延迟恢复只完成一条（即唯一没有落脚点失效的那条）。在最长十秒的对比中，即时响应在加载后十秒内由其余三腿完成17步，延迟响应则一步未成；在三条各近3m的倒退穿越中使用超过30秒前的接触记录返回已不可见的落脚点。

### 四、结论（Conclusion）
恢复的判据不应只是“保持直立”，而应是支撑转移，即另一条腿能够完成一步并在目标附近持续承重；把落脚规划做成闭环、在承重阶段用接触反馈打断并改写当前落脚目标，同时从同一只脚的接触记忆中检索历史承重点，是应对视觉上无差别但在载荷下失效地面的关键。该机制与单一固定落脚跟踪控制器解耦，无需重新训练或调参即可在坚实与屈服地面条件下完成全部六条路线。

### 五、方法论与关键技术细节
网络为24隐藏单元，输出合格概率、触地概率、首触误差与0.20秒机体平移及横滚俯仰；落点效用为 q̂+0.25t̂+0.50t̂(1−[ê/0.10]₀¹)，其中触地定义为卸载后载荷首次升至1N以上，合格落点需在目标32mm内触地并以50Hz连续三采样承载≥10N。训练使用470对匹配目标对、验证86对，损失结合预测误差与按实测效用绝对差加权的排序项；排名权重(20,4,4,0.3,2)在全部布局与支撑条件下固定，伸展惩罚阈值0.245m，支撑裕度裁剪±0.08，四步前瞻由离线树集成给出，另有联合守卫在初始关节目标与上次执行目标偏差过大时阻断指令。局限在于评估全部在仿真中进行，接触与屈服地面的建模依赖仿真器，且规划依赖局部地图与接触记忆的可用性。
