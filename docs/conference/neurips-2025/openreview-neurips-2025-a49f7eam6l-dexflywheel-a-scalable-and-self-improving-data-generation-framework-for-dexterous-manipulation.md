---
title: "DexFlyWheel: A Scalable and Self-improving Data Generation Framework for Dexterous Manipulation"
title_zh: DexFlyWheel：一种面向灵巧操作的可扩展自改进数据生成框架
authors: "Kefei Zhu, Fengshuo Bai, YuanHao Xiang, Yishuai Cai, Xinglin Chen, Ruochong Li, Xingtao Wang, Hao Dong, Yaodong Yang, Xiaopeng Fan, Yuanpei Chen"
date: 2025-09-18
pdf: "https://papers.neurips.cc/paper_files/paper/2025/file/066c5542795287822f4f076cf330e5a2-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 10.0
evidence: 面向灵巧操作的可扩展自改进数据生成框架
tldr: 灵巧操作缺乏多样高质量数据集，现有采集依赖遥操作或大量人工工程且多样性有限。本文提出DexFlyWheel可扩展数据生成框架，从高效种子演示热身出发，通过模仿学习与残差强化学习的闭环流水线迭代扩充数据。该自改进循环持续丰富数据多样性，提升规模与泛化能力。其贡献在于提供了一种低成本、可自我进化的灵巧操作数据生成范式。
source: NeurIPS-2025-Accepted
selection_source: topic_research
id: openreview-neurips-2025-a49f7eam6l
canonical_id: "work:3611d0404e40bf98f2eab0db"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://papers.neurips.cc/paper_files/paper/2025/file/066c5542795287822f4f076cf330e5a2-Paper-Conference.pdf"
official_link: "https://papers.neurips.cc/paper_files/paper/2025/hash/066c5542795287822f4f076cf330e5a2-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 622, \"height\": 500}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1420, \"height\": 406}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 552, \"height\": 472}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 552, \"height\": 388}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 552, \"height\": 495}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 552, \"height\": 490}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 1461, \"height\": 922}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 2205, \"height\": 1299}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 544, \"height\": 245}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 539, \"height\": 483}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 644, \"height\": 357}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 496, \"height\": 831}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 527, \"height\": 511}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 893, \"height\": 245}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 590, \"height\": 245}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 375, \"height\": 1055}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 386, \"height\": 603}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 800, \"height\": 463}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 822, \"height\": 321}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 813, \"height\": 443}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 2000, \"height\": 1125}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 1367, \"height\": 1159}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 400, \"height\": 400}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-024.webp\", \"caption\": \"\", \"page\": 6, \"index\": 24, \"width\": 364, \"height\": 632}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-025.webp\", \"caption\": \"\", \"page\": 6, \"index\": 25, \"width\": 354, \"height\": 636}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-026.webp\", \"caption\": \"\", \"page\": 6, \"index\": 26, \"width\": 343, \"height\": 352}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-027.webp\", \"caption\": \"\", \"page\": 6, \"index\": 27, \"width\": 314, \"height\": 396}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-028.webp\", \"caption\": \"\", \"page\": 6, \"index\": 28, \"width\": 813, \"height\": 443}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-029.webp\", \"caption\": \"\", \"page\": 6, \"index\": 29, \"width\": 812, \"height\": 443}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-a49f7eam6l/fig-030.webp\", \"caption\": \"\", \"page\": 6, \"index\": 30, \"width\": 814, \"height\": 438}]"
motivation: 灵巧操作数据稀缺，现有采集依赖遥操作或人工工程，生成数据多样性有限难以扩展。
method: 提出自改进闭环数据生成框架，结合模仿学习与残差强化学习从种子演示迭代扩充数据。
result: 通过迭代循环持续丰富数据多样性，提升数据集规模与策略泛化能力。
conclusion: 为灵巧操作提供低成本、可自我进化的可扩展数据生成方案。
paper_media_checked: true
reading_section: deep
---

## 摘要
灵巧操作对于提升机器人在真实世界应用中的能力至关重要，但多样且高质量的数据集仍然稀缺。现有的数据收集方法要么依赖人类遥操作，要么需要大量人工工程，要么生成的数据多样性有限，这限制了其可扩展性和泛化能力。本文提出 DexFlyWheel，一种可扩展的数据生成框架，采用自改进循环来持续丰富数据多样性。从高效的种子演示预热开始，DexFlyWheel 通过迭代循环扩展数据集。每个循环遵循一个闭环流程，集成模仿学习（IL）、残差强化学习（RL）、rollout 轨迹收集和数据增强。具体而言，IL 从演示中提取类人行为，残差 RL 增强策略泛化能力。随后，学习到的策略用于在仿真中生成轨迹，这些轨迹在反馈到下一循环之前，会跨多样环境和空间配置进一步增强。经过连续迭代，会出现自改进的数据飞轮效应，产生覆盖多样场景的数据集，从而扩展策略性能。实验结果表明，DexFlyWheel 在四个挑战性任务上生成了超过 2,000 条多样演示。在我们数据集上训练的策略在挑战测试集上达到 81.9% 的平均成功率，并通过数字孪生成功迁移到真实世界，在双臂举升任务上达到 78.3% 的成功率。

## Abstract
Dexterous manipulation is critical for advancing robot capabilities in real-world applications, yet diverse and high-quality datasets remain scarce. Existing data collection methods either rely on human teleoperation or require significant human engineering, or generate data with limited diversity, which restricts their scalability and generalization. In this paper, we introduce DexFlyWheel, a scalable data generation framework that employs a self-improving cycle to continuously enrich data diversity. Starting from efficient seed demonstrations warmup, DexFlyWheel expands the dataset through iterative cycles. Each cycle follows a closed-loop pipeline that integrates Imitation Learning (IL), residual Reinforcement Learning (RL), rollout trajectory collection, and data augmentation. Specifically, IL extracts human-like behaviors from demonstrations, and residual RL enhances policy generalization. The learned policy is then used to generate trajectories in simulation, which are further augmented across diverse environments and spatial configurations before being fed back into the next cycle. Over successive iterations, a self-improving data flywheel effect emerges, producing datasets that cover diverse scenarios and thereby scaling policy performance. Experimental results demonstrate that DexFlyWheel generates over 2,000 diverse demonstrations across four challenging tasks. Policies trained on our dataset achieve an average success rate of 81.9\% on the challenge test sets and successfully transfer to the real world through digital twin, achieving a 78.3\% success rate on dual-arm lift tasks.

---

## 论文详细总结（自动生成）

# DexFlyWheel 论文深度总结

## 1. 核心问题与研究背景

- **核心痛点**：灵巧操作（多指手、高自由度、复杂接触）是机器人走向真实应用的关键能力，但其瓶颈不在算法而在**数据**——多样、高质量、可规模化的演示数据极度稀缺。
- **现有路线各自的局限**：
  - **人类遥操作**：数据质量高但人力成本巨大，通常局限于实验室环境；便携动捕设备虽可野外采集，仍依赖大量人力且有跨本体（cross-embodiment）鸿沟。
  - **仿真数据生成**：具备并行采集、本体/传感器可改、域随机化等优势，但具体方法各有短板——运动规划类方法难以应对高维动作空间与复杂接触；LLM 驱动方法只能给高层指令，无法提供手指级细粒度控制；纯 RL 方法易产生非类人行为、探索困难且依赖奖励工程；**replay/编辑类方法（如 DexMimicGen）**只能对已有轨迹做空间变换，无法探索新策略，物体几何显著变化（如球→长方体）时失效。
- **关键观察（Insight）**：操作不同物体时，操作轨迹往往只发生**细微变化**（minor adjustment）。因此人类演示不应仅被当作"回放素材"，而应被视为**强行为先验**，用于引导新场景下的探索。
- **整体含义**：论文提出 DexFlyWheel，把"人类演示→模仿学习先验→残差 RL 适配→rollout→数据增强→再训练"组织成**自改进数据飞轮**，实现"一条演示起步、迭代放大数据多样性与策略泛化"的低人力成本数据生成范式。

## 2. 方法论

### 2.1 核心思想
- 两阶段架构：**Warm-up 阶段**（单条种子演示 → 增强 → 初始数据集 D₁） + **自改进数据飞轮阶段**（IL 基座策略 + 残差 RL + rollout 采集 + 多维增强，闭环迭代 n 次）。
- 任务建模为 MDP：M = (S, A, π, T, R, γ, ρ, G)，策略以当前状态为条件输出动作分布，最大化未来物体状态序列的似然。

### 2.2 Warm-up 阶段
- **种子采集**：基于 Apple Vision Pro 的 VR 遥操作，在仿真中追踪人手/腕/头位姿，**每个任务仅采集 1 条演示** d_seed。
- **数据增强模块 A_EP**：在 MimicGen 基础上扩展，支持"环境（光照、桌面外观）+ 空间位姿"多维增强，D₁ = A_EP(d_seed; C₁)。

### 2.3 飞轮阶段（每次迭代 i = 1…n−1 执行四步）
1. **基座策略训练（IL）**：采用 diffusion policy（Transformer 主干 + ViT 视觉编码器），输入 s_t = {视觉 s_vis, 物体状态 s_obj（6D 位姿+速度）, 本体感知 s_prop（关节位置/速度、末端位姿）}，输出长度 H=8 的动作序列，每个动作为末端 6D 位姿 + 目标关节角。
2. **残差策略训练（RL）**：冻结基座策略，用 SAC 训练残差策略 π_res，仅以物体状态与本体感知为输入，输出修正量 Δa；组合策略为
   - **π_combined = π_base + α·π_res**，即 ã_t = a_t + α·Δa_t（α 为缩放系数，实际取 0.1）。
   - 训练时采用渐进调度（progressive schedule）：以概率 ε 执行组合动作、以 1−ε 执行纯基座动作，ε 随步数线性从 0 增至 1，保证探索稳定。
3. **Rollout 轨迹采集**：用冻结的 π_combined 在随机化物体配置下 rollout，按任务成功与否过滤，得到高质量轨迹集 D_i^O（K 条）。
4. **数据增强**：D_{i+1} = A_EP(D_i^O; C_{i+1}^aug)，扩展到更多环境与空间配置，进入下一轮训练。
- **课程式多样性扩展**：i=1 单一物体/近邻空间；i=2 几何相似物体；i=3 多样几何与物理属性物体 + 更广空间与环境。

### 2.4 关键设计逻辑
- IL 保证"类人行为先验"，避免纯 RL 的非自然动作与 sim-to-real 困难；残差 RL 只需学习**细粒度修正**（附录实测 Residual Norm Ratio 仅约 14–17%），从而在保持先验的同时泛化到新物体。
- 相比 replay 类方法（几何无关的轨迹编辑），策略在环（policy-in-the-loop）的 rollout 能真正**探索新策略**并适应几何差异大的物体。

## 3. 实验设计

- **仿真平台**：OmniGibson（强调高真实感渲染）；物体库 80 个跨类别物体，12 种环境（光照/桌面外观变化）。
- **四个任务 / 两套机器人**：
  - 单臂：**Grasp**（抓取并抬升 >0.2 m）、**Pour**（倒物入容器）——Franka Emika Panda + Inspire 手。
  - 双臂：**Lift**（双臂协同抬升 >15 cm）、**Handover**（手内交接）——7-DoF Realman RM75-6F + 6-DoF PsiBot G0-R，头部 RealSense D435 第一视角。
- **数据规模**：迭代 i={1,2,3}，每任务分别生成 20 / 100 / 500 条轨迹；最终平均覆盖 **2,040 个场景配置（20 物体 × 12 环境 × 8.8 位姿）**，每任务 500 条轨迹，总计 2,000+ 条演示。
- **评测集**：
  - **T_OEP**：40 个同时含物体、环境、空间三重变化的**未见**配置，衡量多因素泛化。
  - **T_O(i)**：固定场景、仅换物体，衡量第 i 轮引入物体的泛化（同时反映数据生成的物体多样性能力）。
  - 所有成功率取 **5 次独立运行的均值 ± 标准差**。
- **对比方法**：
  - Human Demo (Default)：固定场景 20 条人类演示；Human Demo (Enhanced)：多样场景 20 条。
  - DexMimicGen (Default)：与本文相同起点（1 条演示）；DexMimicGen (Enhanced)：给 10 条多样人类演示（**10× 数据优势**）的强基线。
  - 消融：w/o Res（去残差 RL）、w/o AEP（去增强模块）、w/o Res + w/o AEP（仅基座策略）。
  - 所有方法共享相同仿真、模型架构与测试集。

## 4. 资源与算力

- 正文/附录中明确给出的信息：
  - **基座策略（IL）训练**：5 小时 40 分；**残差策略（RL）训练**：6 小时 30 分/轮；**三轮飞轮总训练时长约 30 小时**（第一轮仅 IL）。
  - **数据生成计时**：Table 4 标注为**单张 RTX 4090**，每条约 15 s，500 条成功轨迹约 2.4 小时。
  - **残差策略训练**：附录 A.2 明确为**单张 NVIDIA RTX 4090**。
  - **基座策略/主实验**：附录 A.1 写"所有实验在 **8× NVIDIA A100** 上进行"；NeurIPS Checklist 又提到 RTX4090 与 4 核 CPU。
- **需要指出的问题**：正文表格（单卡 4090）与附录（8×A100）对算力描述**不一致**，且未给出单次实验的总 GPU-hours、显存占用、并行环境数等细节，复现成本估算存在模糊性。另外 30 小时/任务（不含数据生成与增强）意味着多任务、多迭代的总体开销并不低。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 主飞轮实验：4 任务 × 3 迭代 × 2 类测试集（T_O(i)、T_OEP）+ 5 次重复。
  - 基线对比：4 任务 × 6 种方法（4 基线 + Ours，另含 3 组消融）= Table 2 的 24+ 个数据点。
  - 数据生成成功率（Table 3）与时间效率（Table 4）各 1 组跨 4 任务对比。
  - 消融：4 任务 × 4 配置（Figure 4）+ 物体多样性统计（Figure 5）。
  - 扩展迭代：Grasp/Lift 上做到 i=4、i=5（Table 7）。
  - 附录机理验证：质量变化（4 档）、形状变化（5 类）下的 JointDiff、各迭代成功率、Residual Norm Ratio（Tables 9–11）。
  - 真机：2 任务（Lift、Handover），每任务 20 条 × 3 次试验。
- **充分性评价**：
  - **优点**：任务覆盖单臂/双臂、抓取/动态倒物/协同/交接，难度梯度合理；消融完整（模块级 + 数据级）；有 i=4/5 的饱和性分析与附录机理验证，超出一般数据生成论文的举证力度；对基线给予了"10× 数据优势"的强化设置，比较相对公平。
  - **不足**：每个设置仅 4 个任务、单一仿真器（OmniGibson）、单一策略架构（diffusion policy），未测试跨架构/跨仿真器可迁移性；真机仅 2 任务且每任务 60 次试验，样本偏小；缺少与"纯 RL""LLM 规划""真实人类大规模遥操作"在同等算力/时间预算下的端到端对比；未报告训练随机种子对飞轮轨迹（数据分布演化）的影响。

## 6. 主要结论与发现

- **飞轮效应成立**：随迭代推进，数据多样性（配置数 9.5 → 322 → 2,040，**214.7×**）与策略泛化（T_OEP 平均 16.5% → 43.9% → **81.9%**，提升约 +396%）同步增长；轨迹数增长 25×。
- **残差 RL 是泛化关键**：在 T_O(i) 上平均带来 **+32.1%** 成功率提升（如 Grasp 35.0%→89.1%，Lift 68.8%→98.0%）；去掉残差策略造成最大跌幅（如 Grasp 90.0%→22.5%）。
- **显著优于基线**：平均成功率 81.9% vs DexMimicGen (Enhanced) 45.2%、DexMimicGen (Default) 31.4%、Human Demo (Enhanced) 13.4%、Human Demo (Default) 9.4%——且仅用 1 条人类演示。
- **数据生成更鲁棒、更快**：生成成功率 89.8% vs 63.0%（Handover 上 85.7% vs 14.8%）；500 条成功轨迹耗时 2.4 h，比 DexMimicGen 快 1.83×、比人类遥操作快 5.21×。
- **物体多样性更强**：平均可成功操作的物体数 20 个 vs DexMimicGen 约 6.75 个、w/o Res 约 8.25 个；DexMimicGen 基本局限于几何相似物体。
- **真机可迁移**：经数字孪生部署，双臂 Lift 达 78.3%、Handover 达 63.3%。
- **收益递减**：i=3 后提升趋缓（Grasp 90.0→92.5→93.2；Lift 79.4→82.1→83.5），i=3 是性价比拐点。
- **机理验证**：物体质量/形状变化引起的关节轨迹差异有限（JointDiff 0.23–1.18 rad），残差修正幅度小（RNR≈14–17%），支持"微小调整"假设与课程式训练的有效性。

## 7. 优点

- **范式层面的创新**：把 LLM 领域的"数据飞轮/自我改进"思想迁移到机器人数据生成，将人类演示从"回放对象"重构为"行为先验 + 探索起点"，直击 replay 类方法"无法探索新策略"和"多样性不足"两大痛点。
- **极低的人力门槛**：每任务仅需 1 条 VR 遥操作演示即可启动，工程与人力成本远低于 20 条人类演示的常规做法，且性能反超 6× 以上。
- **模块分工清晰、可解释**：IL 负责"像人"，残差 RL 负责"适应新物体"，A_EP 负责"环境/空间铺开"，三者互补且消融验证充分。
- **策略在环的数据生成**：以成功率过滤保证数据质量，同时用策略 rollout 覆盖几何差异大的物体，优于几何无关的轨迹编辑。
- **实验举证较为扎实**：5 次重复 + 标准差、多类测试集（T_O(i) 与 T_OEP 分别衡量物体泛化与多因素泛化）、强化基线（10× 数据）、扩展迭代分析、附录的定量机理验证（JointDiff、RNR）、真机验证，形成较完整的证据链。
- **工程细节可复现性较好**：给出网络结构、超参表、奖励函数公式、成功判定阈值、时间预算，NeurIPS Checklist 声明提供代码。

## 8. 不足与局限

- **奖励工程依赖**：残差 RL 需为每个任务手工设计奖励函数（论文自述），削弱了"可扩展/自动化"的说服力；作者将 LLM 奖励生成列为未来工作。
- **缺乏触觉**：无触觉反馈，对接触丰富任务（如精细手内操作）的能力受限，作者亦承认。
- **"微小调整"假设的适用范围有限**：附录明确指出该假设只适用于基本交互模式一致的任务（抓取、抬升、倒物、交接），对可变形物体（叠布、打结）或精密装配可能失效。
- **任务与场景覆盖有限**：仅 4 个任务、单一仿真器与单一策略架构；物体虽 80 个但每轮实际采样 12–26 个；未验证跨本体/跨仿真器迁移。
- **真机验证偏薄**：仅双臂 Lift/Handover 两任务、每任务 60 次试验，且依赖"数字孪生 + 相同硬件 + FoundationPose 位姿估计"的较强前提，泛化到不同硬件或非结构化环境的证据不足。
- **算力与成本描述不一致**：8×A100 与单卡 4090 的表述冲突；30 小时/任务的训练开销 + 增强开销在大规模任务库上是否可承受未加讨论；未报告总 GPU-hours。
- **基线的公平性仍有讨论空间**：DexMimicGen 被给予 10 条演示，但其方法本身不擅动态/接触丰富任务（Handover 仅 14.8%），部分差距来自方法范式差异而非纯数据量；缺少"同等 wall-clock 预算下"的对照。
- **潜在偏差风险**：成功率阈值（如 2 cm、15 cm、10 步）与奖励塑形由作者设定，可能对自身方法更友好；仿真渲染与真机一致性由同一团队构建，存在"数字孪生过拟合"风险。
- **缺少理论保证**：飞轮收敛性、残差修正误差累积、数据分布漂移等均无形式化分析，仅有经验性饱和观察（i=4/5 收益递减）。

（完）
