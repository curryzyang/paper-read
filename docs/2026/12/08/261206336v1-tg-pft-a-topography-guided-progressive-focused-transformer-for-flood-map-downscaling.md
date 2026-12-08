# TG-PFT: A Topography-Guided Progressive Focused Transformer for Flood Map Downscaling

- 区域：精读区
- 排名：10
- 匹配度：4.0/10
- 来源：arxiv
- 作者：Zihao Luo, Zhonghou Xu, Conrad Zorn, Emily M. Lane, Trevor Carey-Smith, Jingfeng Zhang, Yifan Yang
- 机构：Shanghai Key Laboratory of Multimodal Embodied AI, University of Auckland, Wuhan University, Fudan University, Earth Sciences New Zealand
- 链接：[arXiv / Source](http://arxiv.org/abs/2612.06336v1) · [PDF](https://arxiv.org/pdf/2612.06336v1)

## TLDR
The paper proposes TG-PFT, a topography-guided progressive focused Transformer that fuses fine-grid topography at multiple scales and addresses dry–flooded cell imbalance to accurately and rapidly downscale coarse-grid flood maps into fine-grid water depth and flow velocity maps, outperforming existing models and releasing a public benchmark.

## Abstract
Flood warning and emergency response require timely, accurate, and spatially detailed flood maps. Fine-grid hydrodynamic simulations provide such maps but are computationally expensive. Coarse-grid simulations are faster but less accurate and lack spatial detail. Flood map downscaling addresses this trade-off by refining coarse-grid flood maps onto a fine grid. Recent studies use deep learning models from image super-resolution to learn this refinement. However, these studies do not fully exploit the fine-grid topography as guidance and overlook the severe imbalance between dry and flooded cells. We therefore propose the Topography-Guided Progressive Focused Transformer (TG-PFT) with multi-scale topographic guidance, which fuses the fine-grid topography at every scale during upsampling. To mitigate the imbalance between dry and flooded cells, we introduce an ordinal classification term and severity-balanced sampling. TG-PFT is trained on 18 flood scenarios forced by spatially and temporally varying design rainfall and a mean high water spring tide in the Gisborne catchment, New Zealand, and evaluated on six other scenarios and Ex-Tropical Cyclone Gabrielle. Results show that TG-PFT accurately reproduces the flooded extent and the values of the fine-grid water depth and flow velocities, while outperforming three existing flood map downscaling models. From a downscaling factor of 2 to 16, the speed-up over the fine-grid simulation rises from 2.78 to 144.79 with no observed decline in performance. We release the paired coarse- and fine-grid flood maps of the water depth and the flow velocities at four downscaling factors as a public benchmark to advance research on flood map downscaling.


## 精读解读（中文）
### 一、研究动机
洪水预警与应急响应需要及时、准确且空间精细的洪水图，但精细网格水动力模拟计算代价高，粗网格模拟虽快却丢失空间细节并误判淹没范围。现有深度学习降尺度方法未充分利用精细地形作为全过程引导，也忽视了干湿单元严重不平衡导致模型偏向干燥多数。因此作者提出地形引导的渐进聚焦Transformer，以粗网格模拟成本获得精细网格洪水图。

### 二、技术方案（Method）
以BG-Flood在粗、细网格上模拟的水深与x/y方向流速为输入输出，将洪水图降尺度建模为以精细地形为引导的引导超分辨率问题；TG-PFT基于SwinIR/PFT，在上采样的每个尺度融合精细DEM、粗糙度、坡度、坡向、TWI和AOI掩膜等多尺度地形特征，并用渐进聚焦注意力增强相关特征。训练损失为L1回归项加序数分类项，将单元划分为不同淹没严重等级以缓解干湿不平衡；同时采用严重度平衡采样选择训练样本。模型在18个设计降雨与潮位情景上训练验证，在6个情景和Gabrielle气旋上测试，并评估2至16倍降尺度因子。

### 三、结果（Result）
TG-PFT能准确重建精细网格淹没范围、水深和流速，水深与流速的CSI分别为0.766–0.908和0.602–0.815，NSE分别为0.804–0.985和0.684–0.925，RMSE分别为0.056–0.154 m和0.033–0.070 m/s。在100年一遇情景和Gabrielle气旋上，它优于UNet、SwinFlood和RSwinUNet三种现有降尺度模型；消融表明各地形引导与不平衡处理组件均有贡献。降尺度因子从2增至16时，相对细网格模拟加速比从2.78升至144.79，且未观察到性能下降。

### 四、结论（Conclusion）
研究表明，将精细地形在多尺度上持续注入Transformer上采样过程，并结合面向淹没严重度的损失与采样策略，可在显著降低计算成本的同时较准确地恢复精细洪水图。该方法为实时洪水预警和应急决策提供了兼顾效率、精度与空间细节的可行途径，并发布了多降尺度因子的粗-细网格配对基准数据以推动该方向研究。

### 五、方法论与关键技术细节
实验区为新西兰Gisborne流域约2652 km²，24个情景由空间非均匀、时间变化的2至1000年设计降雨和平均高潮位潮汐驱动，训练/验证18个、测试6个并另测Gabrielle气旋；评价不仅用全图聚合指标，还按淹没严重度、时间步和地形分组。关键实现包括L1加序数分类损失、严重度平衡采样、多尺度地形融合和PFT注意力；模型为确定性降尺度，未刻画预报不确定性，且训练与验证依赖特定流域的模拟情景，跨流域泛化与极端事件外推仍需进一步检验。
