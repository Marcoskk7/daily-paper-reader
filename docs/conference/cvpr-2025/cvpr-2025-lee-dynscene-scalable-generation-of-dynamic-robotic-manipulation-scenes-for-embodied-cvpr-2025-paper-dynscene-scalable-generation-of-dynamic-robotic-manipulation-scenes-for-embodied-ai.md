---
title: "DynScene: Scalable Generation of Dynamic Robotic Manipulation Scenes for Embodied AI"
title_zh: DynScene：面向具身智能的可扩展动态机器人操作场景生成
authors: "Lee, Sangmin, Park, Sungyong, Kim, Heewon"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Lee_DynScene_Scalable_Generation_of_Dynamic_Robotic_Manipulation_Scenes_for_Embodied_CVPR_2025_paper.pdf"
tags: ["query:robot-data"]
score: 9.0
evidence: 基于扩散模型生成动态操作场景与动作轨迹
tldr: 机器人操作依赖大规模高质量数据集，但现有采集流程缓慢昂贵且依赖人工。作者提出DynScene，一个基于扩散模型的框架，可直接从文本指令生成动态机器人操作场景。方法将生成分解为静态场景合成与动作轨迹生成两个阶段，并通过场景精炼提升真实性与物理可行性。该工作实现了细粒度控制与多样化的数据合成，为具身智能提供可扩展的操作数据生成途径。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper
canonical_id: "work:189e39f58200afeadfc264c3"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 882, \"height\": 503}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 799, \"height\": 514}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 629, \"height\": 392}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 566, \"height\": 391}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper/fig-005.webp\", \"caption\": \"\", \"page\": 6, \"index\": 5, \"width\": 566, \"height\": 385}]"
motivation: 具身操作需要大规模高质量数据集，但现有采集流程缓慢昂贵且高度依赖人工。
method: 提出基于扩散的框架，从文本指令生成动态操作场景，分解为静态场景合成与动作轨迹生成两阶段并做场景精炼。
result: 方法实现细粒度控制与多样化生成，提升了场景的真实性与物理可行性。
conclusion: 该框架为具身AI提供了可扩展的动态操作场景与轨迹数据生成方案。
paper_media_checked: true
reading_section: deep
---

## 摘要
具身智能中的机器人操作关键依赖于能够反映真实物体交互和物理动力学的大规模高质量数据集。然而，现有数据采集流程往往缓慢、昂贵，且严重依赖人工。我们提出 DynScene，一个基于扩散的框架，可直接从文本指令生成动态机器人操作场景。与仅关注静态环境或孤立机器人动作的先前方法不同，DynScene 将生成分解为两个阶段：静态场景合成和动作轨迹生成，从而实现细粒度控制与多样性。我们的模型通过场景细化（布局采样、四元数量化）增强真实感和物理可行性，并利用残差动作表示实现动作增强，从单一静态配置生成多条多样化轨迹。实验表明，与人工构建数据相比，DynScene 的生成速度快 26.8 倍，准确率是人工数据的 1.84 倍，动作多样性高 28%。此外，使用 DynScene 训练的智能体在复杂操作任务中的成功率最高提升 19.4%。我们的方法为机器人学习中的可扩展自动化数据集生成铺平了道路。

## Abstract
Robotic manipulation in embodied AI critically depends on large-scale, high-quality datasets that reflect realistic object interactions and physical dynamics. However, existing data collection pipelines are often slow, expensive, and heavily reliant on manual efforts. We present DynScene, a diffusion-based framework for generating dynamic robotic manipulation scenes directly from textual instructions. Unlike prior methods that focus solely on static environments or isolated robot actions, DynScene decomposes the generation into two phases static scene synthesis and action trajectory generation allowing fine-grained control and diversity. Our model enhances realism and physical feasibility through scene refinement (layout sampling, quaternion quantization) and leverages residual action representation to enable action augmentation, generating multiple diverse trajectories from a single static configuration. Experiments show DynScene achieves 26.8x faster generation, 1.84x higher accuracy, and 28% greater action diversity than human-crafted data. Furthermore, agents trained with DynScene exhibit up to 19.4% higher success rates across complex manipulation tasks. Our approach paves the way for scalable, automated dataset generation in robot learning.

---

## 论文详细总结（自动生成）

# DynScene 论文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：具身智能中的机器人操作依赖大规模、高质量、能反映真实物体交互与物理动力学的数据；但真实数据采集慢、贵、危险，仿真数据构建与配对仍大量依赖人工。
- **关键缺口**：已有工作大多将“静态场景生成”和“机器人动作生成”分开处理。静态场景生成方法（如 DiffuScene、PhyScene）只生成环境，动作生成方法（如 SynthER、MTDIFF）只生成轨迹；二者独立时容易出现物体位置不可达、碰撞、动作与场景不匹配等物理冲突。
- **整体含义**：论文提出 DynScene，将动态操作场景定义为“静态场景 + 动作序列”，从自然语言指令联合生成二者，并用物理仿真过滤无效样本。其目标是实现可扩展、自动化、物理可行的机器人操作数据生成，为具身智能智能体训练提供新范式。

## 2. 方法论

### 2.1 核心思想

- 将动态场景表示为二元组 \((s,a)\)：\(s\) 为初始静态场景，\(a\) 为任务指令 \(y\) 驱动的机器人动作序列。
- 采用两阶段扩散生成：
  1. **静态场景合成**：根据文本指令生成机器人、目标物体及初始状态；
  2. **动作轨迹生成**：以静态场景为条件生成末端执行器动作序列。
- 通过布局采样、四元数量化、残差动作表示、动作增强和仿真验证，提高物理可行性与数据多样性。

### 2.2 数据表示

- **静态场景**：\(s=[o,r,z]\)。
  - 物体 \(o=[p_{obj},q_{obj},c,v,f,s_{init},s_{goal}]\)，包括位置、四元数朝向、类别、尺寸、32 维点云形状编码、初始/目标状态。
  - 机器人 \(r=[p_{base},q_{base},p_{ee0},q_{ee0},g_0]\)，包括基座位置与朝向、末端执行器初始位姿、夹爪状态。
  - \(z\) 为房间布局，包括干扰物和结构元素。
- **动作**：第 \(k\) 步动作 \(a_k=[\Delta p_{ee,k},\Delta q_{ee,k},g_k]\)，其中位置和朝向均为相对上一步的残差变化，即 \(\Delta p_{ee,k}=p_{ee,k}-p_{ee,k-1}\)，\(\Delta q_{ee,k}=q_{ee,k}-q_{ee,k-1}\)。残差表示使同一任务的动作可跨不同静态场景复用。

### 2.3 静态场景生成与精炼

- **条件扩散模型**：前向过程逐步加高斯噪声，反向过程在文本指令 \(y\) 条件下迭代去噪；训练目标为预测噪声，采用 U-Net 去噪网络，并通过预训练语言模型将指令嵌入注意力层。
- **布局采样**：生成时省略房间布局 \(z\)，从现有布局数据中采样与预测物体/机器人基座位置最接近的布局，以降低碰撞和不可达风险。
- **四元数量化**：对预测的物体朝向按固定间隔 \(\delta\) 量化，避免因微小朝向误差导致物体在重力下倾倒或关节物体状态改变。

### 2.4 动作生成、增强与过滤

- **条件扩散动作生成**：以静态场景 \(s\) 为条件，生成完整 \(K\) 步动作序列 \(a_0=[a_1,\dots,a_K]\)，训练目标同样是噪声预测。
- **动作增强**：由于动作采用残差表示且与静态场景解耦，可将多个静态场景与多个动作组合，例如 10 个场景 × 10 组动作得到 100 个动态场景；还可将不同状态学到的动作迁移到新状态，如从 10cm 抓取扩展到 20cm/30cm。
- **仿真验证过滤**：使用 Isaac Sim 和 ARNOLD 的成功阈值验证生成动作是否可执行，仅保留成功动态场景用于智能体训练。
- **阶段感知训练**：以 PerAct 为基线，并提出 PerAct-PSA，将抓取阶段和操作阶段用独立网络训练，以提升复杂操作精度。

## 3. 实验设计

- **数据集/基准**：使用 ARNOLD benchmark，包含 8 个机器人操作任务、3,571 个训练样本和 773 个测试样本，支持连续物体状态和语言指令，如“打开抽屉 75%”“倒出一半水”。
- **对比对象**：
  - 人类专家采集的 ARNOLD 数据；
  - 静态场景生成方法 DiffuScene + ARNOLD 动作数据；
  - 多种智能体：BC-Lang-CNN、BC-Lang-ViT、PerAct、PerAct-PSA；
  - 训练数据设置：仅 ARNOLD vs. ARNOLD + DynScene。
- **评价指标**：
  - 动作多样性：Fréchet Distance、Dynamic Time Warping、Spatial Coverage；
  - 场景生成效率与成功率；
  - 智能体任务成功率；
  - 泛化能力：新物体、新场景、新状态、中间状态。
- **实验类型**：
  - 无条件动态场景生成：每个任务生成 100 个场景，比较效率、成功率和动作多样性；
  - 文本条件生成：多个文本提示，每个提示 10 条轨迹，评估目标状态估计与成功率；
  - 智能体训练与测试：8 个任务上的成功率对比；
  - 泛化实验：新物体、新场景、新状态等；
  - 定性可视化：同一文本提示生成不同物体形状、初始状态、布局和空间安排。

## 4. 资源与算力

- 文中明确提到使用 **NVIDIA RTX4090** 训练 DynScene，使用 **NVIDIA A6000** 训练智能体。
- 训练设置：DynScene 每个任务训练 100,000 epochs，Adam 优化器，学习率 2e-4；智能体训练 200,000 steps，batch size 4，学习率 1e-4，LAMB 优化器。
- **未明确说明**：GPU 数量、总训练时长、总 GPU 小时、能耗等。因此无法从论文中准确估算总计算成本。

## 5. 实验数量与充分性

- **实验规模**：
  - 1 个 benchmark、8 个操作任务；
  - 无条件生成约 8×100=800 个动态场景；
  - 文本条件实验包含 4 个代表性提示，每个 10 条轨迹；
  - 智能体实验覆盖 4 种方法 × 2 种训练数据设置，并在 8 个任务上评估；
  - 泛化实验覆盖新物体、新场景、新状态和中间状态；
  - 动作多样性使用 3 个指标，并与人类数据逐任务比较。
- **充分性**：
  - 实验覆盖了生成效率、物理成功率、动作多样性、下游智能体性能和泛化能力，指标较全面；
  - 与人类专家数据和 DiffuScene 进行了端到端对比，具有一定说服力；
  - 智能体实验同时报告多个基线和多个任务，结果趋势较一致。
- **不足**：
  - 仅在 ARNOLD 单一 benchmark 上验证，跨数据集、跨域泛化未知；
  - 缺少对布局采样、四元数量化、残差表示、动作增强等模块的逐项消融实验，难以量化各组件贡献；
  - 文本条件实验提示数量较少，部分任务成功率偏低；
  - “ARNOLD + DynScene”混合训练中数据混合比例未明确说明，可能影响公平性判断；
  - PerAct 的 ARNOLD 基线部分来自原论文，训练细节一致性有限；
  - 未报告统计显著性检验，部分结果方差和重复次数有限。

## 6. 主要结论与发现

- DynScene 能直接从文本指令生成包含静态场景和动作轨迹的动态操作场景，并保持较好的物理可行性。
- 相比人类专家数据：
  - 平均生成时间 2.52 秒/场景 vs. 67.50 秒/场景，约 **26.8× 更快**；
  - 平均生成成功率 69.50% vs. 37.50%，约 **1.84× 更高**。
- 动作多样性优于 ARNOLD 人类数据：平均 FD 30.32 vs. 28.39，DTW 55.25 vs. 47.58，SC 3.62 vs. 2.83。
- 与 DiffuScene 静态场景生成相比，DynScene 静态场景熵略低，但端到端生成时间约快 10×，成功率约高 3.5×，说明联合生成场景与动作优于“静态场景 + 外部动作”的拼接方案。
- 使用 DynScene 数据增强后，智能体成功率提升：
  - PerAct 平均从 29.14% 提升到 34.79%，相对提升约 19.4%；
  - PerAct-PSA 平均从 41.46% 提升到 45.62%，相对提升约 10.03%；
  - BC-Lang-CNN 和 BC-Lang-ViT 也有提升。
- 泛化方面：新物体、新场景、中间状态成功率提升，但新状态从 4.58% 降至 3.30%，说明极端分布外状态仍是挑战。
- 文本条件生成能较准确估计数值目标，如 9.99cm、179.94°、80.09%，但任务成功率受任务难度影响明显。

## 7. 优点

- **问题定义有新意**：较早系统提出“静态场景 + 机器人动作”联合生成的动态场景生成框架，填补场景与动作分离生成的空白。
- **物理可行性考虑较完整**：布局采样、四元数量化、Isaac Sim 验证过滤共同提升生成数据的可执行性。
- **残差动作表示巧妙**：将动作与静态场景解耦，支持跨场景动作增强和多样轨迹生成。
- **端到端实验较完整**：同时评估生成效率、成功率、动作多样性、下游智能体性能和泛化能力。
- **下游收益明确**：不仅报告生成指标，还验证了生成数据对 PerAct、PerAct-PSA 等智能体的实际训练增益。
- **效率优势显著**：相比人工采集和静态场景拼接方案，生成速度提升明显，具备可扩展数据生产潜力。

## 8. 不足与局限

- **数据集覆盖有限**：仅在 ARNOLD 上评估，未验证其他仿真平台、真实机器人或更复杂场景，跨域泛化能力未知。
- **分布外状态表现不足**：新状态成功率下降，说明对未见极端状态的建模仍不充分。
- **缺少组件级消融**：布局采样、四元数量化、残差表示、动作增强等模块的独立贡献未被系统量化。
- **部分任务成功率偏低**：如打开柜子、打开抽屉等任务生成成功率仅约 37%–41%，文本条件打开柜子仅 40%，实际可用性受任务难度影响。
- **计算资源报告不完整**：未说明 GPU 数量、总训练时长和总算力，复现成本难以评估。
- **实验公平性存在一定不确定性**：ARNOLD + DynScene 的数据混合比例未明确；部分基线结果引自原论文；文本提示数量较少。
- **应用限制**：布局采样依赖已有布局数据，可能限制新布局多样性；生成数据仍依赖仿真器和成功阈值，迁移到真实世界需进一步验证。

（完）
