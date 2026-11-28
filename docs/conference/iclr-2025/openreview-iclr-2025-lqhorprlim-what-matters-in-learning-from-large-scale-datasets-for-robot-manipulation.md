---
title: What Matters in Learning from Large-Scale Datasets for Robot Manipulation
title_zh: 机器人操作中大规模数据集学习的关键因素
authors: "Vaibhav Saxena, Matthew Bronars, Nadun Ranawaka Arachchige, Kuancheng Wang, Woo Chul Shin, Soroush Nasiriany, Ajay Mandlekar, Danfei Xu"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/16466b6c95c5924784486ac5a3feeb65-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 9.0
evidence: 研究机器人数据集构成的数据生成框架
tldr: 大规模多任务演示数据集建设耗费巨大，但何种数据构成最有价值仍缺乏系统认识。本文开发程序化数据生成框架，模拟传感器布置、物体类型与摆放等多样性来源，生成大规模机器人数据集。基于此开展系统的数据集构成研究，揭示影响下游策略学习的关键因素。其贡献在于为可扩展数据采集与数据集构建提供了实证指导。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-lqhorprlim
canonical_id: "work:c4513be876a997a08d324c11"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/16466b6c95c5924784486ac5a3feeb65-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/16466b6c95c5924784486ac5a3feeb65-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 360, \"height\": 360}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 943, \"height\": 680}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 360, \"height\": 360}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 360, \"height\": 360}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 533, \"height\": 531}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 861, \"height\": 702}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-007.webp\", \"caption\": \"\", \"page\": 5, \"index\": 7, \"width\": 2542, \"height\": 1582}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 2540, \"height\": 1588}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 2542, \"height\": 1584}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 2542, \"height\": 1584}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 2544, \"height\": 1586}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 2544, \"height\": 1586}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 2548, \"height\": 1588}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 2538, \"height\": 1584}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-015.webp\", \"caption\": \"\", \"page\": 9, \"index\": 15, \"width\": 368, \"height\": 349}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-016.webp\", \"caption\": \"\", \"page\": 9, \"index\": 16, \"width\": 452, \"height\": 349}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-017.webp\", \"caption\": \"\", \"page\": 9, \"index\": 17, \"width\": 385, \"height\": 349}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-018.webp\", \"caption\": \"\", \"page\": 9, \"index\": 18, \"width\": 368, \"height\": 349}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-019.webp\", \"caption\": \"\", \"page\": 16, \"index\": 19, \"width\": 1488, \"height\": 928}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-020.webp\", \"caption\": \"\", \"page\": 21, \"index\": 20, \"width\": 906, \"height\": 462}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-021.webp\", \"caption\": \"\", \"page\": 21, \"index\": 21, \"width\": 906, \"height\": 462}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-022.webp\", \"caption\": \"\", \"page\": 21, \"index\": 22, \"width\": 907, \"height\": 462}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-023.webp\", \"caption\": \"\", \"page\": 21, \"index\": 23, \"width\": 906, \"height\": 462}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-024.webp\", \"caption\": \"\", \"page\": 21, \"index\": 24, \"width\": 907, \"height\": 462}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-025.webp\", \"caption\": \"\", \"page\": 21, \"index\": 25, \"width\": 906, \"height\": 462}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-026.webp\", \"caption\": \"\", \"page\": 23, \"index\": 26, \"width\": 1049, \"height\": 671}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-027.webp\", \"caption\": \"\", \"page\": 26, \"index\": 27, \"width\": 502, \"height\": 499}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-028.webp\", \"caption\": \"\", \"page\": 26, \"index\": 28, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-029.webp\", \"caption\": \"\", \"page\": 26, \"index\": 29, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-030.webp\", \"caption\": \"\", \"page\": 26, \"index\": 30, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-031.webp\", \"caption\": \"\", \"page\": 26, \"index\": 31, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-032.webp\", \"caption\": \"\", \"page\": 26, \"index\": 32, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-033.webp\", \"caption\": \"\", \"page\": 26, \"index\": 33, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-034.webp\", \"caption\": \"\", \"page\": 26, \"index\": 34, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-035.webp\", \"caption\": \"\", \"page\": 26, \"index\": 35, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-036.webp\", \"caption\": \"\", \"page\": 26, \"index\": 36, \"width\": 497, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-037.webp\", \"caption\": \"\", \"page\": 26, \"index\": 37, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-038.webp\", \"caption\": \"\", \"page\": 26, \"index\": 38, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-039.webp\", \"caption\": \"\", \"page\": 26, \"index\": 39, \"width\": 499, \"height\": 497}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-040.webp\", \"caption\": \"\", \"page\": 26, \"index\": 40, \"width\": 499, \"height\": 495}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-lqhorprlim/fig-041.webp\", \"caption\": \"\", \"page\": 26, \"index\": 41, \"width\": 499, \"height\": 497}]"
motivation: 大规模机器人数据集建设耗费巨大，但何种数据构成能提升策略学习效用仍不明确。
method: 构建程序化数据生成框架，模拟传感器布置与物体类型摆放等多样性来源生成数据集。
result: 通过系统数据集构成研究揭示影响下游策略学习的关键数据因素。
conclusion: 为可扩展的机器人数据采集与数据集构建提供实证指导。
paper_media_checked: true
reading_section: deep
---

## 摘要
基于大规模多任务演示数据的模仿学习已成为构建通用能力机器人的一条有前景的路径。因此，全球已投入数千小时构建此类大规模数据集。尽管相关工作持续增长，我们仍缺乏系统性理解：应收集哪些数据才能提升机器人数据集的效用并促进下游策略学习。在本工作中，我们开展大规模数据集组成研究来回答这一问题。我们开发了一个数据生成框架，以程序化方式模拟现有数据集中常见的多样性来源（如传感器布局、物体类型与摆放方式），并用其生成组成可控的大规模机器人数据集，从而支持一系列在真实世界中成本高得难以承受的数据集组成研究。我们关注两个实际场景：（1）未来研究者在为机器人收集大规模数据集时应强调哪些类型的多样性；（2）当前实践者应如何从现有数据集中检索相关演示，以最大化下游策略在目标任务上的性能。我们的研究得出了若干关键洞见——例如，我们发现相机位姿和空间布局既是收集多样性的关键维度，也是检索对齐的关键维度。在真实机器人学习场景中，我们发现不仅从仿真中得到的洞见可以迁移，而且我们在 DROID 等现有数据集上的检索策略使我们能够持续优于现有训练策略，提升幅度最高达 70%。

## Abstract
Imitation learning from large multi-task demonstration datasets has emerged as a promising path for building generally-capable robots. As a result, 1000s of hours have been spent on building such large-scale datasets around the globe. Despite the continuous growth of such efforts, we still lack a systematic understanding of what data should be collected to improve the utility of a robotics dataset and facilitate downstream policy learning. In this work, we conduct a large-scale dataset composition study to answer this question. We develop a data generation framework to procedurally emulate common sources of diversity in existing datasets (such as sensor placements and object types and arrangements), and use it to generate large-scale robot datasets with controlled compositions, enabling a suite of dataset composition studies that would be prohibitively expensive in the real world. We focus on two practical settings: (1) what types of diversity should be emphasized when future researchers collect large-scale datasets for robotics, and (2) how should current practitioners retrieve relevant demonstrations from existing datasets to maximize downstream policy performance on tasks of interest. Our study yields several critical insights -- for example, we find that camera poses and spatial arrangements are crucial dimensions for both diversity in collection and alignment in retrieval. In real-world robot learning settings, we find that not only do our insights from simulation carry over, but our retrieval strategies on existing datasets such as DROID allow us to consistently outperform existing training strategies by up to 70\%.

---

## 论文详细总结（自动生成）

# 论文结构化总结：机器人操作中大规模数据集学习的关键因素

## 1. 核心问题与研究动机

- **背景**：基于大规模多任务演示数据的模仿学习被视为构建通用机器人的重要路径。DROID、Open X-Embodiment 等数据集已积累数百万条桌面操作轨迹，全球投入数千小时采集数据。
- **核心问题**：尽管数据集规模持续增长，社区仍缺乏系统性认识——**应当收集什么样的数据**才能最大化数据集效用、促进下游策略学习。
- **现实困境**：
  - 数据采集成本极高（需要团队、机器人集群、数月人工），评估不同数据组成训练出的策略同样昂贵，导致“反事实式”数据集组成实验在真实世界中几乎不可行。
  - 潜在变化维度（物体类型、相机角度、光照等）组合爆炸，使系统研究难以开展。
  - 当前数据采集多依赖直觉而非实证分析，可能造成资源浪费。
- **整体含义**：本文提出以**仿真 + 程序化数据生成**作为可控试验台，系统研究数据集组成（多样性、对齐性）如何影响下游策略性能，并同时服务两类实践者：**数据采集者（Collector）** 与**数据检索者（Retriever）**。

## 2. 方法论

### 2.1 核心思想
构建可程序化控制组成的大规模机器人数据集生成框架（MimicLabs），在仿真中系统改变数据的“变化维度（Dimensions of Variation, DVs）”，研究其对协同训练（co-training）下游目标任务性能的影响，再将结论迁移到真实机器人与现有数据集（DROID）。

### 2.2 问题形式化
- 目标数据集：$\hat{D}_T = \{\xi_T^{(i)}\}_{i=1}^{N_T}$，来自目标分布 $D_T$；协同训练数据集：$\hat{D}_C = \{\xi_C^{(i)}\}_{i=1}^{N_C}$，来自 $D_C$。
- 协同训练目标：$\theta^* = \arg\min_\theta \mathcal{L}(\hat{D}_T \cup \hat{D}_C; \theta)$，$\mathcal{L}$ 为行为克隆（BC）目标。
- **维度变化（DV）**：将数据分布参数化为 $D(Z^{(1)},\dots,Z^{(K)},\tau)$，其中 $Z^{(k)}$ 为第 $k$ 个 DV 的分布，$\tau$ 为任务目标。DV 需可在异构大规模数据集中被测量（如相机外参、物体位置）。
- **多样性**：$|S(Z_C^{(k)})|$ 大；**对齐**：$S(Z_T^{(k)}) \subset S(Z_C^{(k)})$。
- 由此定义四种目标/协同分布关系：不对齐且低多样、不对齐且高多样、对齐且高多样、完美对齐。

### 2.3 两类实践者视角
- **Collector（采集者）**：除待研究 DV 外，其余 DV 全部对齐，构造不同 $Z_C^{(k)}$ 的协同数据集，研究“应优先为哪个维度增加多样性”。
- **Retriever（检索者）**：从高变异的大数据集 $\hat{D}_C$ 中检索子集 $\hat{D}_C' \subset \hat{D}_C$，使部分 DV 与目标对齐，研究“如何从现有数据集中挑数据”。

### 2.4 程序化任务与演示生成
- **任务规格**：基于 BDDL（Behavior Domain Definition Language），扩展 LIBERO 的解析框架，用边界框（空间布局）、球坐标范围（相机位姿）、HSV 范围/分形噪声（纹理）参数化任务实例，组合生成 3000+ 任务实例。
- **演示生成**：基于 MimicGen，将少量人类源演示分解为以物体为中心的操作片段，再变换、拼接生成新场景轨迹；创新点在于利用 BDDL 与仿真器状态谓词**自动化片段分解**，显著降低扩展到数千任务实例的人工成本。
- **MimicLabs 数据集**：8 个视觉不同场景、3000+ 任务实例、约 500 条人类源演示、合成 **约 100 万条轨迹**、5+ 相机位姿、50+ 物体、25+ 容器。

### 2.5 训练细节
- 仿真：BC-RNN 与 BC-Transformer，ResNet18 视觉骨干，FiLM 语言条件，Adam，学习率 1e-4，训练 500 epoch（约 25 万梯度步），每 50 epoch 评估，取峰值成功率。
- 真实：Diffusion Policy（DDIM），ResNet18 + Spatial Softmax，U-Net 扩散头，batch 128，学习率 1e-4。
- **数据集重平衡**：因 $N_C \gg N_T$，采用概率采样 $D_{T,C}(\omega) \triangleq \omega D_T + (1-\omega)D_C$，主实验取 $\omega=0.5$，并消融 $\omega=0.3/0.7$。

## 3. 实验设计

### 3.1 仿真实验（MimicLabs）
- **Collector 实验**：以 `clear table`（开顶抽屉并放碗，含 4 个干扰物）为主任务，独立变化 5 个 DV：`camPose`、`objTex`、`tableTex`、`objSpat`、运动基元；另在 `make coffee` 任务上重复；运动多样性在 `clear table` 的两个变体（easy/hard）上测试。
- **Retriever 实验**：`microwave mug` 与 `clear table` 两个任务；对每个 DV 构造三种协同集（完全对齐 / 不对齐且低多样 / 不对齐且高多样），并与全组合变化基线对比；10 条目标演示 + 1000 条协同演示。
- **MimicLabs 检索基准**：5 个目标任务（由易到难：`bin carrot`、`bin bowl`、`clear table`、`microwave teapot`、`make coffee`）；两类检索（含目标物体/技能 vs. 反事实缺失），再叠加 camPose、objSpat、recepSpat 检索；另报告 BC-Transformer 与预训练-微调设置。

### 3.2 真实世界实验
- **硬件**：Franka Research 3 + Robotiq 2F-85，移动升降平台，2 个 Zed 2 外置相机 + Zed Mini 腕部相机（collector 实验另加 2 个 RealSense D435），Meta Quest 2 遥操作。
- **Collector**：3 个任务（`bin can`、`store screwdriver`、`baking`）× 3 个 DV（camPose、objTex、objSpat）。
- **Retriever**：6 个任务（`serve snack`、`bin can`、`pour`、`wipe board`、`baking`、`put marker in cup`），在 **DROID** 上做检索，对比“仅目标演示”“全量 DROID 协同训练”“按 DV 对齐检索”三类策略。
- **DROID 元数据构造**：语言指令解析 + 聚类识别目标物体；用夹爪闭合时刻的末端位姿近似物体位置；用 LLaVA v1.5 7b 识别物体颜色；用 DROID 相机外参做位姿对齐（阈值 20cm/10cm）。

### 3.3 对比方法
- 仅目标演示（Target only）、全组合变化基线（Full variation / 全量 DROID）、单 DV 对齐/不对齐/高多样检索、技能检索 ± 相机位姿/物体纹理/空间布局/容器布局、预训练-微调、不同 $\omega$ 权重。

## 4. 资源与算力

- 论文**未明确说明** GPU 型号、数量、总训练时长或总算力开销。
- 仅给出训练配置：仿真 500 epoch（约 25 万梯度步）、真实 collector 600 epoch、retriever 300 epoch；batch size 32（仿真）/128（真实）；单卡级配置即可推断，但具体硬件未披露。
- 数据生成规模：约 500 条人类演示扩展为约 100 万条合成轨迹，生成过程的算力成本亦未量化。

## 5. 实验数量与充分性

- **实验规模较大**：
  - 仿真 Collector：5 个 DV × 多档分布 + `make coffee` 复现 + 运动多样性 2 个任务变体。
  - 仿真 Retriever：2 个任务 × 5 个 DV × 3 种对齐/多样性设置，并附 BC-RNN 与 Diffusion Policy 双策略、3 档 $\omega$ 消融（Fig. 13）。
  - MimicLabs 检索基准：5 个任务 × 2 类检索 × 5 种策略，共约 50 个配置；另有 BC-Transformer 与预训练-微调两张补充表。
  - 真实世界：3 个 collector 任务 + 6 个 DROID retriever 任务。
- **评估协议**：仿真每配置 30 次 rollout，真实每配置 20 次 rollout，取峰值成功率。
- **充分性评价**：
  - 优点：DV 覆盖较全面，仿真与真实、合成与真实数据集（DROID）形成交叉验证，结论一致性较好。
  - 局限：每个配置仅 20–30 次 rollout，成功率方差可能较大（如 6.67% vs 13.33% 的差异未必显著）；真实 collector 每个 DV 仅 3 个任务；未报告置信区间或统计显著性检验；DROID 检索的元数据由启发式/VLM 生成，存在标注噪声，可能影响公平性。

## 6. 主要结论与发现

### 6.1 Collector 视角
- **相机位姿**：必须对齐才能获得最大收益；但即使不对齐，增加相机位姿多样性仍能显著提升迁移（`clear table` 提升超 40%）。
- **物体纹理**：影响极小；即使完全不对齐，仅靠大量协同数据即可达 90%+ 成功率；相机位姿多样性还能进一步缓解纹理不对齐。
- **空间布局**：对动作空间覆盖至关重要，是唯一能显著缓解空间不对齐的维度；既需要对齐，也普遍有益于增加多样性。
- **运动基元**：单运动基元时对齐很重要，不对齐可致性能下降约 20%；运动多样性增加后重要性下降，但最大运动覆盖仍带来最佳提升。

### 6.2 Retriever 视角
- 相机位姿对齐显著提升性能；无法完美对齐时，高多样性可防止过拟合。
- 物体/容器空间布局的对齐与多样性均关键；低多样且不对齐易导致过拟合。
- 物体纹理在检索中几乎无影响。
- 在 MimicLabs 上，检索相关技能（即使整体异构）显著提升性能；进一步对齐相机位姿与空间布局可再获增益；**质量优于数量**——检索后数据量降至约 1/10 甚至 1/1000，性能反而更好。

### 6.3 真实世界验证
- Collector：相机位姿对齐带来 25–50% 提升；纹理不对齐的协同训练仍可提升 40–65%；扩大空间分布使 `bin can` 从 30% 提升至 60%。
- Retriever（DROID）：对齐检索在各任务上比仅目标演示提升 5–80%，最高达 **70%**；**全量 DROID 协同训练在所有任务上均失败（0%）**，说明过度多样性会破坏训练稳定性。
- 标准化数据集元数据（任务描述、物体、位姿、空间位置）对检索至关重要。

## 7. 优点

- **问题重要且务实**：直面大规模机器人数据“采什么、怎么用”的核心痛点，兼具采集者与检索者双视角。
- **方法论巧妙**：用 BDDL + MimicGen 自动化片段分解，实现“少量人类演示 → 大规模可控组成数据集”，使真实世界中成本不可行的反事实实验成为可能。
- **控制变量严谨**：Collector 实验固定其余 DV 只变一个，Retriever 实验设计对齐/不对齐/高多样三档 + 反事实缺失技能，逻辑清晰。
- **仿真到真实的闭环验证**：不仅在自建仿真基准上验证，还在真实机器人 + 真实大规模数据集 DROID 上复现结论，增强说服力。
- **结论可操作**：明确指出相机位姿与空间布局应优先，物体纹理可弱化；检索优于全量训练，对社区数据采集与使用有直接指导意义。
- **开源与可复现**：提供项目网站与数据集生成框架。

## 8. 不足与局限

- **算力信息缺失**：未披露 GPU 型号/数量/训练时长，难以评估方法的经济性与可复现成本。
- **统计严谨性不足**：每配置仅 20–30 次 rollout，未报告置信区间或显著性检验，部分小幅度差异（如 6.67% vs 13.33%）可能不显著。
- **DV 覆盖有限**：未系统研究光照、材质、物体几何形状、背景场景、机器人本体等维度；纹理结论可能受“未变光照/材质”的实验设置限制，泛化性存疑。
- **任务范围窄**：均为桌面操作任务，未涉及移动操作、双臂、长时序多阶段任务等更复杂场景。
- **仿真-真实差距**：仿真中的纹理为分形噪声，真实物体外观更复杂；结论向其他机器人形态/传感器配置的迁移未验证。
- **DROID 元数据噪声**：物体位置用夹爪闭合启发式近似、颜色用 LLaVA 识别，均可能引入标注误差，影响检索策略的公平比较。
- **检索依赖元数据**：现有数据集普遍缺乏结构化元数据，本文需自行构建，实际推广存在工程门槛。
- **组合效应研究不足**：Collector 实验主要单 DV 变化，多 DV 联合变化与交互效应探讨较少。

（完）
