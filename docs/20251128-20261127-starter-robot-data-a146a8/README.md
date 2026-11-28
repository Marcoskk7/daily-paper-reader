# robot-data · 入门导读

<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251128-20261127-starter-robot-data-a146a8/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251128-20261127-starter-robot-data-a146a8/papers.md" download data-no-router>下载 Markdown 清单</a></div>

- **研究方向**：查找机器人数据生成及机器人能力获取相关论文 保留原需求全部核心边界；本次聚焦已有关键词：robot data generation 该关键词原语义：papers on generating robot data for learning and evaluation
- **本次细化**：本次仅聚焦原有关键词「robot data generation」，不扩展原范围。
- **覆盖范围**：arXiv 2025-11-28 ~ 2026-11-27；顶会近 24 个月（2024-11-28 ~ 2026-11-27）
- **精选论文**：共 50 篇（精读 50 篇 · 速读 0 篇）

> 说明：导读基于窗口内精选论文的标题、摘要与速览整理，不代表完整领域史，关键结论请结合原文核验。

## 方向概览

机器人数据生成旨在突破真实示范采集的成本与规模瓶颈，为策略学习与评测提供可扩展的数据供给。当前技术脉络大致分为三类：基于仿真与数字孪生的自动化数据生产、利用生成模型（视频扩散、世界模型）合成与增广观测-动作对、以及从人类视频或非机器人数据中重定向与迁移经验。关键挑战在于合成数据与真实世界在视觉外观、物理接触和动作对齐上的一致性，以及如何以任务相关的方式筛选和组合多源数据以最大化下游策略收益。

**核心代表论文：**

- [Data Pyramid for Embodied Manipulation: A Survey](/20251128-20261127-starter-robot-data-a146a8/2607.24744v2-data-pyramid-for-embodied-manipulation-a-survey)（`Arxiv2607` · 9.0分） — 面向具身操作的数据金字塔：综述
- [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（`ICML25` · 9.0分） — DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展
- [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.36171v1-skillweaver-agentic-exploration-over-neural-interaction-skills-for-scalable-robot-data-generation)（`Arxiv2609` · 10.0分） — SkillWeaver：面向可扩展机器人数据生成的神经交互技能智能体探索
- [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（`Arxiv2608` · 10.0分） — Ego2Robot：从第一人称人类数据可扩展地合成机器人数据
- [ComSim: Building Scalable Real-World Robot Data Generation via Compositional Simulation](/20251128-20261127-starter-robot-data-a146a8/2604.11386v1-comsim-building-scalable-real-world-robot-data-generation-via-compositional-simulation)（`Arxiv2604` · 10.0分） — ComSim：通过组合式仿真构建可扩展的真实世界机器人数据生成

## 1. 仿真与数字孪生驱动的自动化数据生产

这一路线以仿真器为数据工厂，核心问题是降低场景构建、任务指定与轨迹生成的人工投入。DexScale 通过自动化域随机化与适应实现 Sim2Real 数据扩展；RoboTwin 利用三维生成模型从单图构建物体数字孪生，并用大语言模型生成空间约束与运动代码；AutoRSR 与 ARSTAG 进一步将真实工作空间扫描或单张图像加指令自动转换为可执行仿真数据，减少标定与遥操作。ComSim 则提出经典仿真与神经仿真组合的闭环，用少量真实数据提升合成视频的真实感。该路线的适用边界在于物理接触保真度与场景重建质量，对可变形物体和复杂接触任务仍需专门处理。

**相关论文：**

- [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（`ICML25` · 9.0分） — DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展
- [RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins](/conference/cvpr-2025/cvpr-2025-mu-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins-cvpr-2025-paper-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins)（`CVPR25` · 10.0分） — RoboTwin：基于生成式数字孪生的双臂机器人基准
- [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2610.20336v1-autorsr-automated-real-to-sim-to-real-data-generation-for-scalable-robot-learning)（`Arxiv2610` · 10.0分） — AutoRSR：面向可扩展机器人学习的自动化真实-仿真-真实数据生成
- [ARSTAG: An Agentic Real2Sim2Real System for Task-Specific Robot Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.24563v1-arstag-an-agentic-real2sim2real-system-for-task-specific-robot-data-generation)（`Arxiv2609` · 10.0分） — ARSTAG：一种面向任务特定机器人数据生成的智能体式Real2Sim2Real系统
- [ComSim: Building Scalable Real-World Robot Data Generation via Compositional Simulation](/20251128-20261127-starter-robot-data-a146a8/2604.11386v1-comsim-building-scalable-real-world-robot-data-generation-via-compositional-simulation)（`Arxiv2604` · 10.0分） — ComSim：通过组合式仿真构建可扩展的真实世界机器人数据生成

## 2. 生成模型驱动的观测-动作合成与增广

该方向用视频扩散或世界模型在保留动作标签的前提下合成照片级观测，以弥合视觉 Sim2Real 差距。RoboRender 以仿真深度与机器人掩码为条件将仿真轨迹渲染为真实视频；CRAFT 用边缘结构引导视频扩散生成双臂演示并支持视角与外观增广；RoboDream 以渲染运动为锚点解耦轨迹执行与环境合成，支持物体与场景替换。FailureGen 与 WorldContact 则分别用世界模型生成失败数据与可变形物体交互数据。关键挑战是生成视频与动作标签的物理一致性，RoboCurate 通过仿真回放验证动作质量提供了筛选思路。

**相关论文：**

- [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](/20251128-20261127-starter-robot-data-a146a8/2610.09254v1-roborender-robot-oriented-video-generation-for-visual-sim-to-real-transfer)（`Arxiv2610` · 9.0分） — RoboRender：面向机器人的视频生成用于视觉仿真到现实迁移
- [CRAFT: Video Diffusion for Bimanual Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2604.03552v1-craft-video-diffusion-for-bimanual-robot-data-generation)（`Arxiv2604` · 10.0分） — CRAFT：面向双臂机器人数据生成的视频扩散
- [RoboDream: Compositional World Models for Scalable Robot Data Synthesis](/20251126-20261125-starter-robot-data-a146a8/2606.02577v1-robodream-compositional-world-models-for-scalable-robot-data-synthesis)（`Arxiv2606` · 10.0分） — RoboDream：面向可扩展机器人数据合成的组合式世界模型
- [FailureGen: Scalable Robot Failure Data Generation with World Models](/20251126-20261125-starter-robot-data-a146a8/2611.22367v1-failuregen-scalable-robot-failure-data-generation-with-world-models)（`Arxiv2611` · 9.0分） — FailureGen：基于世界模型的可扩展机器人故障数据生成
- [WorldContact: A Contact-Centric World Model for Scalable Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2609.19600v1-worldcontact-a-contact-centric-world-model-for-scalable-robot-learning)（`Arxiv2609` · 9.0分） — WorldContact：一种面向可扩展机器人学习的以接触为中心的世界模型
- [RoboCurate: Harnessing Diversity with Action-Verified Neural Trajectory for Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2602.18742v1-robocurate-harnessing-diversity-with-action-verified-neural-trajectory-for-robot-learning)（`Arxiv2602` · 9.0分） — RoboCurate：利用动作验证的神经轨迹驾驭多样性以推动机器人学习

## 3. 人类视频与非机器人数据的重定向与迁移

利用丰富的人类操作视频或廉价合成数据来扩充机器人经验，是绕开真机采集的另一条路径。Ego2Robot 将第一视角人类视频通过动作重定向与视觉合成转为大规模机器人数据，并验证其预训练收益；RoboEdit 将人类视频编辑为动作一致的机器人视频并对齐三维手部状态；MobileH2R 则完全依赖合成人体运动数据学习移动机器人交接。RoboTok 从互联网视频检索相关人类示范，Learning Robot Behavior Priors 探索非具身程序化数据作为行为先验。该路线的核心难点是跨本体动作映射的物理可行性与视觉域差距。

**相关论文：**

- [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（`Arxiv2608` · 10.0分） — Ego2Robot：从第一人称人类数据可扩展地合成机器人数据
- [RoboEdit: Turning Human Manipulation Videos into Scalable Robot Experience](/20251128-20261127-starter-robot-data-a146a8/2608.18948v2-roboedit-turning-human-manipulation-videos-into-scalable-robot-experience)（`Arxiv2608` · 9.0分） — RoboEdit：将人类操作视频转化为可扩展的机器人经验
- [MobileH2R: Learning Generalizable Human to Mobile Robot Handover Exclusively from Scalable and Diverse Synthetic Data](/conference/cvpr-2025/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-scalable-and-diverse-synthetic-data)（`CVPR25` · 9.0分） — MobileH2R：仅利用可扩展且多样化的合成数据学习可泛化的人到移动机器人交接
- [RoboTok: An Internet-Scale Data Engine for Human Demonstration Retrieval and Dexterous Manipulation Learning](/20251128-20261127-starter-robot-data-a146a8/2609.03199v1-robotok-an-internet-scale-data-engine-for-human-demonstration-retrieval-and-dexterous-manipulation-learning)（`Arxiv2609` · 9.0分） — RoboTok：面向人类示范检索与灵巧操作学习的互联网规模数据引擎
- [Learning Robot Behavior Priors from Non-Robotic Synthetic Data](/20251126-20261125-starter-robot-data-a146a8/2610.31275v1-learning-robot-behavior-priors-from-non-robotic-synthetic-data)（`Arxiv2610` · 9.0分） — 从非机器人合成数据中学习机器人行为先验

## 4. 自改进闭环与智能体化数据引擎

这一脉络强调数据生成不是一次性采集，而是与策略学习协同演化的闭环。DexFlyWheel 通过模仿学习与残差强化学习的迭代循环产生数据飞轮；CoDA 让仿真数据引擎与策略通过共享记忆协同演化，针对策略失败生成训练环境；SkillWeaver 将闭环神经交互技能暴露给视觉语言模型智能体，以验证器引导的树搜索自主探索长时程行为。EmbodiedSmith 与 RADAR 进一步将场景、任务生成与环境重置自动化，形成递归自我改进或全自主采集流水线。其适用边界在于验证器与奖励设计的可靠性，以及闭环迭代的计算成本。

**相关论文：**

- [DexFlyWheel: A Scalable and Self-improving Data Generation Framework for Dexterous Manipulation](/conference/neurips-2025/openreview-neurips-2025-a49f7eam6l-dexflywheel-a-scalable-and-self-improving-data-generation-framework-for-dexterous-manipulation)（`NeurIPS25` · 9.0分） — DexFlyWheel：一种面向灵巧操作的可扩展自改进数据生成框架
- [CoDA: Co-Evolution of Data Engines and Action Policies](/20251126-20261125-starter-robot-data-a146a8/2610.22362v1-coda-co-evolution-of-data-engines-and-action-policies)（`Arxiv2610` · 9.0分） — CoDA：数据引擎与动作策略的协同演化
- [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.36171v1-skillweaver-agentic-exploration-over-neural-interaction-skills-for-scalable-robot-data-generation)（`Arxiv2609` · 10.0分） — SkillWeaver：面向可扩展机器人数据生成的神经交互技能智能体探索
- [EmbodiedSmith: Scaling Embodied Data through Recursive Self-Improvement Flywheel in Simulation](/20251128-20261127-starter-robot-data-a146a8/2610.07969v1-embodiedsmith-scaling-embodied-data-through-recursive-self-improvement-flywheel-in-simulation)（`Arxiv2610` · 9.0分） — EmbodiedSmith：在仿真中通过递归自我改进飞轮扩展具身数据
- [RADAR: Closed-Loop Robotic Data Generation via Semantic Planning and Autonomous Causal Environment Reset](/20251126-20261125-starter-robot-data-a146a8/2603.11811v2-radar-closed-loop-robotic-data-generation-via-semantic-planning-and-autonomous-causal-environment-reset)（`Arxiv2603` · 10.0分） — RADAR：通过语义规划与自主因果环境重置的闭环机器人数据生成

## 5. 数据构成、缩放规律与评测基准

数据生成不仅是数量问题，更涉及多样性维度与质量筛选。What Matters in Learning from Large-Scale Datasets 通过程序化生成控制数据构成，揭示相机位姿与空间布局对采集和检索的关键作用；Data Scaling Laws 发现环境与物体多样性比演示数量更重要，泛化呈幂律关系。AXIS 以社区驱动方式构建可增长数据集与统一评测协议，FineART 提供密集子任务标注支撑长时程双臂学习。Data Pyramid 综述则将真实数据、仿真数据、人类视频等组织为五层金字塔，围绕可扩展性与机器人对齐的张力分析数据配方。这些工作为生成数据的组合与评估提供了方法论基础。

**相关论文：**

- [What Matters in Learning from Large-Scale Datasets for Robot Manipulation](/conference/iclr-2025/openreview-iclr-2025-lqhorprlim-what-matters-in-learning-from-large-scale-datasets-for-robot-manipulation)（`ICLR25` · 9.0分） — 机器人操作中大规模数据集学习的关键因素
- [Data Scaling Laws in Imitation Learning for Robotic Manipulation](/conference/iclr-2025/openreview-iclr-2025-pislzg7ktl-data-scaling-laws-in-imitation-learning-for-robotic-manipulation)（`ICLR25` · 8.0分） — 机器人操作模仿学习中的数据缩放定律
- [AXIS: A Growable Community-Driven Data Engine for Scalable Robot Manipulation](/20251128-20261127-starter-robot-data-a146a8/2607.21588v1-axis-a-growable-community-driven-data-engine-for-scalable-robot-manipulation)（`Arxiv2607` · 10.0分） — AXIS：一个可增长的社区驱动数据引擎，用于可扩展的机器人操作
- [FineART: Fine-Grained Annotated Robotic Trajectory Dataset and Vision-Language-Action Model for Bimanual Manipulation](/20251128-20261127-starter-robot-data-a146a8/2609.36416v2-fineart-fine-grained-annotated-robotic-trajectory-dataset-and-vision-language-action-model-for-bimanual-manipulation)（`Arxiv2609` · 9.0分） — FineART：面向双臂操作的细粒度标注机器人轨迹数据集与视觉-语言-动作模型
- [Data Pyramid for Embodied Manipulation: A Survey](/20251128-20261127-starter-robot-data-a146a8/2607.24744v2-data-pyramid-for-embodied-manipulation-a-survey)（`Arxiv2607` · 9.0分） — 面向具身操作的数据金字塔：综述

## 6. 面向灵巧操作与可变形物体的专门化生成

通用数据管线在刚体抓放上已较成熟，但灵巧手与可变形物体对物理保真和接触建模提出更高要求。HumanoidGen 用大语言模型推理生成双臂灵巧操作的空间约束与示范；PhyVisGen 基于增量势接触实现软夹爪高保真接触仿真；SoftMimicGen 将合成数据范式扩展到绳索、织物等可变形物体；DexAgent 从单段人类视频经仿真重建与轨迹优化生成灵巧操作数据。ShapeGen 则面向类别级操作，通过形状变形生成保持功能接口的多样化数据。该方向的瓶颈在于接触物理的准确建模与灵巧动作空间的探索效率。

**相关论文：**

- [HumanoidGen: Data Generation for Bimanual Dexterous Manipulation via LLM Reasoning](/conference/neurips-2025/openreview-neurips-2025-mk9ykil8ep-humanoidgen-data-generation-for-bimanual-dexterous-manipulation-via-llm-reasoning)（`NeurIPS25` · 10.0分） — HumanoidGen：基于LLM推理的双臂灵巧操作数据生成
- [PhyVisGen: Physically and Visually High-Fidelity Robotic Manipulation Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.25653v1-phyvisgen-physically-and-visually-high-fidelity-robotic-manipulation-data-generation)（`Arxiv2609` · 10.0分） — PhyVisGen：物理与视觉高保真机器人操作数据生成
- [SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation](/20251126-20261125-starter-robot-data-a146a8/2603.25725v1-softmimicgen-a-data-generation-system-for-scalable-robot-learning-in-deformable-object-manipulation)（`Arxiv2603` · 10.0分） — SoftMimicGen：面向可变形物体操作中可扩展机器人学习的数据生成系统
- [DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library](/20251128-20261127-starter-robot-data-a146a8/2609.35318v1-dexagent-an-agentic-human2sim2robot-framework-for-dexterous-manipulation-with-self-evolving-tool-library)（`Arxiv2609` · 9.0分） — DexAgent：一种用于灵巧操作的智能体化 Human2Sim2Robot 框架，具备自演化工具库
- [ShapeGen: Robotic Data Generation for Category-Level Manipulation](/20251126-20261125-starter-robot-data-a146a8/2604.15569v1-shapegen-robotic-data-generation-for-category-level-manipulation)（`Arxiv2604` · 9.0分） — ShapeGen：面向类别级操作任务的机器人数据生成

## 建议阅读路线

按「入门 → 进阶 → 专题」由浅入深编排，点击标题可直接进入站内精读/速读页。

### 第一阶段 · 入门必读

1. [Data Pyramid for Embodied Manipulation: A Survey](/20251128-20261127-starter-robot-data-a146a8/2607.24744v2-data-pyramid-for-embodied-manipulation-a-survey)（面向具身操作的数据金字塔：综述）
   - **推荐理由**：综述性文献，先建立具身数据生态的整体框架，理解真实数据、仿真数据、人类视频等来源的互补关系与核心挑战。
   - **信息与链接**：`Arxiv2607` · 2026-07-27 · 评分 9.0 · [原文](https://arxiv.org/pdf/2607.24744v1) / [PDF](https://arxiv.org/pdf/2607.24744v2)

2. [What Matters in Learning from Large-Scale Datasets for Robot Manipulation](/conference/iclr-2025/openreview-iclr-2025-lqhorprlim-what-matters-in-learning-from-large-scale-datasets-for-robot-manipulation)（机器人操作中大规模数据集学习的关键因素）
   - **推荐理由**：系统研究数据构成对策略学习的影响，帮助理解采集时应强调哪些多样性维度，为后续生成方法提供评价视角。
   - **信息与链接**：`ICLR25` · 2025 · 评分 9.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/16466b6c95c5924784486ac5a3feeb65-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=LqhorpRLIm)

3. [Data Scaling Laws in Imitation Learning for Robotic Manipulation](/conference/iclr-2025/openreview-iclr-2025-pislzg7ktl-data-scaling-laws-in-imitation-learning-for-robotic-manipulation)（机器人操作模仿学习中的数据缩放定律）
   - **推荐理由**：给出数据规模与泛化能力的幂律关系，建立“多样性优于数量”的直觉，是理解数据缩放论证的基础。
   - **信息与链接**：`ICLR25` · 2025 · 评分 8.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/88b7b2c896506daabc8d3fd587055167-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=pISLZG7ktL)

### 第二阶段 · 进阶精读

4. [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展）
   - **推荐理由**：仿真数据引擎的代表工作，展示自动化域随机化与 Sim2Real 数据扩展的完整思路，适合作为仿真路线的起点。
   - **信息与链接**：`ICML25` · 2025-10-06 · 评分 9.0 · [官方论文集](https://proceedings.mlr.press/v267/liu25k.html) / [原文](https://openreview.net/forum?id=AVVXX0erKT)

5. [RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins](/conference/cvpr-2025/cvpr-2025-mu-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins-cvpr-2025-paper-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins)（RoboTwin：基于生成式数字孪生的双臂机器人基准）
   - **推荐理由**：结合三维生成模型与大语言模型构建数字孪生与专家数据，理解生成式场景构建与任务代码生成的结合方式。
   - **信息与链接**：`CVPR25` · 2025 · 评分 10.0 · [原文](https://openaccess.thecvf.com/content/CVPR2025/html/Mu_RoboTwin_Dual-Arm_Robot_Benchmark_with_Generative_Digital_Twins_CVPR_2025_paper.html)

6. [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2610.20336v1-autorsr-automated-real-to-sim-to-real-data-generation-for-scalable-robot-learning)（AutoRSR：面向可扩展机器人学习的自动化真实-仿真-真实数据生成）
   - **推荐理由**：高度自动化的真实到仿真再回真实框架，展示如何以最少人工将真实工作空间转为可扩展数据，衔接仿真与真实。
   - **信息与链接**：`Arxiv2610` · 2026-10-14 · 评分 10.0 · [原文](https://arxiv.org/pdf/2610.20336v1)

7. [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](/20251128-20261127-starter-robot-data-a146a8/2610.09254v1-roborender-robot-oriented-video-generation-for-visual-sim-to-real-transfer)（RoboRender：面向机器人的视频生成用于视觉仿真到现实迁移）
   - **推荐理由**：视频生成用于视觉 Sim2Real 的典型方案，理解以仿真几何为条件合成真实观测、保留动作标签的思路。
   - **信息与链接**：`Arxiv2610` · 2026-10-07 · 评分 9.0 · [原文](https://arxiv.org/pdf/2610.09254v1)

8. [CRAFT: Video Diffusion for Bimanual Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2604.03552v1-craft-video-diffusion-for-bimanual-robot-data-generation)（CRAFT：面向双臂机器人数据生成的视频扩散）
   - **推荐理由**：双臂视频扩散数据生成的代表，展示结构引导与统一增广管线，可与 RoboRender 对比生成条件与适用任务。
   - **信息与链接**：`Arxiv2604` · 2026-04-04 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.03552v1)

9. [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（Ego2Robot：从第一人称人类数据可扩展地合成机器人数据）
   - **推荐理由**：大规模人类视频转机器人数据的代表性管线，理解动作重定向、视觉合成与质量筛选的完整流程及其预训练价值。
   - **信息与链接**：`Arxiv2608` · 2026-08-03 · 评分 10.0 · [原文](https://arxiv.org/pdf/2608.02580v1)

10. [DexFlyWheel: A Scalable and Self-improving Data Generation Framework for Dexterous Manipulation](/conference/neurips-2025/openreview-neurips-2025-a49f7eam6l-dexflywheel-a-scalable-and-self-improving-data-generation-framework-for-dexterous-manipulation)（DexFlyWheel：一种面向灵巧操作的可扩展自改进数据生成框架）
   - **推荐理由**：自改进数据飞轮的清晰范例，理解模仿学习与残差强化学习闭环如何迭代扩充数据并提升泛化。
   - **信息与链接**：`NeurIPS25` · 2025 · 评分 9.0 · [官方论文集](https://papers.neurips.cc/paper_files/paper/2025/hash/066c5542795287822f4f076cf330e5a2-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=a49F7EAm6l)

### 第三阶段 · 专题拓展

11. [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.36171v1-skillweaver-agentic-exploration-over-neural-interaction-skills-for-scalable-robot-data-generation)（SkillWeaver：面向可扩展机器人数据生成的神经交互技能智能体探索）
   - **推荐理由**：智能体化探索生成数据的代表，理解如何将闭环技能与视觉语言模型推理结合，自主发现长时程行为。
   - **信息与链接**：`Arxiv2609` · 2026-09-28 · 评分 10.0 · [原文](https://arxiv.org/pdf/2609.36171v1)

12. [CoDA: Co-Evolution of Data Engines and Action Policies](/20251126-20261125-starter-robot-data-a146a8/2610.22362v1-coda-co-evolution-of-data-engines-and-action-policies)（CoDA：数据引擎与动作策略的协同演化）
   - **推荐理由**：数据引擎与策略协同演化的专题工作，深入理解如何针对策略失败生成训练环境与稠密监督。
   - **信息与链接**：`Arxiv2610` · 2026-10-15 · 评分 9.0 · [原文](https://arxiv.org/pdf/2610.22362v1)

13. [PhyVisGen: Physically and Visually High-Fidelity Robotic Manipulation Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.25653v1-phyvisgen-physically-and-visually-high-fidelity-robotic-manipulation-data-generation)（PhyVisGen：物理与视觉高保真机器人操作数据生成）
   - **推荐理由**：面向软体夹爪的物理与视觉高保真生成，专题理解接触建模对可变形与软接触任务数据可用性的影响。
   - **信息与链接**：`Arxiv2609` · 2026-09-22 · 评分 10.0 · [原文](https://arxiv.org/pdf/2609.25653v1)

14. [SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation](/20251126-20261125-starter-robot-data-a146a8/2603.25725v1-softmimicgen-a-data-generation-system-for-scalable-robot-learning-in-deformable-object-manipulation)（SoftMimicGen：面向可变形物体操作中可扩展机器人学习的数据生成系统）
   - **推荐理由**：将合成数据范式扩展到可变形物体操作，对比刚体管线理解可变形物体仿真的额外挑战与系统设计。
   - **信息与链接**：`Arxiv2603` · 2026-03-26 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2603.25725v1)

15. [RoboCurate: Harnessing Diversity with Action-Verified Neural Trajectory for Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2602.18742v1-robocurate-harnessing-diversity-with-action-verified-neural-trajectory-for-robot-learning)（RoboCurate：利用动作验证的神经轨迹驾驭多样性以推动机器人学习）
   - **推荐理由**：专题讨论生成数据的动作级质量验证，通过仿真回放筛选轨迹，为使用生成数据提供质量保障思路。
   - **信息与链接**：`Arxiv2602` · 2026-02-21 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2602.18742v1)

---

## 完整论文目录

> 缺失会议库存：eccv 2025、emnlp 2026

### 精读区（50 篇）

1. [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（`ICML25` · 9.0分）
   - DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展
   - 面向可部署机器人操作策略的自动化仿真技能数据扩展
2. [HumanoidGen: Data Generation for Bimanual Dexterous Manipulation via LLM Reasoning](/conference/neurips-2025/openreview-neurips-2025-mk9ykil8ep-humanoidgen-data-generation-for-bimanual-dexterous-manipulation-via-llm-reasoning)（`NeurIPS25` · 10.0分）
   - HumanoidGen：基于LLM推理的双臂灵巧操作数据生成
   - 面向双臂灵巧操作数据的自动化任务创建与演示采集
3. [RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins](/conference/cvpr-2025/cvpr-2025-mu-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins-cvpr-2025-paper-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins)（`CVPR25` · 10.0分）
   - RoboTwin：基于生成式数字孪生的双臂机器人基准
   - 生成式数字孪生生成多样专家数据集与真实对齐评测基准
4. [What Matters in Learning from Large-Scale Datasets for Robot Manipulation](/conference/iclr-2025/openreview-iclr-2025-lqhorprlim-what-matters-in-learning-from-large-scale-datasets-for-robot-manipulation)（`ICLR25` · 9.0分）
   - 机器人操作中大规模数据集学习的关键因素
   - 构建大规模机器人数据集并研究组成的数据生成框架
5. [DexFlyWheel: A Scalable and Self-improving Data Generation Framework for Dexterous Manipulation](/conference/neurips-2025/openreview-neurips-2025-a49f7eam6l-dexflywheel-a-scalable-and-self-improving-data-generation-framework-for-dexterous-manipulation)（`NeurIPS25` · 9.0分）
   - DexFlyWheel：一种面向灵巧操作的可扩展自改进数据生成框架
   - 面向灵巧操作的可扩展自改进数据生成框架
6. [DynScene: Scalable Generation of Dynamic Robotic Manipulation Scenes for Embodied AI](/conference/cvpr-2025/cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-ai)（`CVPR25` · 9.0分）
   - DynScene：面向具身智能的可扩展动态机器人操作场景生成
   - 基于扩散生成动态操作场景与动作轨迹的机器人数据
7. [MobileH2R: Learning Generalizable Human to Mobile Robot Handover Exclusively from Scalable and Diverse Synthetic Data](/conference/cvpr-2025/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-scalable-and-diverse-synthetic-data)（`CVPR25` · 9.0分）
   - MobileH2R：仅利用可扩展且多样化的合成数据学习可泛化的人到移动机器人交接
   - 可扩展生成多样化合成人体运动与示教数据用于机器人学习
8. [DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering](/20251128-20261127-starter-robot-data-a146a8/2611.34671v1-demofoundry-toward-scalable-photorealistic-robot-data-with-coding-agents-and-generative-rendering)（`Arxiv2611` · 10.0分）
   - DemoFoundry：借助编码智能体与生成式渲染实现可扩展的照片级逼真机器人数据
   - 结合编程智能体与生成式渲染自动合成照片级机器人演示
9. [FailureGen: Scalable Robot Failure Data Generation with World Models](/20251126-20261125-starter-robot-data-a146a8/2611.22367v1-failuregen-scalable-robot-failure-data-generation-with-world-models)（`Arxiv2611` · 9.0分）
   - FailureGen：基于世界模型的可扩展机器人故障数据生成
   - 用世界模型可扩展生成机器人失败数据
10. [Learning Robot Behavior Priors from Non-Robotic Synthetic Data](/20251126-20261125-starter-robot-data-a146a8/2610.31275v1-learning-robot-behavior-priors-from-non-robotic-synthetic-data)（`Arxiv2610` · 9.0分）
   - 从非机器人合成数据中学习机器人行为先验
   - 提出从非机器人系统生成合成数据的流程，用于预训练机器人动作预测。
11. [CoDA: Co-Evolution of Data Engines and Action Policies](/20251126-20261125-starter-robot-data-a146a8/2610.22362v1-coda-co-evolution-of-data-engines-and-action-policies)（`Arxiv2610` · 9.0分）
   - CoDA：数据引擎与动作策略的协同演化
   - 仿真数据引擎与策略协同演化，生成有针对性的训练环境与监督
12. [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2610.20336v1-autorsr-automated-real-to-sim-to-real-data-generation-for-scalable-robot-learning)（`Arxiv2610` · 10.0分）
   - AutoRSR：面向可扩展机器人学习的自动化真实-仿真-真实数据生成
   - 自动化真实-仿真-真实数据生成以构建可扩展操作数据集
13. [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](/20251128-20261127-starter-robot-data-a146a8/2610.09254v1-roborender-robot-oriented-video-generation-for-visual-sim-to-real-transfer)（`Arxiv2610` · 9.0分）
   - RoboRender：面向机器人的视频生成用于视觉仿真到现实迁移
   - 将仿真轨迹转换为照片级真实RGB视频以支持策略学习和视觉仿真到现实迁移
14. [EmbodiedSmith: Scaling Embodied Data through Recursive Self-Improvement Flywheel in Simulation](/20251128-20261127-starter-robot-data-a146a8/2610.07969v1-embodiedsmith-scaling-embodied-data-through-recursive-self-improvement-flywheel-in-simulation)（`Arxiv2610` · 9.0分）
   - EmbodiedSmith：在仿真中通过递归自我改进飞轮扩展具身数据
   - 通过递归自我改进在仿真中可扩展地生成具身数据
15. [FineART: Fine-Grained Annotated Robotic Trajectory Dataset and Vision-Language-Action Model for Bimanual Manipulation](/20251128-20261127-starter-robot-data-a146a8/2609.36416v2-fineart-fine-grained-annotated-robotic-trajectory-dataset-and-vision-language-action-model-for-bimanual-manipulation)（`Arxiv2609` · 9.0分）
   - FineART：面向双臂操作的细粒度标注机器人轨迹数据集与视觉-语言-动作模型
   - 面向机器人学习的密集子任务标注双臂操作数据集构建
16. [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.36171v1-skillweaver-agentic-exploration-over-neural-interaction-skills-for-scalable-robot-data-generation)（`Arxiv2609` · 10.0分）
   - SkillWeaver：面向可扩展机器人数据生成的神经交互技能智能体探索
   - 智能体框架在仿真中自主生成可扩展的机器人经验数据
17. [DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library](/20251128-20261127-starter-robot-data-a146a8/2609.35318v1-dexagent-an-agentic-human2sim2robot-framework-for-dexterous-manipulation-with-self-evolving-tool-library)（`Arxiv2609` · 9.0分）
   - DexAgent：一种用于灵巧操作的智能体化 Human2Sim2Robot 框架，具备自演化工具库
   - 将单段人类视频转换为物理可行的机器人轨迹与数据
18. [PhyVisGen: Physically and Visually High-Fidelity Robotic Manipulation Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.25653v1-phyvisgen-physically-and-visually-high-fidelity-robotic-manipulation-data-generation)（`Arxiv2609` · 10.0分）
   - PhyVisGen：物理与视觉高保真机器人操作数据生成
   - 物理与视觉高保真的可扩展机器人操作数据生成
19. [ARSTAG: An Agentic Real2Sim2Real System for Task-Specific Robot Data Generation](/20251128-20261127-starter-robot-data-a146a8/2609.24563v1-arstag-an-agentic-real2sim2real-system-for-task-specific-robot-data-generation)（`Arxiv2609` · 10.0分）
   - ARSTAG：一种面向任务特定机器人数据生成的智能体式Real2Sim2Real系统
   - 智能体式真实到仿真到真实系统，将图像与指令转为机器人策略学习数据
20. [WorldContact: A Contact-Centric World Model for Scalable Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2609.19600v1-worldcontact-a-contact-centric-world-model-for-scalable-robot-learning)（`Arxiv2609` · 9.0分）
   - WorldContact：一种面向可扩展机器人学习的以接触为中心的世界模型
   - 以接触为中心的世界模型由少量高质量轨迹生成额外训练数据
21. [Function-Preserving Data Generation for Zero-Shot Real-to-Sim-to-Real Manipulation](/20251128-20261127-starter-robot-data-a146a8/2609.18293v1-function-preserving-data-generation-for-zero-shot-real-to-sim-to-real-manipulation)（`Arxiv2609` · 9.0分）
   - 保持功能的数据生成用于零样本真实到仿真到真实机器人操作
   - 通过功能保持的真实-仿真-真实数据增广生成操作合成演示
22. [The Robot Data Factory](/20251128-20261127-starter-robot-data-a146a8/2609.16705v1-the-robot-data-factory)（`Arxiv2609` · 9.0分）
   - 机器人数据工厂
   - 以任务驱动的基础设施持续生成、校验与复用机器人经验数据
23. [RoboTok: An Internet-Scale Data Engine for Human Demonstration Retrieval and Dexterous Manipulation Learning](/20251128-20261127-starter-robot-data-a146a8/2609.03199v1-robotok-an-internet-scale-data-engine-for-human-demonstration-retrieval-and-dexterous-manipulation-learning)（`Arxiv2609` · 9.0分）
   - RoboTok：面向人类示范检索与灵巧操作学习的互联网规模数据引擎
   - 从网络视频检索人类演示用于机器人策略训练的互联网级数据引擎
24. [RoboEdit: Turning Human Manipulation Videos into Scalable Robot Experience](/20251128-20261127-starter-robot-data-a146a8/2608.18948v2-roboedit-turning-human-manipulation-videos-into-scalable-robot-experience)（`Arxiv2608` · 9.0分）
   - RoboEdit：将人类操作视频转化为可扩展的机器人经验
   - 将人类操作视频转化为可扩展的跨本体机器人训练数据
25. [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（`Arxiv2608` · 10.0分）
   - Ego2Robot：从第一人称人类数据可扩展地合成机器人数据
   - 将第一人称人类视频转化为机器人训练数据的可扩展流水线
26. [Data Pyramid for Embodied Manipulation: A Survey](/20251128-20261127-starter-robot-data-a146a8/2607.24744v2-data-pyramid-for-embodied-manipulation-a-survey)（`Arxiv2607` · 9.0分）
   - 面向具身操作的数据金字塔：综述
   - 系统梳理机器人学习的数据来源与数据构建
27. [AXIS: A Growable Community-Driven Data Engine for Scalable Robot Manipulation](/20251128-20261127-starter-robot-data-a146a8/2607.21588v1-axis-a-growable-community-driven-data-engine-for-scalable-robot-manipulation)（`Arxiv2607` · 10.0分）
   - AXIS：一个可增长的社区驱动数据引擎，用于可扩展的机器人操作
   - 社区驱动数据引擎实现可扩展采集、验证与增强
28. [RynnWorld-Teleop: An Action-Conditioned World Model for Digital Teleoperation](/20251128-20261127-starter-robot-data-a146a8/2607.06558v2-rynnworld-teleop-an-action-conditioned-world-model-for-digital-teleoperation)（`Arxiv2607` · 9.0分）
   - RynnWorld-Teleop：一种面向数字遥操作的动作条件世界模型
   - 基于世界模型的数字遥操作合成用于模仿学习的状态-动作轨迹
29. [PRISM: Personalized Robotic Dataset Generation via Image-based Scene and Motion Synthesis](/20251128-20261127-starter-robot-data-a146a8/2607.04880v1-prism-personalized-robotic-dataset-generation-via-image-based-scene-and-motion-synthesis)（`Arxiv2607` · 10.0分）
   - PRISM：基于图像场景与运动合成的个性化机器人数据集生成
   - 由单图与指令端到端生成个性化机器人数据集
30. [Scalable Multi-Task Data Generation via Reinforcement Learning for Language-Conditioned Bimanual Dexterous Manipulation](/20251128-20261127-starter-robot-data-a146a8/2606.22471v2-scalable-multi-task-data-generation-via-reinforcement-learning-for-language-conditioned-bimanual-dexterous-manipulation)（`Arxiv2606` · 9.0分）
   - 基于强化学习的可扩展多任务数据生成：面向语言条件双臂灵巧操作
   - 基于强化学习的可扩展多任务合成数据生成用于双臂灵巧操作
31. [JoyAI-Sim: A Simulation-Enabled Interconversion Toolchain for the Embodied Data Pyramid](/20251128-20261127-starter-robot-data-a146a8/2606.16776v3-joyai-sim-a-simulation-enabled-interconversion-toolchain-for-the-embodied-data-pyramid)（`Arxiv2606` · 9.0分）
   - JoyAI-Sim：面向具身数据金字塔的仿真赋能互转换工具链
   - 仿真使能的工具链，同时支持机器人可用数据生成与对齐评测
32. [RoboDream: Compositional World Models for Scalable Robot Data Synthesis](/20251126-20261125-starter-robot-data-a146a8/2606.02577v1-robodream-compositional-world-models-for-scalable-robot-data-synthesis)（`Arxiv2606` · 10.0分）
   - RoboDream：面向可扩展机器人数据合成的组合式世界模型
   - 以具身为本的可组合世界模型合成照片级演示以实现数据规模化
33. [From Seeing to Simulating: Generative High-Fidelity Simulation with Digital Cousins for Generalizable Robot Learning and Evaluation](/20251128-20261127-starter-robot-data-a146a8/2604.15805v1-from-seeing-to-simulating-generative-high-fidelity-simulation-with-digital-cousins-for-generalizable-robot-learning-and-evaluation)（`Arxiv2604` · 9.0分）
   - 从观察到仿真：基于数字表亲的生成式高保真仿真用于可泛化机器人学习与评估
   - 生成式真实到仿真框架合成表亲场景用于机器人学习与评估
34. [ShapeGen: Robotic Data Generation for Category-Level Manipulation](/20251126-20261125-starter-robot-data-a146a8/2604.15569v1-shapegen-robotic-data-generation-for-category-level-manipulation)（`Arxiv2604` · 9.0分）
   - ShapeGen：面向类别级操作任务的机器人数据生成
   - 生成形状多样化操作数据的生成方法
35. [ComSim: Building Scalable Real-World Robot Data Generation via Compositional Simulation](/20251128-20261127-starter-robot-data-a146a8/2604.11386v1-comsim-building-scalable-real-world-robot-data-generation-via-compositional-simulation)（`Arxiv2604` · 10.0分）
   - ComSim：通过组合式仿真构建可扩展的真实世界机器人数据生成
   - 组合仿真流水线生成真实一致的机器人动作-视频数据
36. [CLAW: Composable Language-Annotated Whole-body Motion Generation](/20251128-20261127-starter-robot-data-a146a8/2604.11251v3-claw-composable-language-annotated-whole-body-motion-generation)（`Arxiv2604` · 9.0分）
   - CLAW：可组合的语言标注全身运动生成
   - 为人形机器人可扩展生成带语言标注的全身运动数据
37. [CRAFT: Video Diffusion for Bimanual Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2604.03552v1-craft-video-diffusion-for-bimanual-robot-data-generation)（`Arxiv2604` · 10.0分）
   - CRAFT：面向双臂机器人数据生成的视频扩散
   - 面向可扩展双臂机器人演示与动作标签生成的视频扩散框架
38. [SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation](/20251126-20261125-starter-robot-data-a146a8/2603.25725v1-softmimicgen-a-data-generation-system-for-scalable-robot-learning-in-deformable-object-manipulation)（`Arxiv2603` · 10.0分）
   - SoftMimicGen：面向可变形物体操作中可扩展机器人学习的数据生成系统
   - 面向可变形物体操作的数据生成系统，可扩展机器人学习数据。
39. [RADAR: Closed-Loop Robotic Data Generation via Semantic Planning and Autonomous Causal Environment Reset](/20251126-20261125-starter-robot-data-a146a8/2603.11811v2-radar-closed-loop-robotic-data-generation-via-semantic-planning-and-autonomous-causal-environment-reset)（`Arxiv2603` · 10.0分）
   - RADAR：通过语义规划与自主因果环境重置的闭环机器人数据生成
   - 全自主闭环机器人数据生成引擎，去除人工干预
40. [RoboCurate: Harnessing Diversity with Action-Verified Neural Trajectory for Robot Learning](/20251128-20261127-starter-robot-data-a146a8/2602.18742v1-robocurate-harnessing-diversity-with-action-verified-neural-trajectory-for-robot-learning)（`Arxiv2602` · 9.0分）
   - RoboCurate：利用动作验证的神经轨迹驾驭多样性以推动机器人学习
   - 面向机器人学习的动作验证式合成轨迹生成与筛选
41. [RoboPaint: From Human Demonstration to Any Robot and Any View](/20251128-20261127-starter-robot-data-a146a8/2602.05325v2-robopaint-from-human-demonstration-to-any-robot-and-any-view)（`Arxiv2602` · 9.0分）
   - RoboPaint：从人类演示到任意机器人与任意视角
   - Real-Sim-Real 数据采集与编辑流水线将人类示教转为机器人训练数据
42. [Iterative Compositional Data Generation for Robot Control](/20251126-20261125-starter-robot-data-a146a8/2512.10891v5-iterative-compositional-data-generation-for-robot-control)（`Arxiv2512` · 9.0分）
   - 用于机器人控制的迭代式组合数据生成
   - 合成组合式状态转移数据以替代昂贵的示范采集并学习控制策略
43. [IGen: Scalable Data Generation for Robot Learning from Open-World Images](/20251128-20261127-starter-robot-data-a146a8/2512.01773v2-igen-scalable-data-generation-for-robot-learning-from-open-world-images)（`Arxiv2512` · 9.0分）
   - IGen：从开放世界图像中可扩展地为机器人学习生成数据
   - 从开放世界图像可扩展生成机器人学习数据
44. [Data Augmentation for Instruction Following Policies via Trajectory Segmentation](/conference/aaai-2025/aaai-2025-33892-data-augmentation-for-instruction-following-policies-via-trajectory-segmentation)（`AAAI25` · 8.0分）
   - 基于轨迹分割的指令遵循策略数据增强
   - 通过轨迹分割增强指令跟随策略的数据
45. [LLaRA: Supercharging Robot Learning Data for Vision-Language Policy](/conference/iclr-2025/openreview-iclr-2025-ivxxgzlxh6-llara-supercharging-robot-learning-data-for-vision-language-policy)（`ICLR25` · 8.0分）
   - LLaRA：为视觉-语言策略大幅增强机器人学习数据
   - 从行为克隆数据集自动生成机器人指令微调数据
46. [GraphMimic: Graph-to-Graphs Generative Modeling from Videos for Policy Learning](/conference/cvpr-2025/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning)（`CVPR25` · 8.0分）
   - GraphMimic：用于策略学习的视频图到图生成建模
   - 从视频进行图生成建模以为策略学习构造训练信号
47. [Data Scaling Laws in Imitation Learning for Robotic Manipulation](/conference/iclr-2025/openreview-iclr-2025-pislzg7ktl-data-scaling-laws-in-imitation-learning-for-robotic-manipulation)（`ICLR25` · 8.0分）
   - 机器人操作模仿学习中的数据缩放定律
   - 跨环境与物体的规模化操作数据采集与数据缩放规律实证研究
48. [Two by Two: Learning Multi-Task Pairwise Objects Assembly for Generalizable Robot Manipulation](/conference/cvpr-2025/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-robot-manipulation)（`CVPR25` · 8.0分）
   - Two by Two：学习多任务成对物体装配以实现可泛化的机器人操作
   - 面向日常成对物体装配的大规模标注数据集
49. [EnerVerse: Envisioning Embodied Future Space for Robotics Manipulation](/conference/neurips-2025/openreview-neurips-2025-igtjrqfght-enerverse-envisioning-embodied-future-space-for-robotics-manipulation)（`NeurIPS25` · 8.0分）
   - EnerVerse：为机器人操作构想具身未来空间
   - 生成式数据引擎构建具身数据的自我强化循环
50. [Generalizable Domain Adaptation for Sim-and-Real Policy Co-Training](/conference/neurips-2025/openreview-neurips-2025-ufkaxyjt1f-generalizable-domain-adaptation-for-sim-and-real-policy-co-training)（`NeurIPS25` · 8.0分）
   - 面向仿真与真实策略协同训练的可泛化域适应
   - 利用自动仿真演示生成的仿真-真实联合训练
