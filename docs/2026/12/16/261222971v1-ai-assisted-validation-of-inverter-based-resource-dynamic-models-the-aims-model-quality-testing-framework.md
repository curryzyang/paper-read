# AI-assisted Validation of Inverter-based Resource Dynamic Models: The AIMS Model Quality Testing Framework

- 区域：精读区
- 排名：8
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Dipayan Banik, Shirin Massoumi, Zach Mooneyhan, Sridhar Bala Subramanian
- 机构：Danovo Energy Solutions
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.22971v1) · [PDF](https://arxiv.org/pdf/2612.22971v1)

## TLDR
This paper presents the AI-assisted AIMS Model Quality Testing framework, which automates PSS/E and PSCAD validation of inverter-based resource dynamic models using deterministic simulation metrics combined with a multi-agent LLM layer to produce auditable pass/fail verdicts with calibrated confidence scores.

## Abstract
The rapid growth of inverter-based resources (IBR) has changed transmission interconnection studies. As IBRs now dominate interconnection queues across North America, the model quality testing (MQT) process required to validate dynamic models in PSS/E and PSCAD has become a primary bottleneck. Manual validation is time-intensive and prone to inconsistency across engineering teams. By the end of 2023, over 12,000 active projects representing approximately 2,600 GW were awaiting interconnection study completion, with a median time-in-queue approaching five years. This paper presents the Automated Interconnection Management System (AIMS) Model Validation Framework, an AI-assisted tool that automates the MQT test suite required for IBR interconnection approval. The system ingests PSS/E and PSCAD dynamic models and executes flat start, low- and high-voltage ride-through (LVRT/HVRT), small voltage and frequency disturbance, system strength, phase angle jump, and frequency step tests, aligned with ERCOT MQT requirements and adaptable to other ISO/RTO frameworks. We describe a file-routing layer that separates PSS/E and PSCAD bundles, an orchestrator that runs both simulators concurrently, a channel-alignment layer that normalizes signal names and point-of-interconnection scoring, and a multi-agent AI layer comprising a router with comparison, summary, and question-answer sub-agents. The AI layer fuses deterministic metrics (Pearson correlation, normalized RMS error, peak/mean deviation) with a large language model verdict to produce pass/fail decisions with a calibrated confidence score. A walkthrough demonstrates the pipeline on a representative HVRT scenario. Near-term priorities include expanded ISO/RTO compatibility and broader generation-technology coverage, alongside the reproducibility and audit requirements that distinguish acceptable AI use in regulated interconnection studies.


## 精读解读（中文）
### 一、研究动机
随着北美IBR并网队列激增至2023年底逾1.2万个活跃项目、总容量约2600 GW、中位排队时间接近5年，PSS/E与PSCAD双动态模型的模型质量测试（MQT）审核成为主要并网瓶颈。现行MQT审核基本依赖人工：拆分子系统归档、配置两套仿真器、执行完整ERCOT测试集、跨仿真器通道对齐并逐条比对验收阈值，流程耗时且不同工程团队/项目周期之间结果不一致。论文因此提出AI辅助的AIMS模型质量测试框架，目标是自动化整套MQT测试并产出可审计的首轮审核结论。

### 二、技术方案（Method）
框架以提交的PSS/E（.sav/.dyr）与PSCAD（.pscx等）模型包和配置为输入，按四阶段流水线执行：（A）通道对齐层将两套仿真器的信号归一化，并依据确定性打分启发式优先选取POI处的代表性通道对（符合ERCOT要求在POI评分）；（B）对每对对齐通道计算最大绝对偏差、平均绝对偏差、归一化RMSE与Pearson相关系数，按通道类型阈值给出逐通道通过/失败标志；（C）多智能体AI层采用router加三个专家子智能体（comparison产出逐通道判定、置信度、推理轨迹与后续建议；summary生成审计用紧凑技术摘要；Q&A支持审阅者基于同一证据库交互查询），子智能体只做解释不重算指标，固定系统提示与受限采样，LLM异常时退回仅由确定性指标计算的判定并相应下调置信度；（D）置信度融合按 C=0.6·C_LLM+0.4·C_num 加权，数值侧置信度由平均相关性、通道类型覆盖率与通过率按0.3/0.3/0.4比例组成，融合分映射为高（≥0.9）/中（0.7–0.9）/低（<0.7）三档以触发人工复核。全流程以会话ID持久化各智能体输入输出与审计轨迹，最终输出Word/PDF报告，审阅者可覆盖编辑但底层记录不可变。

### 三、结果（Result）
作者在代表性光伏电站双模型上端到端演示HVRT场景：POI电压（PSS/E POI与PSCAD Vpoi_AMS）在全包络内偏差小于1%，通过2%电压阈值；有功功率事件前均约300 MW，暂态峰值357 MW对325 MW，偏差约9%，在10%暂态容差内，持续过压段为341 MW对319 MW并恢复至300 MW，判定通过；频率全程在额定值0.01 Hz内，边界处约0.005 Hz暂态波动远低于0.5 Hz暂态/0.1 Hz稳态阈值，判定通过；无功功率在一种工况下两条曲线紧密跟随（稳态收敛到-97与-98 MVAR）判定通过，在另一工况下明显分歧——PSS/E在t=10 s短暂冲至135 MVAR后接近零（PPC触发Q_min限值），而PSCAD立即吸收约-92 MVAR并保持反向行为，被比较智能体判为失败。

### 四、结论（Conclusion）
AIMS框架将ERCOT MQT整套测试（平启动、LVRT/HVRT、小幅电压与频率扰动、系统强度、相角跳变、多频率阶跃剖面）自动化并在PSS/E与PSCAD上并行执行，形成“确定性优先、AI在解释层”的四阶段管线，其架构隔离直接规避了通用LLM在受监管并网流程中的失效模式。框架不取代工程师，而是把工程人力从机械复现转向结果解读与工程判断覆盖，为每份IBR提交提供一致、可审计、可复现的首轮审核。作者强调这类结构化工具在当前北美国并网队列规模下已非可选项，而是阻止模型验证瓶颈继续扩张的手段。

### 五、方法论与关键技术细节
关键实现细节：阈值默认与ERCOT MQT对齐——稳态电压误差2%、有功/无功偏差5%、频率偏差0.1%、全局相关系数下限0.95，另设10%有功暂态容差与0.5 Hz暂态频率阈值；融合权重0.6/0.4与数值侧0.4/0.3/0.3为保守默认值而非经实证标定的原则，作者明确建议基于人工评级MQT审核语料做经验调参，且需防止强LLM判定压过确定性证据所支持的置信度；实现采用Amazon Bedrock上的Claude Opus，所有AI调用均为可选（审阅者可接受、覆盖或完全关闭AI层），LLM失败时有确定性回退并降低置信度；对齐逻辑优先选POI测量而非电站集电系统内部节点，体现ERCOT POI验收要求。局限性：阈值与测试集仅覆盖ERCOT，其他ISO/RTO需逐家阈值集与可能的新增测试类型；对齐词典尚不完善，生成技术覆盖范围有待扩大；比较智能体的解释性判定反映其系统提示中编码的工程判断，而非更广泛审阅群体的共识；置信度融合权重尚未校准。
