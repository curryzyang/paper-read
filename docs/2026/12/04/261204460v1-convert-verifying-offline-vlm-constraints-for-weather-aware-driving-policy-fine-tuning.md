# ConVeRT: Verifying Offline VLM Constraints for Weather-Aware Driving Policy Fine-Tuning

- 区域：精读区
- 排名：2
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Hao Cheng, Zhouqiao Zhao, Zijin Wang, Xishun Liao
- 机构：University of Central Florida, Loyola Marymount University
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04460v1) · [PDF](https://arxiv.org/pdf/2612.04460v1)

## TLDR
ConVeRT has a frozen VLM propose weather- and scene-dependent driving constraints offline, verifies them with rule-based safety checks, and uses them to fine-tune an RL planner so only the planner runs at deployment, finding that constraints reduce collisions but cost progress and that any VLM advantage over a hand-written weather table is not robust.

## Abstract
Vision-language models (VLMs) can reason about driving scenes but are too slow for a control loop, while reinforcement learning (RL) planners run in real time with safety thresholds set by hand. We let a frozen VLM propose scene-dependent driving constraints offline from nuScenes frames and fine-tune an RL planner under them, so that only the planner runs at test time. The VLM selects constraints from a fixed catalog and sets their thresholds, and a rule-based verifier rejects proposals that fall below safety floors, omit a required constraint, are looser in rain or at night than clear-weather limits, or fail a simplified one-second check. We fine-tune the pretrained CaRL planner with PPO-Lagrangian in CARLA, where rain lowers tire friction and darkness limits visibility, and compare the VLM constraints with a hand-written weather table. After reward-only fine-tuning, the planner runs red lights in 38% of episodes in Town05, which was held out during fine-tuning. The constrained groups share a red-light cost and run red lights less often. Constraints from either source reduce collisions relative to CaRL but cost progress, depending on the cap on the Lagrange multipliers; most rate multipliers reach this cap, and the rate budgets are not met. At the lower cap, planners fine-tuned under either source reach similar driving scores, but those under VLM constraints have fewer collisions (pooled over settings and seeds, 0.15 vs. 0.29 per km) and drive more slowly. This advantage does not appear when all six groups are retrained with weather inputs to the actor, so we do not attribute it to the VLM's judgement. Success varied less across seeds with the verifier only in the original higher-cap runs.


## 精读解读（中文）
### 一、研究动机
VLMs能推理驾驶场景但速度太慢，难以进入实时控制回路；RL规划器虽可实时运行，但安全阈值依赖手工设定，且不随天气和场景变化。手工天气表给同一天气下所有场景相同限制，难以扩展且缺乏上下文，因此作者希望用离线VLM生成场景相关约束，经规则验证后微调RL规划器，部署时只运行规划器，并考察安全与通行效率的权衡。

### 二、技术方案（Method）
离线冻结VLM读取nuScenes关键帧的六路相机图像、BEV和度量量，从固定六类约束目录中选择激活项并设定阈值；规则验证器依次检查安全下界、必要激活、雨夜相对晴天的单调严格性以及基于恒定纵向加速度的一秒可行性，通过项按天气和7维场景特征建库。CARLA中用PPO-Lagrangian微调预训练CaRL：碰撞、驶出可行驶区域和闯红灯三项始终约束，六项速率约束按检索到的约束形成成本；每20Hz步检索最近条目，距离超过0.8或在线检查失败则回退手工天气表。训练使用1个奖励critic和9个成本critic、GAE及组合优势，乘子按回合未折扣成本投影更新；部署仅保留微调后的actor。

### 三、结果（Result）
仅奖励微调后，规划器在留出的Town05中38%回合闯红灯；加入约束后各组共享闯红灯成本并减少闯红灯。两种约束来源相对CaRL都降低碰撞但牺牲进度，程度取决于Lagrange乘子上限，多数速率乘子达到上限且速率预算未满足。较低上限下，VLM约束与手工表驾驶分数相近，但VLM组每公里碰撞更少，合并设置与种子为0.15对0.29，且车速更慢；该优势在六组均把天气输入actor重训后消失，故不能归因于VLM判断。验证器仅在原始较高上限运行中使种子间成功率波动更小。

### 四、结论（Conclusion）
离线VLM提出约束、规则验证并由PPO-Lagrangian微调RL规划器的流程可行，部署时只需规划器，能形成安全与进度的可调权衡。但当前证据不足以证明VLM约束优于手工天气表：其碰撞优势对actor是否接收天气输入敏感，且乘子饱和、预算未达成，说明约束优化与归因仍需改进。验证器主要起筛选和有限稳定性作用，并非安全证明。

### 五、方法论与关键技术细节
数据上nuScenes每个场景去掉首关键帧后每4帧取1帧，VLM提示不含天气表或天气标签；手工表分别设定晴天、雨天、夜间的TTC、车距、行人间距和加速度限制，允许速率如速度0.005、TTC0.002、车距0.01、行人0.001。验证器下界为TTC和车距至少1s、行人至少1m，激活条件包括30m内行人、60m内前车和曲率大于0.02，可行性检查用干6.0、湿4.2 m/s²制动。训练中碰撞、驶出和闯红灯预算为0.05、0.2、0.05每回合，速率约束d=0并按步允许率b_i；PPO每次1024决策，γ_C=0.99、η=0.05，速率约束乘子尺度H=1200步。局限是验证器仅做简化的三时刻检查、并非安全证明，回退天气表未经在线验证，nuScenes无速度限标签而假设50km/h，检索库与天气输入设置会影响结论。
