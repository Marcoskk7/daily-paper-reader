---
title: "MobileH2R: Learning Generalizable Human to Mobile Robot Handover Exclusively from Scalable and Diverse Synthetic Data"
title_zh: MobileH2R：仅利用可扩展且多样化的合成数据学习可泛化的人到移动机器人交接
authors: "Wang, Zifan, Chen, Ziqing, Chen, Junyu, Wang, Jilong, Yang, Yuxin, Liu, Yunze, Liu, Xueyi, Wang, He, Yi, Li"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Wang_MobileH2R_Learning_Generalizable_Human_to_Mobile_Robot_Handover_Exclusively_from_CVPR_2025_paper.pdf"
tags: ["query:robot-data"]
score: 9.0
evidence: 可扩展流水线生成多样合成人体全身运动数据与易模仿示范
tldr: 移动机器人需要在较大工作空间内可靠接收物体，而真实示范采集代价高、难以覆盖多样性。MobileH2R 提出仅依赖仿真合成数据学习可泛化的人到移动机器人交接技能，构建可扩展流水线生成多样的全身人体运动数据，并自动构造安全且利于模仿的示范，再通过四维模仿学习蒸馏大规模数据。该工作表明高质量合成数据可在无需真实示范的情况下获得泛化交接能力，为可扩展数据生成与策略学习提供了范例。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper
canonical_id: "work:c7df5f40f43d7dc07ea6f50a"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1506, \"height\": 1172}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1086, \"height\": 777}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 363, \"height\": 687}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 1193, \"height\": 1267}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 264, \"height\": 499}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 980, \"height\": 1855}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 500, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 350, \"height\": 532}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 693, \"height\": 1201}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 1506, \"height\": 1172}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 545, \"height\": 852}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 1283, \"height\": 1285}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-013.webp\", \"caption\": \"\", \"page\": 1, \"index\": 13, \"width\": 1011, \"height\": 747}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-014.webp\", \"caption\": \"\", \"page\": 1, \"index\": 14, \"width\": 427, \"height\": 585}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-015.webp\", \"caption\": \"\", \"page\": 1, \"index\": 15, \"width\": 422, \"height\": 591}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-016.webp\", \"caption\": \"\", \"page\": 1, \"index\": 16, \"width\": 1556, \"height\": 1169}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-017.webp\", \"caption\": \"\", \"page\": 1, \"index\": 17, \"width\": 581, \"height\": 429}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 552, \"height\": 594}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-019.webp\", \"caption\": \"\", \"page\": 4, \"index\": 19, \"width\": 405, \"height\": 324}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-020.webp\", \"caption\": \"\", \"page\": 4, \"index\": 20, \"width\": 604, \"height\": 413}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-021.webp\", \"caption\": \"\", \"page\": 4, \"index\": 21, \"width\": 677, \"height\": 369}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-022.webp\", \"caption\": \"\", \"page\": 4, \"index\": 22, \"width\": 1372, \"height\": 914}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-023.webp\", \"caption\": \"\", \"page\": 4, \"index\": 23, \"width\": 510, \"height\": 509}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-024.webp\", \"caption\": \"\", \"page\": 4, \"index\": 24, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 535, \"height\": 733}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 798, \"height\": 623}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-027.webp\", \"caption\": \"\", \"page\": 4, \"index\": 27, \"width\": 1312, \"height\": 654}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-028.webp\", \"caption\": \"\", \"page\": 4, \"index\": 28, \"width\": 546, \"height\": 730}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-029.webp\", \"caption\": \"\", \"page\": 4, \"index\": 29, \"width\": 432, \"height\": 578}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-030.webp\", \"caption\": \"\", \"page\": 4, \"index\": 30, \"width\": 713, \"height\": 358}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-031.webp\", \"caption\": \"\", \"page\": 4, \"index\": 31, \"width\": 554, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-032.webp\", \"caption\": \"\", \"page\": 4, \"index\": 32, \"width\": 448, \"height\": 557}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-033.webp\", \"caption\": \"\", \"page\": 4, \"index\": 33, \"width\": 554, \"height\": 451}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-034.webp\", \"caption\": \"\", \"page\": 4, \"index\": 34, \"width\": 363, \"height\": 687}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-035.webp\", \"caption\": \"\", \"page\": 4, \"index\": 35, \"width\": 421, \"height\": 421}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-036.webp\", \"caption\": \"\", \"page\": 4, \"index\": 36, \"width\": 625, \"height\": 378}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-037.webp\", \"caption\": \"\", \"page\": 4, \"index\": 37, \"width\": 724, \"height\": 395}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-038.webp\", \"caption\": \"\", \"page\": 4, \"index\": 38, \"width\": 799, \"height\": 1095}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-039.webp\", \"caption\": \"\", \"page\": 4, \"index\": 39, \"width\": 576, \"height\": 930}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-040.webp\", \"caption\": \"\", \"page\": 4, \"index\": 40, \"width\": 677, \"height\": 971}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 628, \"height\": 471}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-042.webp\", \"caption\": \"\", \"page\": 8, \"index\": 42, \"width\": 500, \"height\": 375}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-043.webp\", \"caption\": \"\", \"page\": 8, \"index\": 43, \"width\": 500, \"height\": 375}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-044.webp\", \"caption\": \"\", \"page\": 8, \"index\": 44, \"width\": 420, \"height\": 315}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-045.webp\", \"caption\": \"\", \"page\": 8, \"index\": 45, \"width\": 624, \"height\": 468}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-046.webp\", \"caption\": \"\", \"page\": 8, \"index\": 46, \"width\": 512, \"height\": 384}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-047.webp\", \"caption\": \"\", \"page\": 8, \"index\": 47, \"width\": 460, \"height\": 345}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-048.webp\", \"caption\": \"\", \"page\": 8, \"index\": 48, \"width\": 460, \"height\": 345}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-049.webp\", \"caption\": \"\", \"page\": 8, \"index\": 49, \"width\": 765, \"height\": 510}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-050.webp\", \"caption\": \"\", \"page\": 8, \"index\": 50, \"width\": 771, \"height\": 514}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-051.webp\", \"caption\": \"\", \"page\": 8, \"index\": 51, \"width\": 708, \"height\": 472}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-052.webp\", \"caption\": \"\", \"page\": 8, \"index\": 52, \"width\": 762, \"height\": 508}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-053.webp\", \"caption\": \"\", \"page\": 8, \"index\": 53, \"width\": 759, \"height\": 506}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-054.webp\", \"caption\": \"\", \"page\": 8, \"index\": 54, \"width\": 750, \"height\": 500}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-055.webp\", \"caption\": \"\", \"page\": 8, \"index\": 55, \"width\": 756, \"height\": 504}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper/fig-056.webp\", \"caption\": \"\", \"page\": 8, \"index\": 56, \"width\": 750, \"height\": 500}]"
motivation: 移动机器人交接任务工作空间大、场景多样，真实示范采集成本高且难以覆盖足够多样性。
method: 构建可扩展流水线生成多样合成全身人体运动数据，自动构造安全易模仿的示范，并用四维模仿学习蒸馏大规模数据。
result: 仅依赖合成数据即学到可泛化的视觉交接技能，无需真实世界示范，验证了合成数据管线的有效性。
conclusion: 表明高质量合成数据管线可替代真实示范，支撑可扩展的机器人技能学习。
paper_media_checked: true
reading_section: deep
---

## 摘要
本文提出 MobileH2R，一个用于学习可泛化的基于视觉的人到移动机器人（H2MR）交接技能的框架。与传统的固定基座交接不同，该任务要求移动机器人依靠其移动性在较大工作空间内可靠地接收物体。我们的核心见解是，可泛化的交接技能可以在仿真器中利用高质量合成数据来培养，而无需真实世界演示。为此，我们提出一个可扩展的流水线，用于生成多样化的合成全身人体运动数据；一种自动创建安全且利于模仿的演示的方法；以及一种高效的 4D 模仿学习方法，用于将大规模演示蒸馏为具有底盘-机械臂协调的闭环策略。在仿真器和真实世界中的实验评估表明，在所有情况下相较基线方法均有显著提升（成功率至少提高 15%）。实验还验证了大规模且多样化的合成数据能极大促进机器人学习，凸显了我们框架的可扩展性。

## Abstract
This paper introduces MobileH2R, a framework for learning generalizable vision-based human-to-mobile-robot (H2MR) handover skills. Unlike traditional fixed-base handovers, this task requires a mobile robot to reliably receive objects in a large workspace enabled by its mobility. Our key insight is that generalizable handover skills can be developed in simulators using high-quality synthetic data, without the need for real-world demonstrations. To achieve this, we propose a scalable pipeline for generating diverse synthetic full-body human motion data, an automated method for creating safe and imitation-friendly demonstrations, and an efficient 4D imitation learning method for distilling large-scale demonstrations into closed-loop policies with base-arm coordination. Experimental evaluations in both simulators and the real world show significant improvements (at least +15% success rate) over baseline methods in all cases. Experiments also validate that large-scale and diverse synthetic data greatly enhances robot learning, highlighting our scalable framework.

---

## 论文详细总结（自动生成）

# MobileH2R 论文深度总结

## 1. 核心问题与研究动机

- **任务定义**：人到移动机器人（Human-to-Mobile-Robot, H2MR）交接——移动机器人需依靠底盘移动能力，在较大工作空间内可靠接收人类递来的物体。与固定基座 H2R 交接相比，机器人需同时控制**底盘（SE(2)）**与**机械臂（SE(3)）**，并处理人类全身运动、导航与安全约束。
- **应用背景**：医疗辅助、工业装配线等场景需要移动机器人与人自然协作，安全、高效地完成物品传递。
- **核心瓶颈**：
  - 真实世界 H2R 训练存在安全风险与高昂成本，难以规模化采集人类演示。
  - 现有仿真数据集（如 HandoverSim 基于 DexYCB 仅 1,000 条序列）缺乏复杂度与多样性。
  - 现有方法（GenH2R）多针对固定基座机械臂，或仅建模手部/物体局部运动，忽略全身运动与底盘协调。
  - 传统“抓取估计 + 轨迹规划”分解式方法缺乏整体环境建模，泛化性差且规划耗时。
- **核心见解**：只要具备高质量合成数据（人体运动资产、物体资产、机器人演示），就可在仿真器中培养可泛化的交接技能，**无需真实世界演示**。

## 2. 方法论

### 2.1 核心思想
构建一个端到端框架，同时“扩展资产”与“扩展演示”，通过模仿学习蒸馏为闭环视觉运动策略。框架分为三部分：**MobileH2R-Sim 场景生成 → 安全且利于模仿的演示生成 → 4D 模仿学习策略**。

### 2.2 关键技术细节

**（1）MobileH2R-Sim：可扩展的全身体人体运动合成**

- **两阶段生成**：
  - *交接前阶段*：使用在 AMASS 上训练的 **Guided Motion Diffusion (GMD)** 生成多样化、任务无关的全身运动（走、跑、坐、下楼梯、跳舞等）。
  - *交接阶段*：任务特定的**局部手臂运动合成**——(a) 在可行区域随机采样交接点；(b) 用运动学优化器求解满足人体关节约束的手臂构型；(c) 插值生成平滑轨迹。
- **交互式设计**：人类智能体对机器人接近做出反应；当机器人进入特定距离（<1m）或超时触发阶段切换，而非静态动画回放。
- **资产规模化**：ShapeNet（8,836 个物体）、Acronym（抓取姿态）、DexGraspNet（精细手部姿态）；用 **LLM（GPT-4）** 生成与物体语义对齐的运动提示，使全身运动具备物体感知能力。
- **规模**：超过 **100K** 个交互式交接场景。

**（2）安全且利于模仿的演示生成**

- 以 **CHOMP** 优化式规划器为专家，利用特权信息（物体 6D 位姿、人手/人体位姿、候选抓取）进行梯度优化。
- **安全设计**：
  - *未来障碍物规避*：利用 oracle 信息预见未来时间窗内人与机器人的位置，逐时刻计算障碍损失，而非仅当前时刻。
  - *最终位姿约束*：机器人必须停在人前方、面对面完成交接，避免“绕到背后伸手”等虽无碰撞但令人不安的动作。
- **利于模仿的设计（视觉神经损失）**：
  - 训练**位姿预测网络 P**：视觉输入 → 物体位姿，定义视觉神经损失为预测位姿与真值之差。
  - 由于仿真渲染不可微，训练**视觉-状态恢复估计器 E**：以状态为输入，估计 P 的视觉神经损失，使梯度可回传至状态，从而在轨迹优化中隐式提升“视觉→状态→动作”的可学习性（见图 3）。
- 实验表明，过于启发式的相机朝向损失反而破坏轨迹连续性，效果更差。

**（3）4D 模仿学习策略**

- **输入**：前视相机 + 腕部相机的点云，分割为物体、手、人体三部分，对齐到机器人末端执行器坐标系。
- **4D 信息**：通过 **ICP 配准**重建相邻时刻点云并计算 flow，以近似历史点云坐标，增强当前帧特征（兼顾推理速度）。
- **非均匀点云编码**：因人体与手-物体点云空间尺度差异大，使用**不同采样半径的 Set Abstraction 层**分别处理（人体用较大半径，手-物体用较小半径），最后拼接为统一全局特征。
- **协调动作解码**：统一特征直接输入 MLP，**同时解码**底盘 SE(2) 动作与机械臂 SE(3) 动作。
- **损失函数**：`L = λ1·L_base + λ2·L_arm + λ3·L_pred`，其中 `L_pred` 为辅助的物体抓取位姿预测任务。

## 3. 实验设计

### 3.1 数据集 / 场景

| 设置 | 来源 | 训练/测试规模 | 特点 |
|------|------|--------------|------|
| **m0** | 合成 | 100k / 1k | 人类直线接近、简单交接 |
| **n0** | 合成 | 100k / 1k | 复杂全身运动（坐、跑、下楼梯、跳舞） |
| **s0** | DexYCB（HandoverSim） | 720 / 144 | 真实动捕数据，仅手-物体轨迹，补全人体模型 |

- 每次交接：6s 交接前阶段 + 1.05s 交接阶段；距离 <1m 或超时触发切换。

### 3.2 评估指标（Benchmark 协议）

- 遵循 GenH2R 评估协议：**成功率**（安全抓取且无碰撞）、**时间**（推理 + 执行）、**AS（Average Success）**——类似 AP 的成功率-时间曲线积分。
- 失败类型：人体接触、物体掉落、超时（Tmax = 15s）。

### 3.3 对比方法

1. **Grasp Selection + Trajectory Planning**：非端到端，GraspNet/真值抓取 + 逐步运动规划。
2. **GenH2R（预训练）**：固定基座端到端方法，仅输出 6D 臂动作。
3. **GenH2R（reprod.）**：在 n0 上重训，扩展为含移动底盘的 6D 臂动作 + IK 求解底盘。
4. **Ours（MobileH2R）**：完整方法。

### 3.4 真实世界实验

- 平台：**Galbot G1**（全向轮底盘 + 7-DOF 机械臂 + 头部/腕部深度相机），SAM2 分割点云。
- 用户研究：6 种物体 × 2 种设置（简单模仿 m0 / 复杂含对抗动作模仿 n0），各 30 次试验。

## 4. 资源与算力

- 文中仅提到：为公平比较推理/执行时间，计算时间在**空闲 RTX 3090 + 32 CPU 核心**上标准化。
- **未明确说明**：GPU 数量、训练总时长、总计算量（FLOPs）、数据生成流水线的具体耗时。
- 这是一个应在可复现性方面指出的信息缺口。

## 5. 实验数量与充分性

### 实验组数概览

| 实验类型 | 组数/配置 | 内容 |
|---------|----------|------|
| 方法对比（表 1） | 3 测试集 × 4 方法 | m0/n0/s0 上成功率、时间、AS |
| 数据规模（表 2） | 7 组 | 100k/10k/1k 演示；n0/m0/s0 资产 |
| 演示策略（表 3） | 5 组 | 无未来避障、无最终位姿约束、无模仿友好损失、相机朝向损失、完整 |
| 策略消融（表 4） | 4 组 | 无 flow、无人体信息、无协调动作、完整 |
| Sim-to-Real（表 5） | 2 设置 × 30 试次 | 简单/复杂场景用户研究 |
| 定性对比（图 4） | 2 场景 | 仿真碰撞场景 + 真实对抗场景 |

### 充分性与公平性评估

- **充分性**：覆盖方法对比、数据规模、演示生成策略、策略架构消融、仿真→真实迁移，维度较全面；每个合成设置 100k 训练场景规模可观。
- **公平性**：
  - 所有方法在相同 10k n0 训练集上训练，测试集统一。
  - GenH2R 既有预训练版本也有重训版本，避免“未适配”偏差。
  - 时间指标同时计入推理与执行，比仅计推理更贴近真实。
- **局限**：
  - 真实世界用户研究每种设置仅 30 次试验，统计置信度有限。
  - 仅在一个机器人平台（Galbot G1）上验证。
  - 未报告多次随机种子的方差/置信区间。

## 6. 主要结论与发现

1. **合成数据足以学习可泛化 H2MR 交接**：不使用真实机器人演示或人体动捕资产，在所有测试集上成功率至少提升 **15%**。
2. **端到端优于分解式规划**：相比“抓取选择 + 轨迹规划”，成功率平均高 **26.3%**，时间减少 **5.06s**，AS 提升 **28.6%**；后者主要因无法预见人体运动而频繁碰撞。
3. **底盘-臂协调至关重要**：相比仅学 6D 臂动作 + IK 求底盘的 GenH2R(reprod.)，完整方法在 m0/n0/s0 上再提升 **17.0%/20.5%/16.7%**。
4. **数据规模与多样性是关键**：
   - 100k vs 10k 演示：平均 +3.3%；1k vs 10k：平均 −13.9%。
   - 用不可扩展的 s0 动捕数据替代 n0：平均 −34.6%。
   - 简单 m0 资产在复杂 n0 上掉 8.1%，说明多样性对复杂场景泛化重要。
5. **演示设计影响显著**：
   - 无未来避障：成功率 −4.0%，人体接触率 10.9% → 16.1%。
   - 无最终位姿约束：成功率 −8.0%，接触率升至 19.8%。
   - 无模仿友好损失：成功率 −11.6%。
   - 手动相机朝向损失反而更差（54.0/42.8/56.0），说明需平衡而非启发式硬约束。
6. **策略消融**：无 flow 信息 −12.1%，无人体信息 −12.5%，无协调动作解码 −17.8%，三者均为必要设计。
7. **Sim-to-Real 成功**：真实用户研究中，简单设置 80.0% vs 40.0%，复杂设置 63.3% vs 30.0%。

## 7. 优点

- **数据可扩展性**：提出完整的“资产生成 → 演示生成 → 策略学习”自动化流水线，100K+ 场景规模，摆脱真实演示依赖，具有很强的工程可复制性。
- **创新的视觉神经损失**：通过训练估计器 E 将不可微渲染的视觉质量“代理”为可微状态损失，巧妙解决“演示成功但视觉不可学”的问题，是本文最具方法亮点的设计。
- **非均匀点云编码**：针对人体与手-物体尺度差异，使用不同采样半径的 Set Abstraction，避免 FPS 偏向人体点，细节考虑到位。
- **协调动作同时解码**：单一 MLP 同时输出底盘与机械臂动作，实验证明分开解码显著更差（−17.8%），验证了耦合设计的必要性。
- **安全设计具体且可验证**：未来避障 + 最终位姿约束均有消融数据支撑（碰撞率降低约 1/3）。
- **仿真与真实双重验证**：不仅停留在仿真，还在真实移动机器人上完成用户研究，并包含对抗性人类动作场景。
- **公平的基线处理**：同时报告 GenH2R 预训练与重训版本，时间指标计入执行时间。

## 8. 不足与局限

- **算力与训练成本未披露**：未说明 GPU 数量、训练时长、数据生成总耗时，影响可复现性与成本评估。
- **真实世界验证规模有限**：每设置仅 30 次试验、单一机器人平台（Galbot G1）、6 种物体，统计效力和平台泛化性证据偏弱。
- **依赖特权信息生成演示**：演示生成使用 oracle 物体位姿、人体位姿、候选抓取，真实部署时这些信息需由感知模块估计，感知误差对策略的影响未充分讨论。
- **分割依赖**：真实实验使用 SAM2 分割点云，分割失败或噪声对策略鲁棒性的影响未量化。
- **人体反应模型简化**：交互式人类智能体仅基于距离/超时触发阶段切换，未建模更复杂的人类意图、犹豫、让渡等行为。
- **仿真物理真实性**：GMD 生成的全身运动不保证物理可行（作者明确表示这不是目标），可能引入不自然的运动分布偏差。
- **任务结构预设**：固定为“6s 交接前 + 1.05s 交接”两阶段，对更灵活的真实交接时序（如人类临时改变主意）覆盖不足。
- **缺少方差报告**：未报告多次随机种子的均值±方差或置信区间，难以判断性能差异的统计显著性。
- **未讨论失败案例分析**：除定性图外，缺少对失败模式的系统分类与定量分析（如掉落 vs 碰撞 vs 超时各自占比）。

（完）
