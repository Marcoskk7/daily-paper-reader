---
title: "HumanoidGen: Data Generation for Bimanual Dexterous Manipulation via LLM Reasoning"
title_zh: HumanoidGen：基于LLM推理的双臂灵巧操作数据生成
authors: "Zhi Jing, Siyuan Yang, Jicong Ao, Ting Xiao, Yu-Gang Jiang, Chenjia Bai"
date: 2025-09-18
pdf: "https://papers.neurips.cc/paper_files/paper/2025/file/e4ef7454447baa15a424314e6284441b-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 10.0
evidence: 基于大模型推理的自动任务构建与示范采集框架，生成双臂灵巧操作数据
tldr: 现有机器人数据集与仿真基准多面向机械臂平台，双臂灵巧手的人形机器人任务与高质量示范严重不足，且自主数据采集困难。HumanoidGen 提出自动化任务创建与示范采集框架，借助原子灵巧操作与大语言模型推理生成物体与手部的空间关系约束，并据此自动构建任务和采集示范。该框架缓解了人形双臂灵巧操作数据稀缺问题，为相关策略学习提供了可扩展的数据生成途径。
source: NeurIPS-2025-Accepted
selection_source: topic_research
id: openreview-neurips-2025-mk9ykil8ep
canonical_id: "work:6564a8f550f8cdba45d6a85c"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://papers.neurips.cc/paper_files/paper/2025/file/e4ef7454447baa15a424314e6284441b-Paper-Conference.pdf"
official_link: "https://papers.neurips.cc/paper_files/paper/2025/hash/e4ef7454447baa15a424314e6284441b-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 2000, \"height\": 1106}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 1200, \"height\": 675}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 296, \"height\": 437}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 603, \"height\": 342}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 555, \"height\": 342}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 461, \"height\": 323}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 544, \"height\": 319}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-010.webp\", \"caption\": \"\", \"page\": 4, \"index\": 10, \"width\": 437, \"height\": 299}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-011.webp\", \"caption\": \"\", \"page\": 4, \"index\": 11, \"width\": 443, \"height\": 340}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-012.webp\", \"caption\": \"\", \"page\": 4, \"index\": 12, \"width\": 508, \"height\": 461}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 614, \"height\": 587}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 552, \"height\": 570}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 611, \"height\": 601}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 736, \"height\": 727}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 626, \"height\": 622}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 696, \"height\": 681}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 618, \"height\": 610}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 777, \"height\": 769}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 733, \"height\": 741}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 634, \"height\": 625}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 743, \"height\": 733}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-024.webp\", \"caption\": \"\", \"page\": 6, \"index\": 24, \"width\": 863, \"height\": 858}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-025.webp\", \"caption\": \"\", \"page\": 6, \"index\": 25, \"width\": 590, \"height\": 561}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-026.webp\", \"caption\": \"\", \"page\": 15, \"index\": 26, \"width\": 1200, \"height\": 675}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-027.webp\", \"caption\": \"\", \"page\": 15, \"index\": 27, \"width\": 1200, \"height\": 572}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-028.webp\", \"caption\": \"\", \"page\": 15, \"index\": 28, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-029.webp\", \"caption\": \"\", \"page\": 15, \"index\": 29, \"width\": 1280, \"height\": 720}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-030.webp\", \"caption\": \"\", \"page\": 17, \"index\": 30, \"width\": 515, \"height\": 306}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-031.webp\", \"caption\": \"\", \"page\": 17, \"index\": 31, \"width\": 490, \"height\": 306}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-032.webp\", \"caption\": \"\", \"page\": 17, \"index\": 32, \"width\": 598, \"height\": 336}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-033.webp\", \"caption\": \"\", \"page\": 20, \"index\": 33, \"width\": 1440, \"height\": 1062}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-034.webp\", \"caption\": \"\", \"page\": 20, \"index\": 34, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-035.webp\", \"caption\": \"\", \"page\": 20, \"index\": 35, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-036.webp\", \"caption\": \"\", \"page\": 20, \"index\": 36, \"width\": 1890, \"height\": 1418}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-037.webp\", \"caption\": \"\", \"page\": 21, \"index\": 37, \"width\": 349, \"height\": 349}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-038.webp\", \"caption\": \"\", \"page\": 21, \"index\": 38, \"width\": 349, \"height\": 347}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-039.webp\", \"caption\": \"\", \"page\": 21, \"index\": 39, \"width\": 349, \"height\": 348}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-040.webp\", \"caption\": \"\", \"page\": 21, \"index\": 40, \"width\": 348, \"height\": 346}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-041.webp\", \"caption\": \"\", \"page\": 21, \"index\": 41, \"width\": 349, \"height\": 348}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-042.webp\", \"caption\": \"\", \"page\": 21, \"index\": 42, \"width\": 347, \"height\": 348}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-043.webp\", \"caption\": \"\", \"page\": 21, \"index\": 43, \"width\": 347, \"height\": 346}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-044.webp\", \"caption\": \"\", \"page\": 21, \"index\": 44, \"width\": 349, \"height\": 346}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-045.webp\", \"caption\": \"\", \"page\": 21, \"index\": 45, \"width\": 346, \"height\": 347}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-046.webp\", \"caption\": \"\", \"page\": 21, \"index\": 46, \"width\": 349, \"height\": 345}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-047.webp\", \"caption\": \"\", \"page\": 21, \"index\": 47, \"width\": 347, \"height\": 347}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-048.webp\", \"caption\": \"\", \"page\": 22, \"index\": 48, \"width\": 1280, \"height\": 1280}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-049.webp\", \"caption\": \"\", \"page\": 22, \"index\": 49, \"width\": 1280, \"height\": 1280}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-050.webp\", \"caption\": \"\", \"page\": 22, \"index\": 50, \"width\": 1280, \"height\": 1280}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-051.webp\", \"caption\": \"\", \"page\": 22, \"index\": 51, \"width\": 1280, \"height\": 1280}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-mk9ykil8ep/fig-052.webp\", \"caption\": \"\", \"page\": 22, \"index\": 52, \"width\": 1280, \"height\": 1280}]"
motivation: 现有数据集与仿真基准多面向机械臂，人形机器人双臂灵巧操作任务与高质量示范严重缺乏。
method: 以原子灵巧操作为基础，利用大语言模型推理生成资产与手部空间约束，自动创建任务并采集示范数据。
result: 实现了双臂灵巧操作任务的自动构建与示范自动采集，填补了人形机器人仿真数据与任务的空白。
conclusion: 该框架为复杂双臂灵巧操作提供了可扩展的数据生成与任务构建方案，支撑后续策略学习。
paper_media_checked: true
reading_section: deep
---

## 摘要
对于机器人操作而言，现有的机器人数据集和仿真基准主要面向机械臂平台。然而，对于配备双臂和灵巧手的人形机器人，仿真任务和高质量演示仍然明显缺乏。双臂灵巧操作本质上更为复杂，因为它需要协调的臂部运动和手部操作，这使得自主数据收集颇具挑战。本文提出HumanoidGen，一种自动化任务创建与演示收集框架，利用原子灵巧操作和LLM推理生成关系约束。具体而言，我们基于原子操作为资产和灵巧手提供空间标注，并执行LLM规划器，根据物体可供性和场景生成用于臂部运动的一系列可执行空间约束。为进一步提升规划能力，我们采用一种蒙特卡洛树搜索变体来增强LLM在长时程任务和标注不足情况下的推理能力。在实验中，我们创建了一个包含增强场景的新基准，以评估所收集数据的质量。结果表明，2D和3D扩散策略的性能能够随生成数据集扩展。项目页面：https://openhumanoidgen.github.io。

## Abstract
For robotic manipulation, existing robotics datasets and simulation benchmarks predominantly cater to robot-arm platforms. However, for humanoid robots equipped with dual arms and dexterous hands, simulation tasks and high-quality demonstrations are notably lacking. Bimanual dexterous manipulation is inherently more complex, as it requires coordinated arm movements and hand operations, making autonomous data collection challenging. This paper presents HumanoidGen, an automated task creation and demonstration collection framework that leverages atomic dexterous operations and LLM reasoning to generate relational constraints. Specifically, we provide spatial annotations for both assets and dexterous hands based on the atomic operations, and perform an LLM planner to generate a chain of actionable spatial constraints for arm movements based on object affordances and scenes. To further improve planning ability, we employ a variant of Monte Carlo tree search to enhance LLM reasoning for long-horizon tasks and insufficient annotation. In experiments, we create a novel benchmark with augmented scenarios to evaluate the quality of the collected data. The results show that the performance of the 2D and 3D diffusion policies can scale with the generated dataset. Project page is https://openhumanoidgen.github.io.

---

## 论文详细总结（自动生成）

# HumanoidGen 论文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：现有机器人数据集与仿真基准主要面向单机械臂或轮式双臂平台，缺乏面向“人形机器人 + 双臂 + 灵巧手”的仿真任务与高质量示范数据。
- **核心难点**：双臂灵巧操作需要臂部运动与手指操作的协调控制，动作空间大、接触关系复杂、长时程任务多，自主数据采集困难。
- **现有方案不足**：
  - VR/外骨骼遥操作成本高，依赖真实场景布置与操作者技能；
  - 现有仿真基准如 Aloha、PerAct2、RoboTwin 多使用双臂夹爪或轮式机器人，任务与场景多样性有限；
  - HumanoidBench、BiGym 等虽涉及人形机器人，但数据采集依赖 VR 或 RL，成本较高。
- **论文目标**：提出 **HumanoidGen**，一个基于 LLM 推理的自动化框架，用于人形机器人双臂灵巧操作的任务创建、场景生成与示范采集，并构建 **HGen-Bench** 基准验证数据质量与策略可扩展性。

## 2. 方法论

### 2.1 核心思想

- 将复杂双臂灵巧操作分解为：
  - **手部原子操作**：如 grasp、pinch、press、open 等；
  - **臂部运动约束**：由 LLM 根据物体可供性、场景与任务描述生成空间关系约束链；
  - **约束优化求解**：将约束转化为末端位姿与关节轨迹优化问题，由现成运动规划器求解。
- 通过“空间标注 + LLM 代码生成 + 约束求解 + 碰撞管理 + MCTS 推理增强”形成自动化数据生成闭环。

### 2.2 空间标注

论文对资产与灵巧手进行关键点、关键轴标注，分为三类：

- **手部原子操作标注**：
  - 对每个原子操作标注关键点与轴；
  - 轴分为 approach axes、attach axes、parallel axes；
  - 例如 pinch 的 approach 轴定义接近方向，attach 轴定义拇指到食指的运动方向，parallel 轴定义操作中的旋转轴。
- **资产固有信息标注**：
  - 标注资产发挥功能的点与轴，如杯子的“倾倒”和“存储”功能对应不同点/轴。
- **资产操作标注**：
  - 定义资产上可执行原子操作的点与轴；
  - 同一资产可支持多种操作，同一操作也可使用不同关键点。
- **自动标注迁移**：
  - 利用 Stable Diffusion 特征匹配，将已标注资产的关键点/轴迁移到同类未标注资产；
  - 附录报告自动标注每资产约 0.7–0.8 秒，成功率 90%–100%。

### 2.3 场景生成

- LLM 根据资产库信息、场景细节和任务描述生成任务场景代码；
- 代码确定资产类别、数量、初始位姿、属性等；
- LLM 同时生成任务成功判据，例如“所有方块进入碗中”。

### 2.4 任务分解与关系约束

- 将长时程任务分解为动作序列  
  \(S=\{S_1,\dots,S_n\}\)，每步 \(S_i=(S_i^l,S_i^r)\) 包含左右手部分；
- 每步手部动作为原子操作 \(A_i\)，臂部运动为 \(M_i\)；
- 臂运动由两类约束定义：
  - **目标位姿约束** \(C_i^{goal}\)；
  - **路径约束** \(C_i^{path}\)；
- 约束形式包括点重合、点线距离、轴平行/正交等几何关系；
- 示例：抓取时约束手部抓取点与物体把手点重合，并约束接近轴与物体轴平行；拉抽屉时施加路径约束保持抓取姿态稳定。

### 2.5 约束求解

- 目标位姿求解转化为非线性优化：
  - 最小化约束违反项与关节正则项；
  - 满足正运动学、关系约束上下界、无碰撞约束；
  - 使用 pydrake 的 SNOPT 求解。
- 路径求解：
  - 在满足运动学、路径约束和无碰撞条件下最小化运动代价；
  - 使用 mplib 的约束运动规划器。

### 2.6 碰撞避免

- **主动碰撞避免**：LLM 在生成脚本时主动规划避碰动作，例如左手先撤回为右手让出空间。
- **动态碰撞管理**：LLM 动态维护“忽略碰撞对象列表”，在接触式操作中临时忽略手与抽屉等物体的碰撞，之后恢复碰撞检查，以兼顾接触操作与自由空间运动。

### 2.7 MCTS 推理增强

- 提出 **STCR 机制**：
  - **Segment**：按执行粒度将规划代码分段；
  - **Truncate**：执行到错误处截断，保留有效前缀；
  - **Combine**：将同一意图的原子步骤合并为执行单元；
  - **Resume**：保存已执行代码、错误代码和场景状态，供节点扩展时恢复。
- 在 STCR 树上使用 MCTS：
  - Selection 使用 DUCB 平衡探索与利用；
  - Expansion 调用 LLM 根据节点状态生成新代码；
  - Backpropagation 使用“有价值时刻”定义内在奖励，如成功抓取、成功 pinch、物体未掉落等。
- 目的：提升长时程任务和标注不足场景下的 LLM 推理成功率与规划多样性。

### 2.8 场景缩放

- 通过原始桌面场景与新房间场景之间的坐标变换矩阵，将物体、机器人、关键点与轴映射到新场景；
- 利用 RoboCasa 资产扩展到 120 多个场景，提高数据多样性。

## 3. 实验设计

### 3.1 Benchmark：HGen-Bench

- 机器人平台：**Unitree H1-2** 人形机器人 + **Inspire 灵巧手**；
- 每臂 7 DoF，每手 6 DoF，总动作空间 **26 维**；
- 仿真环境：正文称使用 **SAPIEN**，附录称 HGen-Bench 基于 **ManiSkill3 物理引擎**；
- 任务：20 个桌面操作任务，其中 12 个单臂任务、8 个双臂任务；
- 任务类型包括：
  - 小方块抓取/堆叠、瓶子抓取、杯子倾倒、放置；
  - 抽屉、盒子、笔记本电脑等铰接物体操作；
  - 双手交接、交接并存储等双臂协调与长时程任务；
- 观测：6 个相机视角的 RGB 与深度图像，包括双腕、第一人称和三个第三人称视角；
- 随机化：物体初始位置、姿态、铰接物体关节角在范围内随机化。

### 3.2 数据生成与执行实验

- 将 20 个任务按单臂/双臂、短/长时程、碰撞复杂度分为 4 组；
- 与 **RoboTwin 修改版**对比：加入灵巧手与额外标注，并关闭 LLM 主动动态碰撞管理；
- 使用 **DeepSeek-R1** 生成并执行示范脚本，比较最终成功率。

### 3.3 MCTS 有效性实验

- 任务：Block Stack Single、Blocks Stack Easy、Blocks Stack Hard、Pyramid Stack；
- 增加难度：
  - 移除方块的全部操作标注，迫使 LLM 仅从位姿推断约束；
  - 简化任务描述，提供最少指导；
- 比较 non-MCTS 与 MCTS 不同最大探索步数 \(N=2/3/8/12\)；
- 指标：推理成功率、token 消耗、不同成功计划数量。

### 3.4 策略学习实验

- 使用生成数据训练 **DP（2D Diffusion Policy）** 与 **DP3（3D Diffusion Policy）**；
- 每个任务收集 100 条示范；
- 分别用 20、50、100 条示范训练；
- 表 2 报告 14 个任务，附录表 3 报告全部 20 个任务；
- 每类训练 3 个随机种子，报告均值与标准差；
- DP 使用第一人称 RGB + 关节角；DP3 使用裁剪并下采样到 1024 点的点云 + 关节角。

### 3.5 附录补充实验

- **真实世界实验**：2 个任务（Dual Bottles Pick Easy、Close Laptop Hard），每任务采集 25 条真实轨迹，比较 5R、25R、100S+5R 训练设置；
- **自动资产标注评估**：5 个部件，每类 20 个资产；
- **额外挑战任务**：5 个任务，包括旋转保险箱旋钮、按烤面包机、开保险箱门、双臂抬锅、带障碍堆叠；
- **资源与效率分析**：统计各阶段平均时间与 token；
- **框架对比**：与 RoboGen、Gensim、Gensim2、RoboTwin、RoboFactory 比较；
- **不同大模型对比**：DeepSeek-R1、DeepSeek-Chat-v3、GPT-4o 语言/多模态版本，4 个代表任务。

## 4. 资源与算力

- 论文**未明确报告 GPU 型号、GPU 数量、总训练时长或总算力**。
- 提供了部分训练超参：
  - DP3 训练 3000 epochs，每 500 epochs 保存 checkpoint；
  - DP 训练 300 epochs，每 50 epochs 保存 checkpoint；
  - DP3 batch size 256，DP batch size 64；
  - 使用 AdamW，学习率 \(1\times10^{-4}\)，余弦学习率调度，500 步 warm-up；
  - 扩散训练 100 步，DP3 使用 DDIM，DP 使用 DDPM。
- 数据生成效率：
  - 自动标注平均约 1.17 秒；
  - 场景生成平均约 12.64 秒，LLM 平均约 2958 tokens；
  - 脚本生成平均约 18.31 秒，LLM 平均约 3745 tokens；
  - 数据采集执行平均约 14.40 秒；
  - 运动规划平均约 0.53 秒。
- 结论：**算力披露不足**，无法据此复现训练成本或进行能效比较。

## 5. 实验数量与充分性

### 5.1 实验数量

- 主数据生成实验：20 个任务，4 类场景，对比 HumanoidGen 与 RoboTwin 修改版；
- MCTS 实验：4 个任务 × 多种 MCTS 设置；
- 策略实验：DP/DP3 × 20/50/100 示范 × 14 或 20 个任务 × 3 seeds × 3 checkpoints；
- 真实实验：2 个任务，每任务 25 条真实轨迹，3 种训练数据配置；
- 自动标注：5 个部件类别，每类 20 个资产；
- 额外挑战任务：5 个任务；
- 不同 LLM 对比：4 个代表任务 × 4 种模型配置；
- 框架能力对比：6 个框架。

### 5.2 充分性与公平性评价

- **较充分之处**：
  - 覆盖单臂/双臂、短/长时程、自由空间/复杂碰撞、铰接物体、双手交接等多类任务；
  - 同时评估数据生成成功率、MCTS 推理增强、策略学习 scaling、真实世界迁移和自动标注效率；
  - 报告了均值与标准差，使用多个随机种子和 checkpoint；
  - 附录提供了任务描述、随机化范围、提示模板和生成代码样例，复现信息较丰富。
- **不足与公平性风险**：
  - 主实验主要对比 RoboTwin 修改版，缺少与其他 LLM 数据生成框架在相同任务上的定量对比；
  - RoboTwin 被改造以支持灵巧手，基线性能可能受改造质量影响；
  - 策略实验仅比较 DP 与 DP3，未与 ACT、RL、其他模仿学习方法比较；
  - 部分任务 DP/DP3 成功率为 0，说明长时程复杂任务仍未被现有策略有效学习；
  - 真实实验仅 2 个任务、每任务 20 次评估，规模较小；
  - MCTS 的 token 方差较大，成功率提升显著但成本波动明显；
  - 未报告训练算力，难以评估总体资源公平性。

## 6. 主要结论与发现

- HumanoidGen 能自动生成双臂灵巧操作任务与示范，在 20 个任务上平均成功率超过 50%，多数任务超过 75%；
- 在长时程和复杂碰撞任务中，HumanoidGen 明显优于 RoboTwin 修改版，动态碰撞管理是关键因素；
- MCTS 显著提升 LLM 在标注不足和长时程任务中的推理成功率：
  - Block Stack Single：63.3% → 98.3%；
  - Blocks Stack Easy：46.7% → 95.0%；
  - Blocks Stack Hard：18.3% → 98.3%；
  - Pyramid Stack：13.3% → 90.0%；
- MCTS 虽增加总 token 消耗，但每个成功执行的平均 token 消耗下降约 20%，并显著提高成功计划多样性；
- 生成数据可训练 DP 与 DP3，且性能随示范数量增加而提升；
- DP3 在部分简单任务上具有 few-shot 能力，例如 Cup Pour Easy 仅用 20 条示范达到 67.8%；
- DP 在 Open Box Hard 上从 20 条示范的 11.1% 提升到 100 条示范的 100%；
- 真实实验中，数据采集成功率超过 85%，单条轨迹采集约 13–16 秒；25 条真实数据显著优于 5 条，100 条仿真 + 5 条真实可达到与 25 条真实相当或更好的效果；
- 额外 5 个挑战任务成功率 73%–95.24%，显示框架具有一定可扩展性。

## 7. 优点

- **任务定位新颖**：首个系统面向“人形机器人 + 双臂 + 灵巧手”的自动任务生成与示范采集框架之一。
- **方法闭环完整**：空间标注、LLM 场景生成、约束代码生成、运动规划、碰撞管理、数据采集和策略评估形成完整流水线。
- **约束表示清晰**：用关键点/轴和几何关系编码灵巧操作意图，比仅生成高层任务计划更接近可执行控制。
- **动态碰撞管理有亮点**：通过 LLM 动态维护忽略碰撞列表，兼顾接触式操作与自由空间避碰，适合抽屉、盒子等长时程任务。
- **MCTS-STCR 设计有针对性**：将代码分段、截断、合并、恢复与树搜索结合，利用“有价值时刻”作为内在奖励，提升长时程推理成功率。
- **实验覆盖较广**：包含 20 个主任务、MCTS 消融、策略 scaling、真实实验、自动标注、额外挑战任务和多 LLM 对比。
- **数据 scaling 验证**：DP/DP3 随示范数量增加而提升，初步证明生成数据对策略学习有效。
- **工程效率较高**：自动标注、场景生成和轨迹采集时间有量化统计，具备一定可扩展性。

## 8. 不足与局限

- **人工标注未完全消除**：新资产类别或新原子操作仍需人工标注；自动迁移依赖同类资产和良好视角，对几何差异大的资产可能失败。
- **物理引擎与任务类型受限**：基于 SAPIEN/ManiSkill3，无法模拟变形物体、流体等；依赖低层运动规划，难以处理 push-T、布料展平等模糊或动态目标。
- **长时程策略学习仍困难**：Blocks Stack Easy/Hard、Handover and Storage 等任务上 DP/DP3 成功率为 0，说明生成数据虽有效，但现有策略难以学习复杂长时程行为。
- **基线对比有限**：主要与 RoboTwin 修改版比较，缺少与其他自动数据生成框架的同等任务定量对比；策略侧仅比较 DP/DP3。
- **真实实验规模较小**：仅 2 个任务、每任务 20 次评估，sim2real 泛化结论有限。
- **算力披露不足**：未报告 GPU 型号、数量、训练总时长，难以评估训练成本与可复现性。
- **LLM 依赖与成本**：规划依赖 DeepSeek-R1 等模型，MCTS 增加 token 消耗且方差较大；不同 LLM 在双臂长时程任务上性能有下降。
- **场景缩放较简化**：主要依赖坐标变换，未充分讨论新场景中的物理可行性、碰撞与语义合理性。
- **评估偏差风险**：部分 DP 结果出现“偶然成功”导致高成功率但不稳定，论文用 `*` 标注；成功率方差较大，部分任务结论需谨慎解读。

（完）
