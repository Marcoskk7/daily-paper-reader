---
title: Generalizable Domain Adaptation for Sim-and-Real Policy Co-Training
title_zh: 面向仿真与真实策略协同训练的可泛化域适应
authors: "Shuo Cheng, Liqian Ma, Zhenyang Chen, Ajay Mandlekar, Caelan Reed Garrett, Danfei Xu"
date: 2025-09-18
pdf: "https://papers.neurips.cc/paper_files/paper/2025/file/1185c89347a3f21ffc48c9d083c9437c-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 8.0
evidence: 利用自动仿真演示生成的仿真-真实联合训练
tldr: 针对真实机器人演示数据昂贵、仿真数据存在域差距的问题，本文提出仿真与真实联合训练框架，主要利用自动生成的仿真演示并辅以少量真实演示学习操作策略。方法核心是对齐跨域观测与动作的联合分布，学习域不变且任务相关的特征空间。实验表明该框架能在少量真实数据下提升策略的泛化性与真实部署效果，为可扩展的机器人数据生成与策略学习提供了思路。
source: NeurIPS-2025-Accepted
selection_source: topic_research
id: openreview-neurips-2025-ufkaxyjt1f
canonical_id: "work:dd8099a6ffefc2ff07c07eba"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://papers.neurips.cc/paper_files/paper/2025/file/1185c89347a3f21ffc48c9d083c9437c-Paper-Conference.pdf"
official_link: "https://papers.neurips.cc/paper_files/paper/2025/hash/1185c89347a3f21ffc48c9d083c9437c-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 503, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 379, \"height\": 360}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 774, \"height\": 735}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 397, \"height\": 365}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 430, \"height\": 408}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 5340, \"height\": 183}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 1412, \"height\": 1057}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-014.webp\", \"caption\": \"\", \"page\": 4, \"index\": 14, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-015.webp\", \"caption\": \"\", \"page\": 4, \"index\": 15, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 5340, \"height\": 394}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-028.webp\", \"caption\": \"\", \"page\": 9, \"index\": 28, \"width\": 1838, \"height\": 745}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-029.webp\", \"caption\": \"\", \"page\": 9, \"index\": 29, \"width\": 997, \"height\": 819}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-030.webp\", \"caption\": \"\", \"page\": 24, \"index\": 30, \"width\": 2452, \"height\": 1858}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-031.webp\", \"caption\": \"\", \"page\": 24, \"index\": 31, \"width\": 834, \"height\": 544}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-032.webp\", \"caption\": \"\", \"page\": 25, \"index\": 32, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-033.webp\", \"caption\": \"\", \"page\": 25, \"index\": 33, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-034.webp\", \"caption\": \"\", \"page\": 25, \"index\": 34, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-035.webp\", \"caption\": \"\", \"page\": 25, \"index\": 35, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-036.webp\", \"caption\": \"\", \"page\": 25, \"index\": 36, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-037.webp\", \"caption\": \"\", \"page\": 25, \"index\": 37, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-038.webp\", \"caption\": \"\", \"page\": 25, \"index\": 38, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-039.webp\", \"caption\": \"\", \"page\": 25, \"index\": 39, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-040.webp\", \"caption\": \"\", \"page\": 25, \"index\": 40, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-041.webp\", \"caption\": \"\", \"page\": 25, \"index\": 41, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-042.webp\", \"caption\": \"\", \"page\": 25, \"index\": 42, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-043.webp\", \"caption\": \"\", \"page\": 25, \"index\": 43, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-044.webp\", \"caption\": \"\", \"page\": 25, \"index\": 44, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-045.webp\", \"caption\": \"\", \"page\": 25, \"index\": 45, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-046.webp\", \"caption\": \"\", \"page\": 25, \"index\": 46, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-047.webp\", \"caption\": \"\", \"page\": 25, \"index\": 47, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-048.webp\", \"caption\": \"\", \"page\": 25, \"index\": 48, \"width\": 520, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-049.webp\", \"caption\": \"\", \"page\": 29, \"index\": 49, \"width\": 500, \"height\": 510}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-050.webp\", \"caption\": \"\", \"page\": 29, \"index\": 50, \"width\": 499, \"height\": 511}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-051.webp\", \"caption\": \"\", \"page\": 29, \"index\": 51, \"width\": 1283, \"height\": 529}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-ufkaxyjt1f/fig-052.webp\", \"caption\": \"\", \"page\": 29, \"index\": 52, \"width\": 1289, \"height\": 529}]"
motivation: 真实机器人演示数据采集成本高，仿真数据虽可自动生成却存在明显域差距。
method: 提出仿真-真实联合训练框架，对齐跨域观测与动作分布以学习域不变特征。
result: 仅需少量真实演示即可提升操作策略的泛化性和真实环境部署性能。
conclusion: 为利用自动生成仿真数据训练可迁移机器人策略提供了联合训练方案。
---

## 摘要
行为克隆在机器人操作中已展现出潜力，但大规模获取真实世界演示成本高昂。仿真数据提供了一种可扩展的替代方案，尤其是随着自动演示生成技术的进步，然而将策略迁移到真实世界仍受多种仿真域与真实域之间差异的阻碍。在本工作中，我们提出一个统一的仿真与真实协同训练框架，用于学习可泛化的操作策略，该框架主要利用仿真数据，仅需少量真实世界演示。我们方法的核心是学习一个域不变且任务相关的特征空间。我们的关键见解是：对齐跨域观测及其对应动作的联合分布，比仅对齐观测（边缘分布）能提供更丰富的信号。我们通过在协同训练框架中嵌入一种受最优传输（OT）启发的损失来实现这一点，并将其扩展为非平衡OT框架，以处理大量仿真数据与有限真实样本之间的不平衡。我们在具有挑战性的操作任务上验证了该方法，表明其能够利用大量仿真数据在真实世界成功率上取得最高30%的提升，甚至泛化到仅在仿真中见过的场景。

## Abstract
Behavior cloning has shown promise for robot manipulation, but real-world demonstrations are costly to acquire at scale. While simulated data offers a scalable alternative, particularly with advances in automated demonstration generation, transferring policies to the real world is hampered by various simulation and real domain gaps. In this work, we propose a unified sim-and-real co-training framework for learning generalizable manipulation policies that primarily leverages simulation and only requires a few real-world demonstrations. Central to our approach is learning a domain-invariant, task-relevant feature space. Our key insight is that aligning the joint distributions of observations and their corresponding actions across domains provides a richer signal than aligning observations (marginals) alone. We achieve this by embedding an Optimal Transport (OT)-inspired loss within the co-training framework, and extend this to an Unbalanced OT framework to handle the imbalance between abundant simulation data and limited real-world examples. We validate our method on challenging manipulation tasks, showing it can leverage abundant simulation data to achieve up to a 30\% improvement in the real-world success rate and even generalize to scenarios seen only in simulation.

---

## 论文详细总结（自动生成）

# 论文结构化总结：《Generalizable Domain Adaptation for Sim-and-Real Policy Co-Training》

## 1. 核心问题与研究背景

- **核心痛点**：行为克隆（BC）在机器人操作中有效，但真实世界演示数据采集成本高、耗时长，难以规模化；仿真数据可借助物理仿真器、程序化场景生成与自动演示生成（MimicGen）低成本、大批量产出，但存在显著的 **sim-to-real 域差距**（视觉外观、光照纹理、传感器噪声、渲染差异、动作动力学差异）。
- **现有方法不足**：
  - 域随机化 / 数据增强：依赖人工调参，随机化参数难以覆盖真实分布。
  - 像素级域适应：需图像翻译，流程复杂。
  - 特征级域适应（如 MMD）：多只对齐**边缘观测分布**，可能破坏动作相关的细粒度结构。
  - Sim-and-real 协同训练（直接混合数据训练单一策略）：提升数据多样性，但**缺乏显式的跨域特征对齐约束**。
- **问题设定**：源域（仿真）与目标域（真实）共享状态空间 S 与动作空间 A，观测由发射函数 E(s) 生成（RGB / 点云 + 本体感受 x）。关键挑战是：
  1. **数据极度不平衡**：N_src ≫ N_tgt；
  2. **部分重叠**：真实演示只覆盖状态空间中很小的子集，大量仿真状态无对应真实样本。
- **目标**：学习单一策略 π_θ(a|z, x) 与编码器 f_φ，使 (a) 重叠区域跨域嵌入对齐；(b) **仅在仿真中出现过的状态**在真实部署时也能被正确映射，实现 OOD 泛化。

## 2. 方法论

### 核心思想
- 对齐跨域的**联合分布** P_src(f_φ(o), a) 与 P_tgt(f_φ(o), a)（实践中用本体感受 x 替代 a），而非仅对齐观测边缘分布。理由是联合对齐能保留“观测—动作”的几何关系，提供更丰富、更任务相关的监督信号。

### 关键技术细节
- **联合代价矩阵**：
  C_φ = α₁·d_Z(f_φ(o_src), f_φ(o_tgt)) + α₂·d_A(a_src, a_tgt)
  - 实践中因仿真与真实遥操作的动作表示/控制器特性不一致，d_A 不可靠，改用**本体感受状态 x**（末端位姿、关节角等），跨域表示更一致。
- **OT 双层优化**：内层用 Sinkhorn 求近似最优传输计划 Π；外层更新编码器 f_φ 以降低该计划下的传输代价。
- **非平衡最优传输（UOT）**：放松标准 OT 的严格边缘约束，允许部分质量传输：
  L_UOT = min_Π ⟨Π, Ĉ_φ⟩_F + ε·Ω(Π) + τ·KL(Π1‖p) + τ·KL(Πᵀ1‖q)
  - 熵正则 Ω 便于 Sinkhorn 求解；τ 控制对批边缘分布的偏离惩罚；
  - 作用：对相似子集选择性对齐，忽略不匹配部分，避免“多对少”造成的潜空间扭曲与伪对齐。
- **时间对齐采样（Temporally-Aware Sampling）**：
  - 用 DTW 在轨迹级计算源/目标轨迹的本体感受序列相似度，归一化距离 d̄；
  - softplus 形式权重 w = 1/(1 + exp(10·(d̄ − 0.01)))，偏向相似轨迹对；
  - 两阶段采样：先采相似轨迹对，再从中采 transition（可选在 DTW 匹配时间步附近采样）；
  - 目的：提高 mini-batch 内源/目标样本处于相近任务阶段的概率，降低传输计划噪声。
- **联合训练目标**：L = L_BC(f_φ, π_θ) + λ·L_UOT(f_φ)，BC 损失在源域与目标域数据上共同计算，OT 损失作为特征正则项。
- **算法流程（Alg. 1）**：预计算轨迹对 DTW → 按策略采样配对 batch → 编码特征 → 构造成本矩阵 → Sinkhorn 求 Π* → 计算 L_UOT → 另采 batch 计算 L_BC → 联合梯度更新。

## 3. 实验设计

- **任务（6 个桌面操作）**：Lift、BoxInBin、Stack、Square、MugHang、Drawer，覆盖密集物体交互、长时序推理与高精度控制。
- **平台**：真实端为 Franka Emika Panda + Intel RealSense D435，20Hz 关节阻抗控制，Meta Quest 3 遥操作；仿真端为 Robosuite，并对相机位姿与内参做校准以缩小域差距。
- **数据划分**：
  - 仿真：每任务 10 条人类演示 → MimicGen 合成 200–1000 条（Source 区）；Target 区 10 条；Target-OOD 区完全留出。
  - 真实：每任务 10–25 条演示（Lift 10、Stack 25、BoxInBin 20、MugHang 15、Square 25、Drawer 25）+ 1000 条仿真轨迹。
- **OOD 设置**：Reset（初始位姿超出演示范围）、Texture（未见纹理）、Shape（未见物体形状）。
- **域偏移（仿真）**：Viewpoint1-Point（约 30°）、Viewpoint3-Point（约 90°）、Perturbation-Point（±0.01 点云噪声）、Viewpoint1-Image（20°）、Texture-Image（桌面纹理替换）。
- **观测模态与骨干**：点云用 3D Diffusion Policy + PointNet（2048 点 FPS 下采样）；图像用 Diffusion Policy + ResNet-18（480×640 → 120×160 → 108×144 裁剪）。
- **对比基线**：Source-only、Target-only、MMD（边缘特征对齐）、Co-training（混合数据训练，最强基线）。
- **评测指标**：grasp / full 任务成功率，分 in-distribution 与 OOD；含 sim-to-sim 与 sim-to-real 两套测试台。

## 4. 资源与算力

- **论文提供的提取文本中未明确给出 GPU 型号、数量、训练时长或总计算量**。NeurIPS 检查表中作者声称“附录提供完整算力细节”，但所给附录（B–I 节）仅包含任务/硬件/模型/超参，未见算力统计。
- 可获得的训练配置信息：
  - BC 损失 batch size = 256，co-training 比例 0.9；
  - OT 损失 batch size = 128，λ = 0.1，ε = 0.0005，τ = 0.01；
  - 真机数据采集：20Hz 控制，每任务 10–25 条遥操作演示；
  - 仿真数据规模：每任务 200–1000 条（scaling 实验为 100/300/500/1000）。
- 结论：**算力信息缺失**，对复现成本评估与能效比较构成一定障碍。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 表 1：sim-to-sim 图像策略，3 任务 × 2 种域偏移（视角/纹理）× (Target, Target-OOD)；
  - 表 3：sim-to-sim 点云策略，6 任务 × 3 种偏移（V1/V3/P）× (T, T-O)；
  - 表 2 / 表 4：真实世界 OOD（图像：Reset、Texture；点云：Reset、Shape、Reset+Shape）；
  - 表 7 / 表 8：真实世界 in-distribution（图像 3 任务、点云 6 任务）；
  - 表 9：极少样本（1 demo / 5 demo）对比；
  - 表 6：超参敏感性（ε、τ、采样窗口，2 任务）；
  - 图 9：采样策略消融（含 oracle 配对上界）；
  - 图 4(b)：仿真数据量 scaling（100/300/500/1000）；
  - 图 4(a)、图 11：t-SNE 潜空间可视化；图 10：传输计划可视化。
- **充分性评价**：
  - **优点**：任务数、模态数、域偏移类型较丰富；sim-to-sim 与 sim-to-real 双测试台互补；OOD 设计（Shape/Reset/Texture、Target-OOD 区）较严谨；消融覆盖采样、超参、数据规模、少样本，较全面。
  - **不足**：作者在检查表中明确承认**未报告误差棒 / 置信区间 / 显著性检验**，理由是真实实验成本高；每个条件的试验次数、随机种子数未在正文说明；真实 OOD 部分基线成功率为 0（如 Target-only），小样本下 0 值可能受试验次数影响，统计稳健性存疑；基线调参程度（尤其 MMD、Co-training 的超参搜索）未详细披露，公平性难以完全判断；未与域随机化、像素级 DA 等经典 sim2real 方法对比。

## 6. 主要结论与发现

- **H1（有效性）**：方法在仿真与真实、两种模态下均匹配或优于所有基线；真实 in-distribution 平均 full 成功率 0.73（图像）/ 0.77（点云）。
- **H2（OOD 泛化）**：在 Target-OOD 与真实 OOD 场景显著优于基线。真实图像 OOD 平均 full 成功率 0.40 vs Co-training 0.10；点云 OOD 0.67 vs 0.50；BoxInBin/Stack 在纹理或新位姿下达 0.7/0.4（Co-training 仅 0.3/0.0）。
- **H3（多模态通用）**：图像与点云输入均获一致增益。
- **H4（仿真数据 scaling）**：仿真轨迹从 100 增至 1000，OOD 成功率显著上升，说明域不变潜空间使策略能外推到真实数据未覆盖区域。
- **基线行为分析**：Target-only 分布内尚可但 OOD 崩溃（0）；MMD 的全局统计对齐较粗糙，可能破坏任务结构、损害源域性能；Co-training 在训练/评估区域重叠时表现好，重叠缺失时泛化差。
- **机制验证**：t-SNE 显示本文方法使源/目标特征形成良好混合簇；传输计划可视化显示相似状态被高概率匹配；采样消融显示无采样版本在长时序任务 OOD 上明显退化，本文方法接近 oracle 配对上界；超参在 ε、τ ∈ [0.001, 0.1]、窗口 5–20 内较稳健。

## 7. 优点

- **洞察清晰且有针对性**：指出“仅对齐边缘分布不足”，改用联合（观测—本体感受）分布对齐，直接服务于动作预测所需的结构保持。
- **UOT 与问题设定高度契合**：数据不平衡 + 部分重叠正是 UOT 的适用场景，理论上比强制边缘约束的 OT 更合理。
- **时间对齐采样实用**：用 DTW + softplus 权重解决 mini-batch OT 在长时序机器人数据上的配对噪声问题，且有消融与 oracle 上界佐证。
- **工程细节扎实**：相机内外参校准、点云裁剪与 FPS 下采样、图像裁剪策略、双模态骨干选择均有说明；伪代码完整。
- **评测设计较严谨**：sim-to-sim 与 sim-to-real 双轨、显式划分 Target/Target-OOD、多类型 OOD（Shape/Reset/Texture）、含少样本与数据 scaling 实验。
- **可复现性承诺**：提供项目网页、代码与数据，附录含任务/硬件/训练细节。
- **诚实披露局限**：明确指出仅处理视觉 gap、依赖 MimicGen 与准静态抓取任务。

## 8. 不足与局限

- **问题覆盖受限**：仅处理视觉观测域差距，**未处理动作动力学 / 控制器差异**；依赖 MimicGen，仅适用于预抓取、准静态交互任务，难以覆盖接触丰富、可变形物体或动态任务。
- **数据假设较强**：需要少量**与仿真行为对齐的 on-task 真实演示**，不支持非结构化数据（如 play data）；若真实演示与仿真行为偏差大，DTW 配对与联合对齐可能失效。
- **统计严谨性不足**：无误差棒、置信区间与显著性检验；真实实验每条件试验次数未报告；部分 OOD 成功率绝对值偏低（如 0.40、0.1），结果对随机性敏感的风险未量化。
- **基线覆盖有限**：缺少与域随机化、像素级 DA、其他 sim2real 表征学习方法（如对比学习、对抗对齐）的比较；对基线超参调优程度未说明，公平性存在不确定性。
- **算力与效率信息缺失**：未报告 GPU 型号/数量/训练时长；DTW 需预计算所有轨迹对（复杂度随轨迹数平方增长），大规模数据下的可扩展性与训练开销未讨论。
- **超参与实现细节**：λ、ε、τ 虽显示鲁棒，但仍需设定；UOT 的 Sinkhorn 迭代次数、收敛判据等未详述。
- **泛化边界未验证**：仅在 Franka + 桌面操作、固定相机配置下验证；跨机器人本体、跨任务族、移动平台等场景未涉及。
- **社会影响讨论缺失**：检查表中 Broader Impacts 填 NA，未讨论潜在误用或安全风险（对通用机器人操作算法而言风险较低，但披露不足）。

（完）
