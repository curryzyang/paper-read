# Mitigating Overfitting in Recursive Self-Improvement via Information-Theoretic and Calibrated Semantic Verification

- 区域：精读区
- 排名：5
- 匹配度：4.1/10
- 来源：arxiv
- 作者：Jinyuan Liu, Zhicheng Zhao
- 机构：RightWayAI, Inc.
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.19209v1) · [PDF](https://arxiv.org/pdf/2612.19209v1)

## TLDR
This paper addresses overfitting in recursive self-improvement of LLM agent harnesses by introducing a single-backbone, zero-extra-rollout two-stage verification cascade—an information-theoretic MDL gate plus a calibrated semantic verifier with counterfactual leave-one-hunk-out pruning—that blocks memorization and compact spurious shortcuts while improving out-of-distribution performance across benchmarks without retraining.

## Abstract
Deploying LLM agents in evolving workflows relies on recursive self-improvement (RSI) of the agent harness---iteratively revising skill files (SKILL.md) and Python wrappers against a small operational suite ($D_{\mathrm{ev}}$) around frozen weights. While harness updates improve $D_{\mathrm{ev}}$, deployed agents frequently degrade under out-of-distribution traffic ($D_{\mathrm{ood}}$). Existing regularizers pair task-ID denylists with token-cost penalties, missing paraphrased entity/PII leaks while favoring verification-omitting heuristics that cut token usage. We show harness overfitting spans two regimes: (i) information-inefficient memorization (instance literals, narrow patches, branch bloat, high-churn edits), and (ii) information-compact spurious shortcuts (low-entropy edits omitting preconditions, policy confirmations, or test checks). We introduce a single-backbone two-stage verification cascade on one Qwen3-1.7B-Base model (3.52 GiB VRAM) requiring zero extra rollouts. Stage I (MDL-Gate) disables adapters for an exact Shannon prior ($\mathrm{NetMDL} > 0$) with parameter-free $O(1/\sqrt{N})$ capacity and Bernoulli non-regression bounds. Stage II (RSI-Verifier) activates a domain-disjoint calibrated LoRA head ($p_{\mathrm{gen}} \ge τ^*$) with MDL/AST telemetry and 1-pass batched Leave-One-Hunk-Out (LOHO) pruning (~45 ms). Across 124 diagnostics and five public shift benchmarks spanning Qwen3-4B, Qwen3-14B, and Codex CLI (HotpotQA/MuSiQue, GSM-Symbolic, tau-bench, BigCodeBench/HumanEval+, and SWE-bench Verified) with zero retraining, our cascade lifts compact-shortcut rejection from 0.0% to 91.7% (AUROC = 0.972), raises TextGrad OOD accuracy from 69.45% to 75.56% (-43% bytes), lifts HumanEval+ to 77.09%--83.85%, and raises cross-repo SWE-bench OOD resolve rate from 50.00% to 62.50% while halving regression breakage.


## 精读解读（中文）
### 一、研究动机
在冻结权重下对智能体执行框架（SKILL.md 与 Python 包装器）进行递归自改进（RSI）时，候选更新只在小规模运行评估集 D_ev 上筛选，容易在分布外流量 D_ood 上退化。现有正则化主要依赖任务 ID 拒绝列表与推理 token 成本惩罚，既会漏掉改写的实体或客户 PII 记忆，又会偏爱省略前置条件、策略确认或测试检查的“低成本捷径”。论文将过拟合归纳为信息低效记忆（实例字面量、窄补丁、分支膨胀、高变更编辑）与信息紧凑的虚假捷径两类，并指出现有纯 MDL 或成本门控无法同时约束二者。

### 二、技术方案（Method）
论文提出单骨干两阶段验证级联，全部运行在一个 Qwen3-1.7B-Base 模型上（3.52 GiB 显存），且不需要额外智能体 rollout。候选补丁 ΔH 先在 Stage I 的 MDL-Gate 中关闭适配器，使用预训练基座的精确条件 Shannon 先验计算 NetMDL 并设置 NetMDL>0，同时结合无参数 O(1/√N) 容量控制与 Bernoulli 非退化界过滤 M1–M4 类记忆和膨胀。Stage II 的 RSI-Verifier 在同一骨干上启用与训练域不相交、经校准的 rank-16 LoRA 头，将 p_gen(H′)≥τ* 与 MDL/AST 六维遥测融合，用域外迁移轨迹和对比编辑训练以拦截 M5 类紧凑捷径。若多 hunk 编辑未通过验证，则把 ΔH 解析为 Markdown 原子条款或 AST 合法 Python 语句，在一次批处理中对所有留一 hunk 反事实版本打分（约 45 ms），剪除不泛化 hunk 后再部署。

### 三、结果（Result）
在 124 个零重叠诊断和五个公开分布偏移基准上，覆盖 Qwen3-4B、Qwen3-14B 与 Codex CLI，且不重新训练，该级联把紧凑捷径拒绝率从 0.0% 提升到 91.7%（AUROC=0.972）。它把 TextGrad 的 OOD 准确率从 69.45% 提高到 75.56%，同时字节数减少 43%；将 HumanEval+ 提升到 77.09%–83.85%；把跨仓库 SWE-bench OOD 解决率从 50.00% 提高到 62.50%，并使回归破坏减半。Stage I 还显著抑制框架膨胀，在 MuSiQue 上体积约小 4.6 倍，在 SWE-bench 上约小 3.2–3.5 倍。

### 四、结论（Conclusion）
结果表明，仅靠句法层面的 Shannon 描述长度或推理成本惩罚不足以防御 RSI 过拟合：前者能约束记忆与膨胀，却会放行低熵省略条件捷径；后者甚至可能反向奖励截断推理的捷径。将无参数有限样本 MDL 容量门控与校准的语义泛化验证器组合，并辅以零 rollout 的 LOHO 反事实剪枝，可同时覆盖两类失效模式，并作为演化式或文本梯度式框架优化的插件式准入层跨骨干、跨基准泛化。

### 五、方法论与关键技术细节
关键设定包括演化集仅 N=14–50 个任务，OOD 按模板、领域或仓库不相交，候选表示为 H′=H_t⊕ΔH 且可含 m 个原子 hunk；MDL 使用关闭 LoRA 后的精确预训练条件码长，Stage II 使用 rank-16 LoRA 与 6D MDL/AST 遥测并做概率校准，训练数据严格域不相交（如 ARC-Challenge、MBPP 的对比编辑和外部 OOD 迁移轨迹）。理论关键点是 Proposition 的“紧凑捷径盲区”：例如 145 字节约 142 bit、h0=0.98 BPB 的取整捷径可修复 g=2 个任务并得到 NetMDL=+431.3 bit，从而通过纯 MDL，且在 ΔC<0 时会被成本惩罚进一步偏好。实现约束是同一 1.7B 冻结检查点支撑两阶段、LOHO 一次批处理约 45 ms、额外 agent rollout 为零；局限在于 Stage II 依赖域不相交训练与校准质量，τ*、容量界及 Bernoulli 非退化假设需要满足，且结论主要在给定公开偏移基准与 1.7B 单骨干配置下验证。
