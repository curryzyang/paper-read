# What Standard Evaluation Misses in Small-Model RLVR: Evidence from 30 Countdown Training Runs

- 区域：精读区
- 排名：9
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Yongsheng Lian
- 机构：University of Louisville
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.04560v1) · [PDF](https://arxiv.org/pdf/2612.04560v1)

## TLDR
In 30 small-model RLVR Countdown training runs, standard validation and benchmark scores hid large run-to-run variance, prompt sensitivity, formatting-driven gains, and reduced repeated-sampling coverage, so evaluations should report variation, inspect training samples, separate formatting from correctness, and test prompt robustness and pass@k.

## Abstract
Reinforcement learning with verifiable rewards (RLVR) is usually evaluated by validation accuracy and standard-prompt benchmarks. We test what these measures miss in 30 Countdown runs of Qwen2.5-1.5B-Instruct: ten seeds each of PPO, GRPO, and DAPO-style training (GRPO with a wider upper clip). Mean Countdown accuracy rose from below 5 percent before training to between 36.9 and 40.4 percent, but runs of one method differed by up to 52 percentage points. Eighteen runs shortened their responses early and averaged 26 percentage points below the others. Seven developed a late entropy explosion with degenerate training samples, yet three retained high accuracy under other decoding settings. Early-short and other checkpoints scored 66.5 percent and 73.3 percent on standard-prompt GSM8K but 16.1 percent and 65.3 percent with the training prompt. Large strict GSM8K gains mainly reflected formatting: flexible accuracy did not rise, and a format instruction alone produced a similar strict gain in the base model. Finally, 22 of 30 checkpoints solved fewer MATH-500 problems within 64 attempts than the base model in any of five sampling runs, including checkpoints with similar single-attempt accuracy. These finite-budget results do not establish loss of underlying capability. Evaluations should report run-to-run variation, inspect training samples, separate formatting from correctness, and test both prompt robustness and repeated-sampling coverage


## 精读解读（中文）
### 一、研究动机
RLVR 通常仅凭验证集准确率和标准提示词基准来评价，但这类指标可能掩盖训练运行间波动、提示词敏感性、格式收益和重复采样覆盖不足等问题。作者希望系统测量小模型 RLVR 中标准评估到底遗漏了什么。

### 二、技术方案（Method）
作者在 Countdown 上对 Qwen2.5-1.5B-Instruct 进行 30 次训练，固定模型、50,000 条训练数据、奖励、采样预算和更新计划，使用种子 7–16 分别跑 10 次 PPO、10 次 GRPO 和 10 次 DAPO-style（仅上裁剪更宽）。训练中监测响应长度和策略熵，最终检查点在 GSM8K、MATH、BBH、MMLU-Pro 上分别用标准提示词和训练提示词评估，并对 GSM8K 做提示词组件控制、严格/宽松评分和格式指令控制。覆盖度用 MATH-500 每题 64 次采样、GSM8K 每题 32 次采样估计 pass@k，基模型用五个采样种子估计采样波动。

### 三、结果（Result）
平均 Countdown 准确率从训练前低于 5% 升至 36.9%–40.4%，但同一方法不同运行间最多相差 52 个百分点。18 次运行早期缩短响应，平均准确率比其他运行低 26 个百分点；7 次运行后期出现熵爆炸和退化训练样本，但其中 3 个在其它解码设置下仍保持高准确率。早期缩短检查点和其他检查点在标准提示 GSM8K 上为 66.5% 和 73.3%，换成训练提示后分别为 16.1% 和 65.3%；严格 GSM8K 提升主要来自格式，宽松准确率未升，单独格式指令即可让基模型获得类似严格提升。64 次采样预算下，30 个检查点中有 22 个解出的 MATH-500 题目数少于基模型五次采样中的任一次，包括单次准确率接近基模型的检查点。

### 四、结论（Conclusion）
标准验证准确率和标准提示词基准不足以判断小模型 RLVR 的真实收益，必须同时报告运行间波动、检查训练样本、区分格式与正确性，并测试提示词鲁棒性和重复采样覆盖度。有限采样预算下的覆盖度下降不能直接解释为底层能力丧失，但它是标准单次评估会漏掉的重要风险信号。

### 五、方法论与关键技术细节
训练奖励为 0.9×方程正确 + 0.1×标签格式，每步 32 个提示×8 个响应、8 次 actor 更新，actor LR 为 1e-6，KL 和熵正则关闭，响应上限 4096，训练 300 步；PPO 使用 critic 和 GAE，GRPO 使用组内标准化优势，DAPO-style 仅将上裁剪从 0.2 放宽到 0.28。评估使用 vLLM 贪心解码，严格评分要求规范最终答案格式，宽松评分允许从完整响应中回退抽取；pass@k 采样温度 0.6、top-p 0.95。早期缩短定义为第 90–100 步平均响应长度不超过 100 tokens，熵爆炸判据为运行后设定；分析计划预设 Q1–Q3 并做 Holm 校正。局限性包括每方法仅 10 个种子、部分判据为事后定义、BBH/MMLU-Pro 使用自定义零样本提示而非传统 few-shot，且有限预算 pass@k 不能证明能力丢失。
