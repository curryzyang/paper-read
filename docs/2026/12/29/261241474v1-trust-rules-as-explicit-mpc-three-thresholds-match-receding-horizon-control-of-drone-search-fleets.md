# Trust Rules as Explicit MPC: Three Thresholds Match Receding-Horizon Control of Drone Search Fleets

- 区域：精读区
- 排名：9
- 匹配度：4.8/10
- 来源：arxiv
- 作者：Nicholas Cheng
- 机构：Independent Researcher
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41474v1) · [PDF](https://arxiv.org/pdf/2612.41474v1)

## TLDR
This paper shows that three local trust-threshold rules—re-checking weak alarms with a slowed burst, taking over a silent teammate’s area only when it beats one’s own route, and assigning each orphaned area a single owner—can approximate explicit MPC/receding-horizon control for drone search fleets, with the slowed burst reducing mean find time by 16.4–17.0 minutes versus field practice on held-out simulations.

## Abstract
A drone fleet searching a forest for a lost person must keep deciding whom to trust. An alarm may be the person or a jacket-coloured rock, and a silent teammate may have crashed or only be out of radio range. The goal is the fastest find with no forest left unsearched when drones fail. We give each drone three trust rules it checks on its own: slow down for a few seconds over a weak alarm to re-check it before calling a ground team (the slowed burst); take over a silent teammate's unsearched area only when that beats its own route (the value gate); and let exactly one drone claim each such area (the registry). In a field-calibrated forest simulator, a fleet using the burst finds the person 16.4-17.0 min sooner than the field threshold L1, the detector setting used in practice, on held-out worlds at every tested fleet size; at 65 drones the mean time to find, capped at two hours, falls from 83.6 to 66.6 min. The rules were found post hoc on development worlds, and no myopic sequential test, learned residual policy or per-condition tuned rule improves on the burst. Read as control, the rules can do the work of an online receding-horizon planner (model predictive control, MPC): errors that cannot be undone are charged as a terminal cost, and with shared resources priced, the best decision on each alarm or silence is a threshold on one local number. A development-cell pilot against a centralised MPC that sees the whole fleet instantly is reported, and a pre-registered held-out comparison against an equally tuned one is designed.


## 精读解读（中文）
### 一、研究动机
无人机森林搜救中，无人机必须持续判断应否信任弱警报和沉默队友；误判会造成不可逆的分钟损失，例如地面队被派往空点、两机重复接管、区域无人搜索，而丢包和延迟使沉默无法区分坠机与断链。目标是更快找到目标，且在无人机失效时不留未搜索区域，核心问题是三个仅依赖局部信息和阈值的信任规则能否代替在线滚动时域规划（MPC）。

### 二、技术方案（Method）
把问题建模为信念状态上的有限时域随机 MPC/POMDP：状态包含目标单元 σ、队友存活向量 ℓ 及位置、电量、覆盖记录；每架无人机维护目标位置×队友存活的贝叶斯信念，依据延迟 mesh 数据和心跳/沉默更新，每 2 s 一步、共 K=3600 步（120 min），最小化 E[min(T,120)]（RMST-120）；受约束于每次 commit 的误确认概率 ≤ ε 且每个孤儿区域至多一个所有者。把终端代价 V_{k+H} 近似为不可逆误差 cost-to-go 之和 Q_e(u)=π_e C_e(u,1)+(1−π_e)C_e(u,0)，用乘子 κ 对共享资源（响应人分钟、评审槽、airtime）作拉格朗日松弛后按事件分离，各事件期望净收益线性于后验 π_e，故最优策略为单调似然比条件下的局部统计量阈值（命题：Λ_e(z_e) ≥ (κ^Tη_e+C_e^0)/(o_e(G_e−κ^Tη_e))）。据此实现三条规则：slowed burst 在弱警报上减速并补拍 24 帧，再按命中数把结果路由到 commit、人工 review 或 drop；value gate 用一步前瞻比较接管孤儿区域与自身路线的优劣；registry 保证每个孤儿区域只有一名接管者。校准与测试在批量 JAX 模拟器上完成：用 42 次飞行（14.0 无人机小时）拟合 Gilbert–Elliott 链路，采用 NEON 林冠图和 80 次相机 pass 所得 ROC（每帧命中 0.165、lag-1 相关 0.04），在开发世界调参，在留出世界按冻结目标一次性打分（实际找到的 RMST-120 与 Rao–Blackwell 化 RB-RMST，世界簇 bootstrap 95% CI 与 Holm 校正）。

### 三、结果（Result）
使用 slowed burst 的编队在 2–256 所有规模档的留出世界上比场地阈值 L1 平均提前 16.4–17.0 min 找到目标，65 架时截断 2 小时的平均找到时间由 83.6 降到 66.6 min；给每个孤儿区域设置唯一所有者，在 65 架时带来 7.0 min 收益。短视序贯检验、学习残差策略及按条件调参的规则均未超过 burst，比较器的 gap 为负；三轮留出验证分别通过 28/32、15/15（主行）、23/29（第三轮无失败、4 行检验效能不足、2 行未运行）。对能即时看到全局状态的中心化场景 MPC，开发单元试点显示，其警报策略在部分状态采用 burst，在另一些状态与之偏离。

### 四、结论（Conclusion）
三条局部阈值规则可视为滚动时域控制的近似显式 MPC：不可逆误差由终端代价承担，共享资源定价后最优决策可归结为单一局部统计量上的阈值。因此极低计算和通信开销的简单信任规则能匹配在线规划的效果，在加速搜救寻找的同时保障无人机失效时不遗留未搜索区域。

### 五、方法论与关键技术细节
关键实现与限制如下：burst 属于主动探测/双控制（价值随 horizon 增长），命题阈值只覆盖 commit、gate、registry 决策，故 burst 是事后从开发世界发现的，而非由阈值推导；同一阈值只适用于 o_e、G_e、C_e^0、η_e 相同的一类事件，否则需逐事件设阈，离散决策下拉格朗日松弛可能留对偶间隙。参数与先验包括：目标先验按失踪者统计集中在 trail、road、drainage 附近；电池每 25 min 换电，crash λ=0.02–0.3 每飞行小时；心跳 4 Hz，评审池 6 crops/min，失去目标后 responder 10 s 后 stand down，burst 补 24 帧（示例 7/24 命中）；弱带为 L2–L5 有而 L1 无的警报；链路用双链路可把虚假沉默由 168 降至 48 每无人机小时（预测 167→45），布局分 area/strip/lattice。局限：无理论最优保证，效果依赖检测器 ROC 与链路模型；中心化 MPC 对比仅在开发单元试点，与同等调参 MPC 的预注册留出对比仍处于设计阶段；前两轮留出使用旧检测器（无虚警）且用 RB-RMST 而非实际发现，第三轮有 4 个检验效能不足的行；按条件调参的规则相对 burst 没有改进。
