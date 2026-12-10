# Continual World Models with Historical Distribution Regularization

- 区域：精读区
- 排名：9
- 匹配度：4.2/10
- 来源：arxiv
- 作者：Weizhi Nie, Weijie Wang, Hui Wang, Yuting Su
- 机构：Unknown affiliation
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.11736v1) · [PDF](https://arxiv.org/pdf/2612.11736v1)

## TLDR
The paper proposes Continual Parameter Integration (CPI), a variational continual-learning method that regularizes updates to a shared neural state-space world model against the previous global parameter distribution while using feature-wise likelihoods to handle changing measured variables, yielding modest improvements in MIMIC-IV mortality AUROC and Nomao completion RMSE but not consistent gains across all tasks.

## Abstract
A world model trained once may need to absorb later observations without access to its original training records. Doing so can alter its latent dynamics and observation model, and with them its earlier predictions. We study this setting using a shared neural state-space model that generates observations, evolves latent states, and predicts outcomes. Continual parameter integration (CPI) maintains a distribution over the global parameters and constrains each update by the preceding distribution. Feature-wise likelihoods admit changing sets of measured variables; record-specific latent states are temporary. We evaluate four learning stages on longitudinal MIMIC-IV records and static Nomao records, alongside a known-state simulator. Across five seeds, final MIMIC-IV mortality AUROC rises from 0.5704 with sequential fine-tuning to 0.5898 with CPI. Under a Nomao schema with no field common to every batch, completion RMSE falls from 0.8774 to 0.8488. The gains do not extend to every task: specialist predictors lead on several comparisons, clinical forecasting does not improve over fine-tuning, and some historical state probes worsen. Tests at each checkpoint separate final accuracy, retention, and positive backward transfer.


## 精读解读（中文）
### 一、研究动机
已训练的世界模型需要在无法访问原始训练记录的情况下吸收后续观测，但顺序更新会改变潜在动力学与观测模型，从而破坏先前预测；在患者记录中不同批次测量字段还会变化，使缺失字段和共享表示漂移问题耦合。论文因此研究以共享神经状态空间模型为载体的持续世界建模，要求每批只访问当前数据、保留预处理元数据和前一阶段全局参数分布，并对每个检查点做固定历史测试以区分最终精度、保持与正向后向迁移。

### 二、技术方案（Method）
每个阶段接收当前批次记录和可用特征集合，记录内按时间网格（含观测时刻和预测截断点）构造逐特征观测掩码，预处理在特征首次出现时拟合后冻结，不重放历史记录且不跨批次关联患者轨迹。模型由随机转移、共享观测解码器和结局头组成：不规则时间间隔用欧拉式随机转移 z'|z,δ ~ N(z+δ f(z), δ diag(softplus(g)+1e-5)) 组合长间隔，解码器按字段类型给高斯、伯努利或类别似然，仅对已测字段计算似然，并在截断状态上用伯努利头预测结局。全局参数用对角高斯 Q_t=N(μ_t,diag(s_t^2)) 近似并以重参数化训练，每条记录用高斯马尔可夫局部后验 r_i(Z_i) 做临时轨迹推断，局部负变分界包含观测和结局期望负对数似然与 KL(r_i||先验)，阶段目标为记录平均局部界加 β/n_t KL(Q_t||Q_{t-1})。每阶段从 Q_{t-1} 初始化并冻结前一分布，5 次局部更新交替 1 次全局更新、2 个蒙特卡洛样本，当前阶段验证选检查点；推理时固定 Q_t，仅用允许的观测和轨迹项重新推断局部状态，风险对全局与局部样本的伯努利概率取平均，预测时无未来观测，局部状态用完即弃。

### 三、结果（Result）
在五个随机种子上，MIMIC-IV 最终死亡 AUROC 从顺序微调的 0.5704 提升到 CPI 的 0.5898，AUPRC 为 0.3143 对 0.3009，并优于同架构的 L2、EWC、SI；但 GRU-D 的 0.7537 AUROC 更高，说明优势仅在匹配的世界模型比较内。Nomao 无全局公共字段的设置下，补全 RMSE 从 FT 的 0.8774 降到 CPI 的 0.8488，而在公共字段设置下分类 AUROC 为 0.7314，低于 EWC 的 0.7657 和 TransTab 的 0.9432。临床 6、12、24 小时预测 RMSE 为 0.8413、0.9659、0.8365，低于 Latent ODE 但略差于 FT；CPI 的临床风险聚合 BWT 为 0.0291，固定源 A 的 AUROC 从 0.5080 升至 0.6023，但 Nomao 源 A 分类下降且部分状态探针变差。消融中容量匹配的风险专用模型和无转移变体分别达到 0.7577 和 0.6423 AUROC，均高于 CPI 的 0.5898。

### 四、结论（Conclusion）
CPI 通过冻结前一阶段全局参数分布并对新分布施加 KL 约束，在部分临床风险排序和无公共字段的静态补全上带来比顺序微调更好的最终精度和一定正向后向迁移，但不能保证整体能力保持。结果表明增益具有任务和字段模式依赖性，且点误差改善不等于不确定性校准改善；因此持续世界模型评估应同时报告最终精度、保留率和 BWT，并与专家模型和容量匹配基线比较。

### 五、方法论与关键技术细节
关键实现包括 8 维潜在状态、64 单元 Tanh 隐藏层、初始全局先验为零均值标准差 0.1、全局后验为对角高斯且仅存 2P 个标量，训练最多 100 轮、每 5 轮验证且至少 20 轮，保护强度在独立开发集选择。损失上，β=1 时阶段目标等价于以前一阶段 Q_{t-1} 为近似先验的负变分界，特征级似然只累加已测条目，缺失字段虽无直接观测项仍受共享参数 KL 约束；时间与掩码被条件化而非生成，测量选择偏差无法由模型消除。数据方面，MIMIC-IV 使用 24 小时 ICU landmark 的 13321 次 ICU 住院和 2649 例死亡，Nomao 使用 33999 条记录和 89 数值、29 类别字段，四阶段划分保持患者和实体组完整且预处理首次出现后冻结。局限性包括记录局部状态在预测后丢弃、不跨批次关联患者、Nomao 补全的监督设置与部分基线不同、Nomao 中 CPI 的 NLL 远差于 EWC（95.4706 对 5.4878），且无转移和风险专用消融提示完整模型并非所有指标最优。
