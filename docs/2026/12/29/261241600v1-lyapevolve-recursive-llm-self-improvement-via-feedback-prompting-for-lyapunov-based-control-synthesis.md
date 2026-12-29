# LyapEvolve: Recursive LLM Self-Improvement via Feedback Prompting for Lyapunov-Based Control Synthesis

- 区域：精读区
- 排名：1
- 匹配度：5.9/10
- 来源：arxiv
- 作者：Haohan Zou, Xiyuan Zhang, Jorge I. Poveda, Yuanyuan Shi
- 机构：University of California, San Diego
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.41600v1) · [PDF](https://arxiv.org/pdf/2612.41600v1)

## TLDR
LyapEvolve is a verification-guided recursive LLM self-improvement framework that uses feedback prompting and an adaptive archive to iteratively synthesize and formally verify analytical Lyapunov functions and stabilizing controllers, substantially enlarging certified regions of attraction across continuous-time, discrete-time, and hybrid nonlinear systems.

## Abstract
Synthesizing Lyapunov functions and stabilizing controllers that maximize certified regions of attraction (ROAs) remains a fundamental challenge in nonlinear control. Existing methods often suffer from limited interpretability and high verification costs or struggle to generalize across nonlinear dynamics. We propose LyapEvolve, a verification-guided adaptive framework that leverages recursive self-improvement (RSI) with large language models (LLMs) to jointly synthesize analytical Lyapunov functions and stabilizing controllers for continuous-time, discrete-time, and hybrid systems. LyapEvolve iteratively generates certificate-controller pairs from an LLM proposer, employs a hierarchical evaluator to falsify, refine, and formally verify them, and uses feedback-based prompting with an adaptive archive to feed verification diagnostics back into subsequent prompts, progressively enlarging certified ROAs. Across 20 nonlinear systems, LyapEvolve improves the certified ROA region over representative baselines by 314%. 41%, and 200% on average for continuous-time, discrete-time, and hybrid systems, respectively. Notably, on an 8D LiDAR-based output-feedback quadrotor, it certifies a 2.4x larger ROA with 10.3x faster formal verification. For 7D vehicle tracking under arbitrary road-friction switching, it discovers, to our knowledge, the first formally certified mode-independent stabilizing controller, providing guarantees absent from prior learning-based approaches.


## 精读解读（中文）
### 一、研究动机
非线性控制中，联合合成Lyapunov函数与稳定控制器并最大化可认证吸引域（ROA）仍是基础难题。现有SOS方法受预定义多项式基限制且对非多项式系统代价高，神经Lyapunov方法可解释性弱且形式验证昂贵，符号方法又受预定义词汇和专用训练限制、泛化不足，因此需要一种可解释、可验证且能跨连续/离散/混合系统泛化的证书-控制器联合合成框架。

### 二、技术方案（Method）
LyapEvolve将问题建模为在感兴趣域内搜索解析Lyapunov证书与状态反馈控制器，以认证ROA集合S_rho为目标，覆盖连续时间、离散时间和混合系统。其搜索循环由LLM提议器生成候选证书-控制器对，分层评估器依次执行数值伪造、系数细化和α,β-CROWN形式验证，并将验证诊断通过反馈提示与自适应档案回灌到后续提示中，在探索与利用间迭代改进。方法还利用开放权重LLM骨干支持上下文适应和在线测试时强化学习，从而递归自改进候选解。

### 三、结果（Result）
在20个非线性系统上，LyapEvolve相对代表性基线将认证ROA区域平均提升314%、41%和200%，分别对应连续时间、离散时间和混合系统。在8维LiDAR输出反馈四旋翼上，它认证的ROA扩大2.4倍且形式验证快10.3倍；在7维任意路面摩擦切换车辆跟踪任务上，发现据称首个形式认证的模式无关稳定控制器。

### 四、结论（Conclusion）
LyapEvolve表明，将LLM递归自改进与分层验证反馈结合，可有效联合发现可解释的解析Lyapunov函数和稳定控制器，并显著扩大可认证ROA。该框架在多种非线性动力学和混合切换场景中展现出通用性与形式保证，弥补了纯学习方法和传统符号方法在可解释性、验证成本与泛化性之间的折中。

### 五、方法论与关键技术细节
关键实现点包括：候选需满足Lyapunov正定性及连续时间导数负定、离散时间差分负定或混合系统流/跳条件，并通过边界条件保证S_rho强前向不变以认证ROA内近似；评估流程采用“数值伪造—系数细化—形式验证”的分层筛选以降低验证成本；反馈提示使用验证诊断和自适应档案指导后续符号结构探索。论文预览未给出具体损失函数与超参数，核心是生成-评估-反馈搜索而非端到端梯度训练；形式验证成本和LLM生成质量仍是实际扩展中的主要约束。
