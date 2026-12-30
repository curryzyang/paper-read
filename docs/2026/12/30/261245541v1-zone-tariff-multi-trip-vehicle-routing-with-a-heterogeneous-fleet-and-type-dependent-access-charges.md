# Zone-Tariff Multi-Trip Vehicle Routing with a Heterogeneous Fleet and Type-Dependent Access Charges

- 区域：精读区
- 排名：5
- 匹配度：4.6/10
- 来源：arxiv
- 作者：Eduardo Salazar-Treviño, José Emmanuel Gómez-Rocha
- 机构：Universitat Politècnica de Catalunya, Tecnológico de Monterrey
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.45541v1) · [PDF](https://arxiv.org/pdf/2612.45541v1)

## TLDR
This paper introduces and solves a zone-tariff multi-trip heterogeneous-fleet vehicle routing problem with type-dependent daily access charges via an arc-based formulation and Dantzig–Wolfe column generation over complete vehicle-days, achieving small optimality gaps and showing that access charges and low-emission zones can reshape fleet choices and raise transport costs even when the charge is never paid.

## Abstract
We study a multi-trip vehicle routing problem with a heterogeneous fleet in which transport is priced through the tariffs of logistics service providers. The price of each trip depends on the farthest zone reached, the load band, and the vehicle type, and not on the distance traveled. Each vehicle also pays a type-dependent charge, at most once per day, for every restricted area that it serves, such as a low-emission zone or a congestion cordon. We propose an arc-based formulation and a column-generation method based on a Dantzig-Wolfe reformulation whose columns are complete vehicle-days. The method finds solutions of optimal value in all the instances with 15 customers, and its average gaps are at most 2.0% with up to 45 customers and 3.9% with 60. With 45 customers, the arc-based formulation has an average gap of 43.8% after one hour, and its solutions are 23.1% more expensive. We also analyze the design of access charges. When electric vans are exempt and few customers are located in the cordon, moderate charges remove most trucks from it. When the demand in the cordon is high, further increases raise the cost and lead to smaller trucks rather than to fewer trucks. Finally, we apply the method to an instance with 60 stores in London, built from real locations, road distances, and published access charges, with constructed demands and tariffs. The gaps are below 2%, and the results show that a low-emission zone can increase the transport cost even when its charge is never paid, because it changes the vehicles used.


## 精读解读（中文）
### 一、研究动机
实际外包配送中，物流服务商常按最远服务区域、载重带和车型收费，而非按行驶距离收费；城市低排放区或拥堵收费区还按车辆每日最多收取一次、且金额随车型变化，导致同一车辆日多次行程共享接入费。现有区域费率路径研究通常把每次行程独立定价，多行程路径研究又多用距离或时间成本，尚未将区域—载重费率、绕行限制、异质车队和按车辆日共享的接入费统一建模。

### 二、技术方案（Method）
论文构建区域费率多行程异质车队路径问题：输入包括客户需求与位置、区域划分与最远到达区域、载重带费率、车型和可用车辆日数量、工作时间上限、绕行与路线长度限制、各受限区域按车型的每日接入费。作者先给出弧基混合整数线性规划，再建立按车型的路线池公式和Dantzig-Wolfe重构，其中列表示完整车辆日，包含该车辆日执行的多次行程、行程顺序、车型选择及各受限区域共享接入费；通过列生成求解受限主问题并用定价问题生成新车辆日列，定价中以每个受限区域一个二元变量刻画是否支付该区域费用而无需枚举暴露模式，最后通过路线重组步骤由列生成解恢复整数可行解，并报告下界与可行上界之间的间隙。

### 三、结果（Result）
求解器在全部15客户实例上得到最优值；客户数不超过45时平均间隙至多2.0%，60客户时平均间隙至多3.9%。作为对比，45客户实例上弧基公式运行1小时后平均间隙为43.8%，所得解比列生成方法贵23.1%。管理分析显示：当电动货车豁免且收费区内客户较少时，中等接入费可使大多数卡车不再进入收费区；当收费区内需求较高时，继续提高费用主要推高总成本并促使使用更小车型，而不是减少卡车数量。伦敦60门店实例使用真实位置、道路距离和公布的接入费，构造需求与费率后间隙低于2%，且低排放区即使其费用从未实际支付，也可能因改变车型选择而提高运输成本。

### 四、结论（Conclusion）
该研究将区域—载重费率、多行程车辆日、异质车队和按车型且按日共享的接入费整合为一个可求解的路径优化问题，表明基于完整车辆日的列生成在中小规模实例上能提供高质量下界和整数解，显著优于直接求解弧基公式。政策含义是接入费不仅通过直接缴费影响成本，还会通过车型与车辆日组织方式改变配送结构；因此评估低排放区或拥堵收费时不能只看收费是否被触发，还应考察其对车队构成和运输成本的结构性影响。

### 五、方法论与关键技术细节
模型的关键特征是行程成本取决于最远区域、载重带和车型而不直接取决于距离，且每个车辆日对每个受限区域最多支付一次类型相关接入费，因此成本对弧和单次行程均不可加。列生成主问题采用集合划分形式覆盖客户并分配车型车辆日，定价问题需同时满足载重、区域费率、绕行和路线长度限制、车辆日工作时间以及跨行程共享接入费逻辑；由于收费区数量有限，用每区域一个二元变量即可表示车辆日是否暴露于该区域。计算实验覆盖15、45和60客户规模，比较指标为相对于最优值或最佳下界的间隙以及1小时弧基公式结果；伦敦案例的需求和费率是构造的，真实数据包括门店位置、道路距离和公布接入费。局限性在于最高测试规模为60客户，列生成结果以平均间隙衡量而非全部证明最优，伦敦应用的需求与费率并非完全实测数据，且方法依赖显式或隐式可枚举的车辆日与行程生成能力。
