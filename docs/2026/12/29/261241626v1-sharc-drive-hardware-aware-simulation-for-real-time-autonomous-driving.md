# SHARC-Drive: Hardware-Aware Simulation for Real-Time Autonomous Driving

- 区域：精读区
- 排名：3
- 匹配度：5.2/10
- 来源：arxiv
- 作者：Yasin Sonmez, Shengmin Liu, Tyler Brady, Yash Mathur, Malavikha Sudarshan, Murat Arcak
- 机构：University of California, Berkeley
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41626v1) · [PDF](https://arxiv.org/pdf/2612.41626v1)

## TLDR
TLDR: SHARC-Drive couples a cycle-accurate processor simulator with the CARLA driving simulator to show that hardware-dependent computation delays and deadline misses in embedded autonomous-vehicle controllers can degrade closed-loop safety and cause collisions in safety-critical scenarios.

## Abstract
Control algorithms for autonomous vehicles are often designed assuming instantaneous computation, while processor architectures are typically evaluated on generic workloads. When a controller runs on constrained embedded hardware, the computation time may exceed the sampling period, causing deadline misses that degrade performance and can compromise safety. We present a co-simulation framework that couples SHARC (Simulator for Hardware Architecture and Real-time Control) with the CARLA driving simulator to evaluate how hardware and controller design choices jointly affect closed-loop safety. The framework simulates the controller on a parameterized cycle-accurate processor model, producing realistic computation delays that feed back into a high-fidelity vehicle simulation. We evaluate controllers across different driving scenarios and processor configurations. Results show that the deadline miss rate depends strongly on the hardware parameters and that a high miss rate causes collisions in safety-critical scenarios.


## 精读解读（中文）
### 一、研究动机
自动驾驶控制算法通常按“计算瞬时完成”设计，处理器架构则多在通用基准负载上评估，两个领域彼此割裂。当非线性MPC等复杂控制器运行在算力受限的嵌入式硬件上时，计算时间可能达到甚至超过采样周期T，造成截止期错失（deadline miss），车辆只能继续执行旧指令，导致性能退化甚至安全风险。这种时序与安全的耦合在原则上虽然被熟知，但真到物理样机阶段才发现问题往往代价高昂，因此需要一个把车辆动力学、控制器执行与处理器微架构放在同一闭环中的仿真框架。

### 二、技术方案（Method）
SHARC-Drive 通过 SHARC 的抽象动力学接口把 SHARC 与 CARLA 耦合起来：CARLA（基于 Unreal Engine）提供高保真车辆动力学、城市路网与交通作为被控对象 f，SHARC 则以零阶保持（ZOH）策略统一驱动控制循环。每个采样时刻控制器由观测 y_k（自车状态、路径点、障碍物位置）得到待发指令并交给 Scarab 周期精确微架构模拟器（建模流水线、乱序执行、分支预测、多级 cache 与 DRAM），由指令迹得到周期数 C_k 并按 τ_k=C_k/ν 换算计算时间；硬件配置主要通过参数文件指定，可扫描时钟频率、cache 大小等假想处理器。控制量按 d_k=⌊τ_k/T⌋+1 个采样周期延迟生效，期间保持上一输入；若 τ_k<T 视为按期，否则记为 miss，miss 率为计算跨过至少一个采样周期的步数占比。由于 CARLA 无法完整保存和恢复物理引擎内部状态，框架采用回放（replay）流程：先在“假设全部按期”下成批并行仿真指令迹，一旦某步迟到便从记录的位姿与速度重建场景并重新仿真后续轨迹，以保证闭环一致性。

### 三、结果（Result）
作者在三类安全关键驾驶场景中对非线性 MPC 控制器进行闭环评测，并扫描时钟频率与 cache 大小等处理器配置，发现截止期错失率对硬件参数高度敏感：主频降低或 cache 缩小时 miss 率明显上升。当 miss 率较高时，安全关键场景中出现碰撞，说明按期/错失行为不是次要的工程细节，而是决定闭环安全的关键因素。论文进一步指出 τ_k 依赖观测、观测依赖状态的反馈通路：MPC 求解时间随跟踪误差增长，一次 miss 可能引发后续误差更大、计算更慢的连锁恶化。

### 四、结论（Conclusion）
控制设计与硬件微架构必须联合评估：面向瞬时计算的控制器设计和面向通用基准的处理器设计都不足以保证实时自动驾驶的闭环安全。SHARC-Drive 提供了一个开源闭环协同仿真工具，可在不制造实体芯片的前提下参数化扫描假想处理器配置（频率、cache 等），定量刻画计算延迟、截止期错失与碰撞风险之间的关系，可用于控制器与嵌入式平台的协同设计、硬件选型和安全裕度分析。

### 五、方法论与关键技术细节
关键实现点包括：通过抽象动力学接口把 CARLA 的同步 API 封装为动力学类，使 SHARC 对 f 的实现无关；观测 y_k 含自车状态、路径点与障碍物位置，使求解时间具有状态依赖性；延迟模型 d_k=⌊τ_k/T⌋+1 与 miss 判定 τ_k<T、miss 率 ρ 的定义构成核心指标；执行时间由周期数除以时钟频率得到，硬件配置参数化（时钟频率、cache、DRAM）便于设计空间扫描，无需 RTL 实现；回放流程解决 CARLA 状态不可保存/恢复的局限，但需要从记录的位姿与速度重建场景，存在物理引擎内部状态不完全一致的误差；评测仅覆盖单一非线性 MPC 控制器与有限数量的安全关键场景，处理器为参数化微架构模型而非真实芯片，结论向其他控制器与平台的泛化仍需进一步验证。
