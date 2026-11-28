---
title: Data Scaling Laws in Imitation Learning for Robotic Manipulation
title_zh: 机器人操作模仿学习中的数据缩放定律
authors: "Fanqi Lin, Yingdong Hu, Pingyue Sheng, Chuan Wen, Jiacheng You, Yang Gao"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/88b7b2c896506daabc8d3fd587055167-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 8.0
evidence: 跨环境与物体的规模化机器人数据采集以研究数据缩放定律
tldr: 机器人操作策略的泛化受限于数据规模，但数据缩放是否像视觉与语言领域那样有效尚不清楚。作者系统采集跨多个环境、物体与演示数量的操作数据，开展大规模实证研究，分析策略泛化性能随数据规模变化的规律。结果显示数据规模与泛化能力呈稳定幂律关系，为可扩展的机器人数据采集与数据集构建提供了定量指导。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-pislzg7ktl
canonical_id: "work:2d8e4ae3f58ef2f289f45868"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/88b7b2c896506daabc8d3fd587055167-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/88b7b2c896506daabc8d3fd587055167-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 3119, \"height\": 1775}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-002.webp\", \"caption\": \"\", \"page\": 16, \"index\": 2, \"width\": 6795, \"height\": 2067}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-003.webp\", \"caption\": \"\", \"page\": 16, \"index\": 3, \"width\": 6795, \"height\": 2067}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-004.webp\", \"caption\": \"\", \"page\": 17, \"index\": 4, \"width\": 6795, \"height\": 2067}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-005.webp\", \"caption\": \"\", \"page\": 17, \"index\": 5, \"width\": 6795, \"height\": 2058}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-006.webp\", \"caption\": \"\", \"page\": 17, \"index\": 6, \"width\": 5085, \"height\": 2287}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-007.webp\", \"caption\": \"\", \"page\": 18, \"index\": 7, \"width\": 4736, \"height\": 5841}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-008.webp\", \"caption\": \"\", \"page\": 19, \"index\": 8, \"width\": 4725, \"height\": 5509}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-009.webp\", \"caption\": \"\", \"page\": 20, \"index\": 9, \"width\": 4728, \"height\": 4981}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-010.webp\", \"caption\": \"\", \"page\": 21, \"index\": 10, \"width\": 4732, \"height\": 5158}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-011.webp\", \"caption\": \"\", \"page\": 29, \"index\": 11, \"width\": 1886, \"height\": 1061}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-pislzg7ktl/fig-012.webp\", \"caption\": \"\", \"page\": 29, \"index\": 12, \"width\": 1745, \"height\": 1897}]"
motivation: 机器人操作策略泛化差，数据规模与泛化能力之间的定量关系尚不明确。
method: 在大量环境、物体与演示数量上系统采集模仿学习数据，开展数据缩放实证研究。
result: 实验揭示策略泛化性能随数据规模呈稳定规律增长，可支撑零样本跨物体部署。
conclusion: 数据缩放定律为机器人数据采集规模与数据集构建提供了定量依据。
paper_media_checked: true
reading_section: deep
---

## 摘要
数据缩放已经彻底改变了自然语言处理和计算机视觉等领域，使模型具备出色的泛化能力。本文研究机器人领域，尤其是机器人操作中是否存在类似的数据缩放定律，以及适当的数据缩放能否产生单任务机器人策略，使其能够在任意环境中对同一类别中的任意物体进行零样本部署。为此，我们对模仿学习中的数据缩放进行了全面的实证研究。通过在大量环境和物体上收集数据，我们研究策略的泛化性能如何随训练环境数量、物体数量和演示数量的变化而变化。在整个研究中，我们在严格的评估协议下收集了超过40,000条演示，并执行了超过15,000次真实世界机器人 rollout。我们的发现揭示了若干有趣的结果：策略的泛化性能与环境数量和物体数量大致呈幂律关系。环境和物体的多样性远比演示的绝对数量重要；一旦每个环境或每个物体的演示数量达到某一阈值，额外演示的影响就微乎其微。基于这些洞见，我们提出了一种高效的数据收集策略。在四名数据收集人员工作一个下午的情况下，我们收集到了足够的数据，使两个任务的策略在新环境中面对未见过的物体时达到约90%的成功率。

## Abstract
Data scaling has revolutionized fields like natural language processing and computer vision, providing models with remarkable generalization capabilities. In this paper, we investigate whether similar data scaling laws exist in robotics, particularly in robotic manipulation, and whether appropriate data scaling can yield single-task robot policies that can be deployed zero-shot for any object within the same category in any environment. To this end, we conduct a comprehensive empirical study on data scaling in imitation learning. By collecting data across numerous environments and objects, we study how a policy’s generalization performance changes with the number of training environments, objects, and demonstrations. Throughout our research, we collect over 40,000 demonstrations and execute more than 15,000 real-world robot rollouts under a rigorous evaluation protocol. Our findings reveal several intriguing results: the generalization performance of the policy follows a roughly power-law relationship with the number of environments and objects. The diversity of environments and objects is far more important than the absolute number of demonstrations; once the number of demonstrations per environment or object reaches a certain threshold, additional demonstrations have minimal effect. Based on these insights, we propose an efficient data collection strategy. With four data collectors working for one afternoon, we collect sufficient data to enable the policies for two tasks to achieve approximately 90\% success rates in novel environments with unseen objects.

---

## 论文详细总结（自动生成）

# 论文总结：机器人操作模仿学习中的数据缩放定律

## 1. 核心问题与整体含义
- **研究动机**：数据缩放已在 NLP、CV 中形成较明确的缩放定律，显著提升模型泛化能力；但机器人操作领域尚缺乏系统性的数据缩放定律，导致大规模机器人数据采集缺少定量指导。
- **核心问题**：机器人操作模仿学习中是否存在类似的数据缩放规律？适当扩大数据规模能否训练出**单任务策略**，使其在**未见环境**中对**同类未见物体**实现零样本部署？
- **研究边界**：论文聚焦“环境泛化”和“物体泛化”两个维度，不研究任务级泛化；目标不是多任务通用策略，而是可作为技能原语的单任务可泛化策略。
- **整体含义**：论文试图回答“应缩放什么样的数据、如何高效采集数据”，为大规模机器人数据集构建和单任务策略零样本部署提供实证依据。

## 2. 方法论
- **核心思想**：将数据规模形式化为环境数 \(M\)、物体数 \(N\)、每个环境-物体组合的演示数 \(K\)，通过控制这些变量采集真实人类演示，训练行为克隆策略，并分析策略在未见环境/物体上的测试得分 \(S\) 如何随 \(M,N,K\) 变化。
- **数据采集**：使用手持夹爪 UMI 在多样真实环境中采集人类演示，利用其便携性在不同场景间快速切换；SLAM 跟踪约 90% 演示有效。
- **策略学习**：采用 Diffusion Policy，以 CNN U-Net 作为噪声预测网络，并用 DDIM 降低推理延迟实现实时控制。
- **关键改进**：
  - 使用 **DINOv2 ViT-L/14** 视觉编码器并进行全量微调，优于 ImageNet ResNet、CLIP ViT、从头训练、冻结特征和 LoRA。
  - 引入 ACT 中的 **temporal ensemble**，对重叠动作序列进行指数加权平均，平滑动作切换。
- **缩放律形式**：定义最优性差距 \(Y=1-S\)，拟合幂律
  \[
  Y=\beta X^{\alpha},\quad \log Y=\alpha\log X+\log\beta
  \]
  其中 \(X\) 分别为训练物体数、环境数或环境-物体对数。演示数与性能未呈现清晰幂律，而是先快速上升后饱和。
- **评估协议**：仅在未见环境/物体上测试；使用测试员分步评分并归一化为 0–1 的 normalized score，每步最高 3 分；成功率作为辅助指标。采用盲测、随机策略顺序、相同初始条件，以减少主观偏差。

## 3. 实验设计
- **任务与场景**：自建真实世界实验，包括 Pour Water、Mouse Arrangement 两个主任务，以及 Fold Towels、Unplug Charger 两个验证任务。任务涵盖抓取、倒水、放置、推动对齐、折叠可变形物体、拔出充电器等操作。
- **数据与 benchmark**：没有使用公开标准 benchmark，而是构建真实世界评测协议；收集超过 40,000 条演示，执行超过 15,000 次真实机器人 rollout。
- **主要变量实验**：
  - 物体泛化：固定环境，改变训练物体数。
  - 环境泛化：固定物体，改变训练环境数。
  - 环境-物体联合泛化：每个环境配一个独特物体，改变环境-物体对数量。
  - 演示数量：改变每个环境/物体或总演示数，观察饱和阈值。
  - 每环境多物体：比较每环境 1 个物体与多个物体的收益。
- **模型侧对比**：DINOv2 全量微调 vs 从头训练、冻结 DINOv2、LoRA；ViT-S/B/L 视觉编码器规模；small/base/large 动作 U-Net 规模；并比较 MSE 与真实测试得分。
- **验证实验**：将基于缩放律提出的采集策略应用于两个新任务，每任务采集 32 个环境-物体对、每对 50 条演示，在 8 个未见环境中评估。

## 4. 资源与算力
- 文中报告：最大数据集策略训练 75 个 epoch，总计约 \(5\times10^5\) 训练步，在 **8 张 A800 GPU** 上耗时 **75 小时**；最小数据集策略训练 800 个 epoch，约 \(5.3\times10^4\) 步。
- 模型参数量：视觉编码器与噪声预测网络合计超过 **3.96 亿参数**；训练使用 BFloat16。
- 推理部署使用 **NVIDIA 4090 GPU（24 GB）**。
- **未完整报告**所有策略、所有消融实验的总 GPU 时和总算力消耗，仅给出代表性训练配置。

## 5. 实验数量与充分性
- **实验规模较大**：两个主任务在物体、环境、环境-物体对三组泛化实验中各训练约 21 个策略，每个策略在 8 个未见环境/物体上进行多次真实 rollout；另有每环境多物体实验约 20 个策略、演示数量实验 8 个策略，以及模型规模与训练策略消融。
- **验证充分性**：在 4 个任务上验证数据采集策略，每任务约 32 个环境-物体对、每对 50 条演示，并在 8 个未见环境中评估；总真实 rollout 超过 15,000 次，规模在真实机器人研究中较突出。
- **公平性设计**：训练数据采用嵌套包含关系，保证不同数据量策略分布一致；根据数据量调整训练 epoch；盲测中随机化策略顺序并保持相同初始条件；报告 95% 置信区间。
- **客观性限制**：主要指标依赖测试员评分，存在主观性；不同评测批次之间环境和初始位置不同，作者明确说明跨批次不可直接比较；部分配置每策略约 40 次 rollout，成功率方差仍可能较大。

## 6. 主要结论与发现
- **幂律关系**：策略对未见物体、未见环境或二者联合的泛化能力，分别与训练物体数、环境数、环境-物体对数呈近似幂律关系；最优性差距随数据多样性增加而按幂律下降，相关系数较高。
- **多样性比演示数量更重要**：增加环境和物体多样性远比单纯增加每个环境/物体的演示数有效；每环境/物体演示数超过阈值后收益迅速饱和。
- **环境泛化通常比物体泛化更难**：环境数增加带来的初期性能提升斜率通常低于物体数增加；联合改变环境和物体时多样性最高，演示数收益饱和更快。
- **高效采集策略**：尽可能增加环境数量，每个环境只放一个独特操作物体；当环境-物体对达到约 32 个、每对约 50 条演示时，通常足以训练出较强泛化策略。环境数较大时，每环境增加多个物体收益可忽略。
- **演示饱和阈值**：在推荐设置下，8、16、32 个环境-物体对分别在约 400、800、1600 条总演示附近饱和。
- **模型侧发现**：视觉编码器的预训练和全量微调至关重要，且视觉编码器规模增大带来稳定提升；动作扩散 U-Net 规模增大并未带来性能提升。
- **实际效果**：四个任务在 8 个未见环境中成功率约 85%–92.5%；两个新任务仅用四名采集员一个下午的数据采集即可达到约 90% 成功率。

## 7. 优点
- **真实世界大规模实证**：40,000+ 演示、15,000+ rollout，在真实机器人操作研究中规模较大，结论比纯仿真更具实践参考价值。
- **问题定义清晰**：将泛化分解为环境和物体两个维度，并系统控制 \(M,N,K\)，便于分析数据多样性的独立贡献。
- **评估协议较严格**：只在未见环境/物体上测试，采用盲测、随机顺序、相同初始条件，并报告置信区间。
- **结论可操作**：提出“多环境、每环境一物体、每对约 50 演示、约 32 对”的采集策略，并用两个新任务验证，具有较强工程指导意义。
- **幂律拟合提供预测工具**：可基于小规模实验外推更大数据需求，尽管外推仍需验证。
- **模型侧初步探索有价值**：指出视觉编码器规模有效而动作 U-Net 规模无效，为后续架构设计提供线索。

## 8. 不足与局限
- **任务覆盖有限**：仅在 4 个任务上验证，任务类型和难度有限；更复杂、长时程或高精度灵巧操作可能需要更多演示，结论外推需谨慎。
- **仅研究单任务模仿学习**：未涉及任务级泛化、语言条件策略、多任务通用策略和强化学习；结论不能直接推广到通用机器人基础模型。
- **算法与设备单一**：仅使用 Diffusion Policy 和 UMI 采集，未比较其他模仿学习算法、数据质量控制和不同采集硬件对缩放律的影响。
- **评估主观性与批次限制**：测试员评分虽分步细化，但仍含主观偏差；不同评测批次不可直接比较，可能限制跨实验配置的严格统计比较。
- **幂律拟合数据点少**：每个拟合仅约 6 个数据点，未拟合带不可约误差的三参数模型；对更大规模数据的预测尚未实验验证。
- **模型规模实验有限**：模型侧实验主要在 Pour Water 单任务上进行，动作 U-Net 规模不提升的结论可能依赖当前架构和数据规模。
- **算力报告不完整**：仅报告代表性训练配置，未给出全部策略和消融实验的总算力消耗。
- **应用限制**：UMI 依赖 SLAM，在弱纹理环境和大遮挡物体场景下可能失败；数据采集成本虽降低，但真实世界大规模采集仍受人力、场地和硬件限制。

（完）
