# robot-data · 入门导读

<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251126-20261125-starter-robot-data-a146a8/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251126-20261125-starter-robot-data-a146a8/papers.md" download data-no-router>下载 Markdown 清单</a></div>

- **研究方向**：查找机器人数据生成及机器人能力获取相关论文 保留原需求全部核心边界；本次聚焦已有关键词：robot data generation 该关键词原语义：papers on generating robot data for learning and evaluation
- **本次细化**：本次仅聚焦原有关键词「robot data generation」，不扩展原范围。
- **覆盖范围**：arXiv 2025-11-26 ~ 2026-11-25；顶会近 24 个月（2024-11-26 ~ 2026-11-25）
- **精选论文**：共 50 篇（精读 50 篇 · 速读 0 篇）

> 说明：导读基于窗口内精选论文的标题、摘要与速览整理，不代表完整领域史，关键结论请结合原文核验。

## 方向概览

机器人数据生成旨在以可扩展、低成本方式产出用于策略学习与评测的演示数据，缓解真实遥操作采集昂贵且多样性受限的瓶颈。当前技术脉络主要沿三条路线展开：一是仿真合成与Sim2Real（域随机化、真实到仿真重建、数字孪生），二是生成式模型（视频扩散、世界模型）合成观测与动作，三是利用人类视频或开放世界图像进行跨本体转换与重定向。关键挑战在于生成数据的物理有效性、动作-观测一致性、任务相关多样性以及生成数据对下游策略泛化的真实增益如何度量。

**核心代表论文：**

- [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（`ICML25` · 10.0分） — DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展
- [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2610.20336v1-autorsr-automated-real-to-sim-to-real-data-generation-for-scalable-robot-learning)（`Arxiv2610` · 10.0分） — AutoRSR：用于可扩展机器人学习的自动化真实到仿真再到真实数据生成
- [RoboDream: Compositional World Models for Scalable Robot Data Synthesis](/20251126-20261125-starter-robot-data-a146a8/2606.02577v1-robodream-compositional-world-models-for-scalable-robot-data-synthesis)（`Arxiv2606` · 10.0分） — RoboDream：面向可扩展机器人数据合成的组合式世界模型
- [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（`Arxiv2608` · 9.0分） — Ego2Robot：从第一人称人类数据可扩展地合成机器人数据
- [What Matters in Learning from Large-Scale Datasets for Robot Manipulation](/conference/iclr-2025/openreview-iclr-2025-lqhorprlim-what-matters-in-learning-from-large-scale-datasets-for-robot-manipulation)（`ICLR25` · 9.0分） — 机器人操作中大规模数据集学习的关键因素
- [The Robot Data Factory](/20251126-20261125-starter-robot-data-a146a8/2609.16705v1-the-robot-data-factory)（`Arxiv2609` · 10.0分） — 机器人数据工厂

## 1. 仿真合成与Sim2Real数据扩展

这一路线以仿真器为数据生产核心，通过自动化场景构建、域随机化与真实到仿真重建来缩小视觉与物理差距。DexScale强调自动化的技能仿真与域随机化/自适应，追求零样本Sim2Real泛化；AutoRSR与ARSTAG则把真实工作空间扫描或单张图像转化为可执行仿真环境，显著降低人工标注与标定成本，前者侧重度量对齐与轨迹插值扩展，后者侧重语言智能体驱动的任务一致随机化。RoboTwin以生成式数字孪生和空间关系感知代码生成构建双臂基准，兼顾数据与评测。ReGen从逆向设计角度由行为反推场景，适合可控反事实生成。适用边界在于：当任务依赖精确几何接口或接触物理时，仿真保真度仍是主要制约。

**相关论文：**

- [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（`ICML25` · 10.0分） — DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展
- [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2610.20336v1-autorsr-automated-real-to-sim-to-real-data-generation-for-scalable-robot-learning)（`Arxiv2610` · 10.0分） — AutoRSR：用于可扩展机器人学习的自动化真实到仿真再到真实数据生成
- [ARSTAG: An Agentic Real2Sim2Real System for Task-Specific Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2609.24563v1-arstag-an-agentic-real2sim2real-system-for-task-specific-robot-data-generation)（`Arxiv2609` · 10.0分） — ARSTAG：一个用于生成任务特定机器人数据的智能体式 Real2Sim2Real 系统
- [RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins](/conference/cvpr-2025/cvpr-2025-mu-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins-cvpr-2025-paper-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins)（`CVPR25` · 10.0分） — RoboTwin：基于生成式数字孪生的双臂机器人基准
- [ReGen: Generative Robot Simulation via Inverse Design](/conference/iclr-2025/openreview-iclr-2025-ebcubpzjm1-regen-generative-robot-simulation-via-inverse-design)（`ICLR25` · 8.0分） — ReGen：基于逆向设计的生成式机器人仿真

## 2. 生成式视频与世界模型合成机器人经验

该路线用视频扩散或世界模型直接合成逼真观测，并将仿真轨迹或动作标签对齐到生成视频。RoboRender以深度视频与机器人掩码为条件做视频渲染，保留几何与动作标签；CRAFT用边缘结构线索引导双臂视频生成并支持视角与本体增强；RoboDream以渲染运动为锚点解耦轨迹执行与环境合成，支持轨迹复用与无道具遥操作。EnerVerse与RoboScape则走向世界模型，前者用多视角视频扩散与4D高斯泼溅构建自增强数据回路，后者联合学习物理知识以提升接触丰富场景的物理合理性。核心差异在于对动作一致性的保障方式：条件渲染派依赖仿真标签，世界模型派依赖物理约束学习。

**相关论文：**

- [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](/20251126-20261125-starter-robot-data-a146a8/2610.09254v1-roborender-robot-oriented-video-generation-for-visual-sim-to-real-transfer)（`Arxiv2610` · 9.0分） — RoboRender：面向视觉仿真到现实迁移的机器人视频生成
- [CRAFT: Video Diffusion for Bimanual Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2604.03552v1-craft-video-diffusion-for-bimanual-robot-data-generation)（`Arxiv2604` · 10.0分） — CRAFT：面向双臂机器人数据生成的视频扩散
- [RoboDream: Compositional World Models for Scalable Robot Data Synthesis](/20251126-20261125-starter-robot-data-a146a8/2606.02577v1-robodream-compositional-world-models-for-scalable-robot-data-synthesis)（`Arxiv2606` · 10.0分） — RoboDream：面向可扩展机器人数据合成的组合式世界模型
- [EnerVerse: Envisioning Embodied Future Space for Robotics Manipulation](/conference/neurips-2025/openreview-neurips-2025-igtjrqfght-enerverse-envisioning-embodied-future-space-for-robotics-manipulation)（`NeurIPS25` · 9.0分） — EnerVerse：为机器人操作构想具身未来空间
- [RoboScape: Physics-informed Embodied World Model](/conference/neurips-2025/openreview-neurips-2025-wbzcbbrq3w-roboscape-physics-informed-embodied-world-model)（`NeurIPS25` · 8.0分） — RoboScape：物理信息驱动的具身世界模型

## 3. 人类视频与开放世界图像的跨本体数据转换

利用现有人类操作视频或开放世界图像是降低采集成本的重要途径，关键在于动作重定向与形态鸿沟的弥合。Ego2Robot通过动作重定向与机械臂视觉合成把第一视角视频转为大规模机器人数据，并验证其对VLA预训练的规模收益；RoboEdit以视频编辑方式生成动作一致、含3D手部状态的机器人视频；DexAgent从单段人类视频出发，经属性驱动仿真重建与轨迹优化生成灵巧操作数据。IGen则从无动作的开放世界图像出发，借助VLM推理生成SE(3)末端轨迹与动态观测。Pegasus用任务图-可供性图-规划图的结构化中间表示做知识迁移。适用边界：重定向方法在接触几何与力交互上仍需验证，图像生成方法对复杂长时程任务的可靠性有限。

**相关论文：**

- [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（`Arxiv2608` · 9.0分） — Ego2Robot：从第一人称人类数据可扩展地合成机器人数据
- [RoboEdit: Turning Human Manipulation Videos into Scalable Robot Experience](/20251126-20261125-starter-robot-data-a146a8/2608.18948v2-roboedit-turning-human-manipulation-videos-into-scalable-robot-experience)（`Arxiv2608` · 9.0分） — RoboEdit：将人类操作视频转化为可扩展的机器人经验
- [DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library](/20251126-20261125-starter-robot-data-a146a8/2609.35318v1-dexagent-an-agentic-human2sim2robot-framework-for-dexterous-manipulation-with-self-evolving-tool-library)（`Arxiv2609` · 9.0分） — DexAgent：一种具有自演化工具库的智能体式 Human2Sim2Robot 框架，用于灵巧操作
- [IGen: Scalable Data Generation for Robot Learning from Open-World Images](/20251126-20261125-starter-robot-data-a146a8/2512.01773v2-igen-scalable-data-generation-for-robot-learning-from-open-world-images)（`Arxiv2512` · 10.0分） — IGen：面向机器人学习的开放世界图像可扩展数据生成
- [From Passive Video to Editable Experience: Physically Grounded Experience Synthesis for Embodied Intelligence](/20251126-20261125-starter-robot-data-a146a8/2607.26903v1-from-passive-video-to-editable-experience-physically-grounded-experience-synthesis-for-embodied-intelligence)（`Arxiv2607` · 9.0分） — 从被动视频到可编辑经验：面向具身智能的物理锚定经验合成

## 4. 自改进数据飞轮与智能体驱动生成

该专题关注让数据生成与策略学习形成闭环，从而针对策略失败定向生产有用数据。DexFlyWheel以模仿学习加残差强化学习的迭代循环扩充灵巧操作数据；CoDA让数据引擎与策略通过共享异构记忆协同演化，并用视觉语言评论器把诊断编译为环境生成与训练程序；SkillWeaver让VLM智能体在神经交互技能之上做验证器引导的树搜索，自主发现长时程行为；EmbodiedSmith以递归自我改进统一资产、场景与任务生成。RADAR则用语义规划与自主环境重置实现全自主采集闭环。与静态数据集路线相比，这类方法更强调“生成什么数据对当前策略最有价值”，但依赖可靠的自动成功判定与重置机制。

**相关论文：**

- [DexFlyWheel: A Scalable and Self-improving Data Generation Framework for Dexterous Manipulation](/conference/neurips-2025/openreview-neurips-2025-a49f7eam6l-dexflywheel-a-scalable-and-self-improving-data-generation-framework-for-dexterous-manipulation)（`NeurIPS25` · 10.0分） — DexFlyWheel：一种面向灵巧操作的可扩展自改进数据生成框架
- [CoDA: Co-Evolution of Data Engines and Action Policies](/20251126-20261125-starter-robot-data-a146a8/2610.22362v1-coda-co-evolution-of-data-engines-and-action-policies)（`Arxiv2610` · 9.0分） — CoDA：数据引擎与动作策略的协同演化
- [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2609.36171v1-skillweaver-agentic-exploration-over-neural-interaction-skills-for-scalable-robot-data-generation)（`Arxiv2609` · 9.0分） — SkillWeaver：基于神经交互技能的智能体探索用于可扩展机器人数据生成
- [EmbodiedSmith: Scaling Embodied Data through Recursive Self-Improvement Flywheel in Simulation](/20251126-20261125-starter-robot-data-a146a8/2610.07969v1-embodiedsmith-scaling-embodied-data-through-recursive-self-improvement-flywheel-in-simulation)（`Arxiv2610` · 9.0分） — EmbodiedSmith：通过仿真中的递归自我改进飞轮扩展具身数据
- [RADAR: Closed-Loop Robotic Data Generation via Semantic Planning and Autonomous Causal Environment Reset](/20251126-20261125-starter-robot-data-a146a8/2603.11811v2-radar-closed-loop-robotic-data-generation-via-semantic-planning-and-autonomous-causal-environment-reset)（`Arxiv2603` · 9.0分） — RADAR：通过语义规划与自主因果环境重置的闭环机器人数据生成

## 5. 数据构成、质量验证与评测基准

生成数据的价值最终取决于其构成与质量，而非单纯规模。What Matters系统研究数据多样性维度与检索策略，指出相机位姿与空间布局是关键因素；数据缩放定律工作揭示环境与物体多样性比演示数量更重要，并呈幂律关系。质量侧，RoboCurate通过在仿真中回放预测动作并与生成视频比对来过滤动作不一致样本；FailureGen复用失败轨迹生成带事件标注的失败数据以补足稀有场景。评测侧，RBench为机器人视频生成提供任务正确性与物理合理性的标准化基准，RoboTwin与AXIS则提供真实对齐或社区驱动的评测协议。这一专题为其他路线的生成结果提供了筛选与比较的标尺。

**相关论文：**

- [What Matters in Learning from Large-Scale Datasets for Robot Manipulation](/conference/iclr-2025/openreview-iclr-2025-lqhorprlim-what-matters-in-learning-from-large-scale-datasets-for-robot-manipulation)（`ICLR25` · 9.0分） — 机器人操作中大规模数据集学习的关键因素
- [Data Scaling Laws in Imitation Learning for Robotic Manipulation](/conference/iclr-2025/openreview-iclr-2025-pislzg7ktl-data-scaling-laws-in-imitation-learning-for-robotic-manipulation)（`ICLR25` · 8.0分） — 机器人操作模仿学习中的数据缩放定律
- [RoboCurate: Harnessing Diversity with Action-Verified Neural Trajectory for Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2602.18742v1-robocurate-harnessing-diversity-with-action-verified-neural-trajectory-for-robot-learning)（`Arxiv2602` · 10.0分） — RoboCurate：利用经动作验证的神经轨迹驾驭多样性以促进机器人学习
- [FailureGen: Scalable Robot Failure Data Generation with World Models](/20251126-20261125-starter-robot-data-a146a8/2611.22367v1-failuregen-scalable-robot-failure-data-generation-with-world-models)（`Arxiv2611` · 9.0分） — FailureGen：基于世界模型的可扩展机器人故障数据生成
- [Rethinking Video Generation Model for the Embodied World](/20251126-20261125-starter-robot-data-a146a8/2601.15282v1-rethinking-video-generation-model-for-the-embodied-world)（`Arxiv2601` · 9.0分） — 重新思考面向具身世界的视频生成模型
- [AXIS: A Growable Community-Driven Data Engine for Scalable Robot Manipulation](/20251126-20261125-starter-robot-data-a146a8/2607.21588v1-axis-a-growable-community-driven-data-engine-for-scalable-robot-manipulation)（`Arxiv2607` · 10.0分） — AXIS：一个可增长的社区驱动数据引擎，用于可扩展的机器人操作

## 6. 面向灵巧与可变形物体的专用数据生成

通用管线在刚体抓取放置上较成熟，但灵巧手、双臂协调与可变形物体对数据生成提出更高要求。HumanoidGen用LLM推理生成空间关系约束并配合MCTS增强长时程规划，面向人形双臂灵巧操作；多任务强化学习数据生成以可泛化奖励设计与语言条件标注合成双臂灵巧数据；SoftMimicGen把合成数据范式扩展到绳索、织物等可变形物体并覆盖多种本体。Function-Preserving数据生成则针对接触丰富任务，用约束引导的网格变形保持功能界面，避免形状增强破坏接触几何。这类工作的共同难点是物理有效性与任务成功判定的自动化。

**相关论文：**

- [HumanoidGen: Data Generation for Bimanual Dexterous Manipulation via LLM Reasoning](/conference/neurips-2025/openreview-neurips-2025-mk9ykil8ep-humanoidgen-data-generation-for-bimanual-dexterous-manipulation-via-llm-reasoning)（`NeurIPS25` · 10.0分） — HumanoidGen：基于LLM推理的双臂灵巧操作数据生成
- [Scalable Multi-Task Data Generation via Reinforcement Learning for Language-Conditioned Bimanual Dexterous Manipulation](/20251126-20261125-starter-robot-data-a146a8/2606.22471v2-scalable-multi-task-data-generation-via-reinforcement-learning-for-language-conditioned-bimanual-dexterous-manipulation)（`Arxiv2606` · 10.0分） — 通过强化学习实现面向语言条件双臂灵巧操作的可扩展多任务数据生成
- [SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation](/20251126-20261125-starter-robot-data-a146a8/2603.25725v1-softmimicgen-a-data-generation-system-for-scalable-robot-learning-in-deformable-object-manipulation)（`Arxiv2603` · 10.0分） — SoftMimicGen：面向可变形物体操作中可扩展机器人学习的数据生成系统
- [Function-Preserving Data Generation for Zero-Shot Real-to-Sim-to-Real Manipulation](/20251126-20261125-starter-robot-data-a146a8/2609.18293v1-function-preserving-data-generation-for-zero-shot-real-to-sim-to-real-manipulation)（`Arxiv2609` · 10.0分） — 面向零样本真实-仿真-真实操作的功能保持数据生成
- [ShapeGen: Robotic Data Generation for Category-Level Manipulation](/20251126-20261125-starter-robot-data-a146a8/2604.15569v1-shapegen-robotic-data-generation-for-category-level-manipulation)（`Arxiv2604` · 9.0分） — ShapeGen：面向类别级操作任务的机器人数据生成

## 建议阅读路线

按「入门 → 进阶 → 专题」由浅入深编排，点击标题可直接进入站内精读/速读页。

### 第一阶段 · 入门必读

1. [What Matters in Learning from Large-Scale Datasets for Robot Manipulation](/conference/iclr-2025/openreview-iclr-2025-lqhorprlim-what-matters-in-learning-from-large-scale-datasets-for-robot-manipulation)（机器人操作中大规模数据集学习的关键因素）
   - **推荐理由**：先建立“什么数据值得收集”的判断框架，理解多样性维度与检索策略，为后续所有生成方法提供评价视角。
   - **信息与链接**：`ICLR25` · 2025 · 评分 9.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/16466b6c95c5924784486ac5a3feeb65-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=LqhorpRLIm)

2. [Data Scaling Laws in Imitation Learning for Robotic Manipulation](/conference/iclr-2025/openreview-iclr-2025-pislzg7ktl-data-scaling-laws-in-imitation-learning-for-robotic-manipulation)（机器人操作模仿学习中的数据缩放定律）
   - **推荐理由**：通过数据缩放定律的实证结论认识环境与物体多样性优先于演示数量，形成对数据规模的定量直觉。
   - **信息与链接**：`ICLR25` · 2025 · 评分 8.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/88b7b2c896506daabc8d3fd587055167-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=pISLZG7ktL)

3. [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展）
   - **推荐理由**：作为仿真合成路线的代表，理解自动化技能仿真、域随机化与零样本Sim2Real的基本范式。
   - **信息与链接**：`ICML25` · 2025-10-06 · 评分 10.0 · [官方论文集](https://proceedings.mlr.press/v267/liu25k.html) / [原文](https://openreview.net/forum?id=AVVXX0erKT)

4. [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2610.20336v1-autorsr-automated-real-to-sim-to-real-data-generation-for-scalable-robot-learning)（AutoRSR：用于可扩展机器人学习的自动化真实到仿真再到真实数据生成）
   - **推荐理由**：学习真实到仿真再到真实的自动化重建与轨迹扩展流程，掌握降低人工标定的工程思路。
   - **信息与链接**：`Arxiv2610` · 2026-10-14 · 评分 10.0 · [原文](https://arxiv.org/pdf/2610.20336v1)

### 第二阶段 · 进阶精读

5. [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](/20251126-20261125-starter-robot-data-a146a8/2610.09254v1-roborender-robot-oriented-video-generation-for-visual-sim-to-real-transfer)（RoboRender：面向视觉仿真到现实迁移的机器人视频生成）
   - **推荐理由**：进入生成式视频路线，理解以仿真几何与动作标签为条件做逼真渲染、保留动作一致性的核心机制。
   - **信息与链接**：`Arxiv2610` · 2026-10-07 · 评分 9.0 · [原文](https://arxiv.org/pdf/2610.09254v1)

6. [CRAFT: Video Diffusion for Bimanual Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2604.03552v1-craft-video-diffusion-for-bimanual-robot-data-generation)（CRAFT：面向双臂机器人数据生成的视频扩散）
   - **推荐理由**：对比双臂场景下边缘引导视频扩散与统一增强管线，理解生成式增强如何覆盖视角与本体变化。
   - **信息与链接**：`Arxiv2604` · 2026-04-04 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.03552v1)

7. [RoboDream: Compositional World Models for Scalable Robot Data Synthesis](/20251126-20261125-starter-robot-data-a146a8/2606.02577v1-robodream-compositional-world-models-for-scalable-robot-data-synthesis)（RoboDream：面向可扩展机器人数据合成的组合式世界模型）
   - **推荐理由**：学习以渲染运动为锚点解耦轨迹与环境合成，掌握轨迹复用与无道具遥操作两种数据扩展能力。
   - **信息与链接**：`Arxiv2606` · 2026-06-01 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2606.02577v1)

8. [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（Ego2Robot：从第一人称人类数据可扩展地合成机器人数据）
   - **推荐理由**：转向人类视频转换路线，理解动作重定向、视觉合成与质量筛选构成的大规模预训练数据管线。
   - **信息与链接**：`Arxiv2608` · 2026-08-03 · 评分 9.0 · [原文](https://arxiv.org/pdf/2608.02580v1)

9. [RoboEdit: Turning Human Manipulation Videos into Scalable Robot Experience](/20251126-20261125-starter-robot-data-a146a8/2608.18948v2-roboedit-turning-human-manipulation-videos-into-scalable-robot-experience)（RoboEdit：将人类操作视频转化为可扩展的机器人经验）
   - **推荐理由**：对比视频编辑式转换与3D手部状态恢复，理解跨本体外观与运动适配的技术细节。
   - **信息与链接**：`Arxiv2608` · 2026-08-19 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2608.18948v2) / [原文](https://arxiv.org/pdf/2608.18948v1)

10. [DexFlyWheel: A Scalable and Self-improving Data Generation Framework for Dexterous Manipulation](/conference/neurips-2025/openreview-neurips-2025-a49f7eam6l-dexflywheel-a-scalable-and-self-improving-data-generation-framework-for-dexterous-manipulation)（DexFlyWheel：一种面向灵巧操作的可扩展自改进数据生成框架）
   - **推荐理由**：进入自改进飞轮专题，理解模仿学习加残差强化学习的迭代闭环如何持续扩充灵巧操作数据。
   - **信息与链接**：`NeurIPS25` · 2025 · 评分 10.0 · [官方论文集](https://papers.neurips.cc/paper_files/paper/2025/hash/066c5542795287822f4f076cf330e5a2-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=a49F7EAm6l)

### 第三阶段 · 专题拓展

11. [CoDA: Co-Evolution of Data Engines and Action Policies](/20251126-20261125-starter-robot-data-a146a8/2610.22362v1-coda-co-evolution-of-data-engines-and-action-policies)（CoDA：数据引擎与动作策略的协同演化）
   - **推荐理由**：学习数据引擎与策略协同演化及诊断到稠密监督的转化，理解“针对失败生成数据”的闭环设计。
   - **信息与链接**：`Arxiv2610` · 2026-10-15 · 评分 9.0 · [原文](https://arxiv.org/pdf/2610.22362v1)

12. [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2609.36171v1-skillweaver-agentic-exploration-over-neural-interaction-skills-for-scalable-robot-data-generation)（SkillWeaver：基于神经交互技能的智能体探索用于可扩展机器人数据生成）
   - **推荐理由**：研究智能体在神经交互技能上的探索与验证器引导搜索，掌握自主发现长时程行为的数据生成范式。
   - **信息与链接**：`Arxiv2609` · 2026-09-28 · 评分 9.0 · [原文](https://arxiv.org/pdf/2609.36171v1)

13. [RoboCurate: Harnessing Diversity with Action-Verified Neural Trajectory for Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2602.18742v1-robocurate-harnessing-diversity-with-action-verified-neural-trajectory-for-robot-learning)（RoboCurate：利用经动作验证的神经轨迹驾驭多样性以促进机器人学习）
   - **推荐理由**：深入数据质量验证问题，理解仿真回放比对如何过滤动作不一致的生成样本。
   - **信息与链接**：`Arxiv2602` · 2026-02-21 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2602.18742v1)

14. [HumanoidGen: Data Generation for Bimanual Dexterous Manipulation via LLM Reasoning](/conference/neurips-2025/openreview-neurips-2025-mk9ykil8ep-humanoidgen-data-generation-for-bimanual-dexterous-manipulation-via-llm-reasoning)（HumanoidGen：基于LLM推理的双臂灵巧操作数据生成）
   - **推荐理由**：面向人形双臂灵巧操作，学习LLM推理生成空间约束与MCTS增强长时程规划的任务构建方法。
   - **信息与链接**：`NeurIPS25` · 2025 · 评分 10.0 · [官方论文集](https://papers.neurips.cc/paper_files/paper/2025/hash/e4ef7454447baa15a424314e6284441b-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=Mk9ykil8eP)

15. [SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation](/20251126-20261125-starter-robot-data-a146a8/2603.25725v1-softmimicgen-a-data-generation-system-for-scalable-robot-learning-in-deformable-object-manipulation)（SoftMimicGen：面向可变形物体操作中可扩展机器人学习的数据生成系统）
   - **推荐理由**：了解合成数据范式向可变形物体与多本体扩展的系统设计及其实验分析。
   - **信息与链接**：`Arxiv2603` · 2026-03-26 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2603.25725v1)

---

## 完整论文目录

> 缺失会议库存：eccv 2025、emnlp 2026

### 精读区（50 篇）

1. [DexScale: Automating Data Scaling for Sim2Real Generalizable Robot Control](/conference/icml-2025/openreview-icml-2025-avvxx0erkt-dexscale-automating-data-scaling-for-sim2real-generalizable-robot-control)（`ICML25` · 10.0分）
   - DexScale：面向Sim2Real可泛化机器人控制的自动化数据扩展
   - 自动仿真数据引擎扩展机器人技能数据
2. [DexFlyWheel: A Scalable and Self-improving Data Generation Framework for Dexterous Manipulation](/conference/neurips-2025/openreview-neurips-2025-a49f7eam6l-dexflywheel-a-scalable-and-self-improving-data-generation-framework-for-dexterous-manipulation)（`NeurIPS25` · 10.0分）
   - DexFlyWheel：一种面向灵巧操作的可扩展自改进数据生成框架
   - 面向灵巧操作的可扩展自改进数据生成框架
3. [HumanoidGen: Data Generation for Bimanual Dexterous Manipulation via LLM Reasoning](/conference/neurips-2025/openreview-neurips-2025-mk9ykil8ep-humanoidgen-data-generation-for-bimanual-dexterous-manipulation-via-llm-reasoning)（`NeurIPS25` · 10.0分）
   - HumanoidGen：基于LLM推理的双臂灵巧操作数据生成
   - 基于大模型推理的自动任务构建与示范采集框架，生成双臂灵巧操作数据
4. [RoboTwin: Dual-Arm Robot Benchmark with Generative Digital Twins](/conference/cvpr-2025/cvpr-2025-mu-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins-cvpr-2025-paper-robotwin-dual-arm-robot-benchmark-with-generative-digital-twins)（`CVPR25` · 10.0分）
   - RoboTwin：基于生成式数字孪生的双臂机器人基准
   - 生成式数字孪生生成多样专家数据集与对齐现实的评测基准
5. [What Matters in Learning from Large-Scale Datasets for Robot Manipulation](/conference/iclr-2025/openreview-iclr-2025-lqhorprlim-what-matters-in-learning-from-large-scale-datasets-for-robot-manipulation)（`ICLR25` · 9.0分）
   - 机器人操作中大规模数据集学习的关键因素
   - 研究机器人数据集构成的数据生成框架
6. [DynScene: Scalable Generation of Dynamic Robotic Manipulation Scenes for Embodied AI](/conference/cvpr-2025/cvpr-2025-lee-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-cvpr-2025-paper-dynscene-scalable-generation-of-dynamic-robotic-manipulation-scenes-for-embodied-ai)（`CVPR25` · 9.0分）
   - DynScene：面向具身智能的可扩展动态机器人操作场景生成
   - 基于扩散模型生成动态操作场景与动作轨迹
7. [EnerVerse: Envisioning Embodied Future Space for Robotics Manipulation](/conference/neurips-2025/openreview-neurips-2025-igtjrqfght-enerverse-envisioning-embodied-future-space-for-robotics-manipulation)（`NeurIPS25` · 9.0分）
   - EnerVerse：为机器人操作构想具身未来空间
   - 生成式机器人模型及其数据引擎EnerVerse-D生成机器人数据
8. [MobileH2R: Learning Generalizable Human to Mobile Robot Handover Exclusively from Scalable and Diverse Synthetic Data](/conference/cvpr-2025/cvpr-2025-wang-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-cvpr-2025-paper-mobileh2r-learning-generalizable-human-to-mobile-robot-handover-exclusively-from-scalable-and-diverse-synthetic-data)（`CVPR25` · 9.0分）
   - MobileH2R：仅利用可扩展且多样化的合成数据学习可泛化的人到移动机器人交接
   - 可扩展流水线生成多样合成人体全身运动数据与易模仿示范
9. [DemoFoundry: Toward Scalable Photorealistic Robot Data with Coding Agents and Generative Rendering](/20251126-20261125-starter-robot-data-a146a8/2611.34671v1-demofoundry-toward-scalable-photorealistic-robot-data-with-coding-agents-and-generative-rendering)（`Arxiv2611` · 9.0分）
   - DemoFoundry：借助编码智能体与生成式渲染实现可扩展的逼真机器人数据
   - 规模化合成照片级真实且物理一致的机器人演示数据
10. [FailureGen: Scalable Robot Failure Data Generation with World Models](/20251126-20261125-starter-robot-data-a146a8/2611.22367v1-failuregen-scalable-robot-failure-data-generation-with-world-models)（`Arxiv2611` · 9.0分）
   - FailureGen：基于世界模型的可扩展机器人故障数据生成
   - 基于世界模型可扩展地生成机器人失败数据
11. [Learning Robot Behavior Priors from Non-Robotic Synthetic Data](/20251126-20261125-starter-robot-data-a146a8/2610.31275v1-learning-robot-behavior-priors-from-non-robotic-synthetic-data)（`Arxiv2610` · 9.0分）
   - 从非机器人合成数据中学习机器人行为先验
   - 程序化合成数据用于机器人行为先验
12. [CoDA: Co-Evolution of Data Engines and Action Policies](/20251126-20261125-starter-robot-data-a146a8/2610.22362v1-coda-co-evolution-of-data-engines-and-action-policies)（`Arxiv2610` · 9.0分）
   - CoDA：数据引擎与动作策略的协同演化
   - 仿真数据引擎为策略生成训练数据
13. [AutoRSR: Automated Real-to-Sim-to-Real Data Generation for Scalable Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2610.20336v1-autorsr-automated-real-to-sim-to-real-data-generation-for-scalable-robot-learning)（`Arxiv2610` · 10.0分）
   - AutoRSR：用于可扩展机器人学习的自动化真实到仿真再到真实数据生成
   - 自动化真-仿-真流水线，将扫描工作空间转为可复用资产与可扩展操作数据
14. [RoboRender: Robot-Oriented Video Generation for Visual Sim-to-Real Transfer](/20251126-20261125-starter-robot-data-a146a8/2610.09254v1-roborender-robot-oriented-video-generation-for-visual-sim-to-real-transfer)（`Arxiv2610` · 9.0分）
   - RoboRender：面向视觉仿真到现实迁移的机器人视频生成
   - 将仿真轨迹转为逼真RGB视频，生成可迁移的机器人策略学习数据
15. [EmbodiedSmith: Scaling Embodied Data through Recursive Self-Improvement Flywheel in Simulation](/20251126-20261125-starter-robot-data-a146a8/2610.07969v1-embodiedsmith-scaling-embodied-data-through-recursive-self-improvement-flywheel-in-simulation)（`Arxiv2610` · 9.0分）
   - EmbodiedSmith：通过仿真中的递归自我改进飞轮扩展具身数据
   - 通过递归自我改进在仿真中规模化生成具身数据
16. [SkillWeaver: Agentic Exploration over Neural Interaction Skills for Scalable Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2609.36171v1-skillweaver-agentic-exploration-over-neural-interaction-skills-for-scalable-robot-data-generation)（`Arxiv2609` · 9.0分）
   - SkillWeaver：基于神经交互技能的智能体探索用于可扩展机器人数据生成
   - 通过神经交互技能自主探索生成可扩展机器人数据的智能体框架
17. [DexAgent: An Agentic Human2Sim2Robot Framework for Dexterous Manipulation with Self-Evolving Tool Library](/20251126-20261125-starter-robot-data-a146a8/2609.35318v1-dexagent-an-agentic-human2sim2robot-framework-for-dexterous-manipulation-with-self-evolving-tool-library)（`Arxiv2609` · 9.0分）
   - DexAgent：一种具有自演化工具库的智能体式 Human2Sim2Robot 框架，用于灵巧操作
   - 将人类视频转换为物理可行的机器人轨迹并生成策略训练数据
18. [ARSTAG: An Agentic Real2Sim2Real System for Task-Specific Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2609.24563v1-arstag-an-agentic-real2sim2real-system-for-task-specific-robot-data-generation)（`Arxiv2609` · 10.0分）
   - ARSTAG：一个用于生成任务特定机器人数据的智能体式 Real2Sim2Real 系统
   - 智能体式Real2Sim2Real系统从单图与指令直接生成任务专用机器人策略学习数据
19. [Function-Preserving Data Generation for Zero-Shot Real-to-Sim-to-Real Manipulation](/20251126-20261125-starter-robot-data-a146a8/2609.18293v1-function-preserving-data-generation-for-zero-shot-real-to-sim-to-real-manipulation)（`Arxiv2609` · 10.0分）
   - 面向零样本真实-仿真-真实操作的功能保持数据生成
   - 面向操作任务的功能保持合成演示生成
20. [The Robot Data Factory](/20251126-20261125-starter-robot-data-a146a8/2609.16705v1-the-robot-data-factory)（`Arxiv2609` · 10.0分）
   - 机器人数据工厂
   - 持续生成机器人经验数据的基础设施
21. [RoboEdit: Turning Human Manipulation Videos into Scalable Robot Experience](/20251126-20261125-starter-robot-data-a146a8/2608.18948v2-roboedit-turning-human-manipulation-videos-into-scalable-robot-experience)（`Arxiv2608` · 9.0分）
   - RoboEdit：将人类操作视频转化为可扩展的机器人经验
   - 将人类操作视频转换为大规模机器人训练数据集
22. [RoboReact: Agentic Skill Distillation from Generated Egocentric Videos for Generalizable Whole-Body Manipulation](/20251126-20261125-starter-robot-data-a146a8/2608.03387v2-roboreact-agentic-skill-distillation-from-generated-egocentric-videos-for-generalizable-whole-body-manipulation)（`Arxiv2608` · 9.0分）
   - RoboReact：从生成的第一人称视角视频中蒸馏智能体技能以实现可泛化的全身操作
   - 从生成的第一人称视频合成人形机器人操作技能
23. [Ego2Robot: Scalable Robot Data Synthesis from Egocentric Human Data](/20251126-20261125-starter-robot-data-a146a8/2608.02580v1-ego2robot-scalable-robot-data-synthesis-from-egocentric-human-data)（`Arxiv2608` · 9.0分）
   - Ego2Robot：从第一人称人类数据可扩展地合成机器人数据
   - 将第一视角人类视频规模化转换为机器人训练数据
24. [From Passive Video to Editable Experience: Physically Grounded Experience Synthesis for Embodied Intelligence](/20251126-20261125-starter-robot-data-a146a8/2607.26903v1-from-passive-video-to-editable-experience-physically-grounded-experience-synthesis-for-embodied-intelligence)（`Arxiv2607` · 9.0分）
   - 从被动视频到可编辑经验：面向具身智能的物理锚定经验合成
   - 将人类演示转化为机器人可学习数据
25. [AXIS: A Growable Community-Driven Data Engine for Scalable Robot Manipulation](/20251126-20261125-starter-robot-data-a146a8/2607.21588v1-axis-a-growable-community-driven-data-engine-for-scalable-robot-manipulation)（`Arxiv2607` · 10.0分）
   - AXIS：一个可增长的社区驱动数据引擎，用于可扩展的机器人操作
   - 社区驱动数据引擎，支持可扩展机器人操作数据采集、验证与增强
26. [RynnWorld-Teleop: An Action-Conditioned World Model for Digital Teleoperation](/20251126-20261125-starter-robot-data-a146a8/2607.06558v2-rynnworld-teleop-an-action-conditioned-world-model-for-digital-teleoperation)（`Arxiv2607` · 9.0分）
   - RynnWorld-Teleop：面向数字遥操作的动作条件世界模型
   - 用生成式世界模型的数字遥操作合成完整状态-动作轨迹用于模仿学习
27. [PRISM: Personalized Robotic Dataset Generation via Image-based Scene and Motion Synthesis](/20251126-20261125-starter-robot-data-a146a8/2607.04880v1-prism-personalized-robotic-dataset-generation-via-image-based-scene-and-motion-synthesis)（`Arxiv2607` · 10.0分）
   - PRISM：基于图像场景与运动合成的个性化机器人数据集生成
   - 由单张图像与指令生成个性化机器人数据集
28. [Scalable Multi-Task Data Generation via Reinforcement Learning for Language-Conditioned Bimanual Dexterous Manipulation](/20251126-20261125-starter-robot-data-a146a8/2606.22471v2-scalable-multi-task-data-generation-via-reinforcement-learning-for-language-conditioned-bimanual-dexterous-manipulation)（`Arxiv2606` · 10.0分）
   - 通过强化学习实现面向语言条件双臂灵巧操作的可扩展多任务数据生成
   - 基于强化学习的可扩展多任务机器人合成数据生成
29. [JoyAI-Sim: A Simulation-Enabled Interconversion Toolchain for the Embodied Data Pyramid](/20251126-20261125-starter-robot-data-a146a8/2606.16776v3-joyai-sim-a-simulation-enabled-interconversion-toolchain-for-the-embodied-data-pyramid)（`Arxiv2606` · 10.0分）
   - JoyAI-Sim：面向具身数据金字塔的仿真赋能互转换工具链
   - 仿真赋能的人机对齐评估与机器人数据生成工具链
30. [RoboDream: Compositional World Models for Scalable Robot Data Synthesis](/20251126-20261125-starter-robot-data-a146a8/2606.02577v1-robodream-compositional-world-models-for-scalable-robot-data-synthesis)（`Arxiv2606` · 10.0分）
   - RoboDream：面向可扩展机器人数据合成的组合式世界模型
   - 面向可扩展机器人数据合成的具身世界模型
31. [From Seeing to Simulating: Generative High-Fidelity Simulation with Digital Cousins for Generalizable Robot Learning and Evaluation](/20251126-20261125-starter-robot-data-a146a8/2604.15805v1-from-seeing-to-simulating-generative-high-fidelity-simulation-with-digital-cousins-for-generalizable-robot-learning-and-evaluation)（`Arxiv2604` · 9.0分）
   - 从感知到仿真：利用数字表亲进行生成式高保真仿真，以实现可泛化的机器人学习与评估
   - 生成式真实到仿真框架合成多样 cousin 场景以增强数据并支持学习与评测
32. [ShapeGen: Robotic Data Generation for Category-Level Manipulation](/20251126-20261125-starter-robot-data-a146a8/2604.15569v1-shapegen-robotic-data-generation-for-category-level-manipulation)（`Arxiv2604` · 9.0分）
   - ShapeGen：面向类别级操作任务的机器人数据生成
   - 为类别级策略生成形状多样化的机器人操作数据
33. [ComSim: Building Scalable Real-World Robot Data Generation via Compositional Simulation](/20251126-20261125-starter-robot-data-a146a8/2604.11386v1-comsim-building-scalable-real-world-robot-data-generation-via-compositional-simulation)（`Arxiv2604` · 10.0分）
   - ComSim：通过组合式仿真构建可扩展的真实世界机器人数据生成
   - 组合式仿真通过闭环真-仿-真增强生成可扩展的真实机器人动作-视频数据
34. [CRAFT: Video Diffusion for Bimanual Robot Data Generation](/20251126-20261125-starter-robot-data-a146a8/2604.03552v1-craft-video-diffusion-for-bimanual-robot-data-generation)（`Arxiv2604` · 10.0分）
   - CRAFT：面向双臂机器人数据生成的视频扩散
   - 视频扩散合成双臂演示数据并生成动作标签
35. [SoftMimicGen: A Data Generation System for Scalable Robot Learning in Deformable Object Manipulation](/20251126-20261125-starter-robot-data-a146a8/2603.25725v1-softmimicgen-a-data-generation-system-for-scalable-robot-learning-in-deformable-object-manipulation)（`Arxiv2603` · 10.0分）
   - SoftMimicGen：面向可变形物体操作中可扩展机器人学习的数据生成系统
   - 面向可变形物体操作可扩展学习的数据生成系统
36. [Towards Generalizable Robotic Data Flywheel: High-Dimensional Factorization and Composition](/20251126-20261125-starter-robot-data-a146a8/2603.25583v1-towards-generalizable-robotic-data-flywheel-high-dimensional-factorization-and-composition)（`Arxiv2603` · 9.0分）
   - 面向可泛化机器人数据飞轮：高维因子分解与组合
   - 用于收集与整理机器人数据的数据飞轮
37. [RADAR: Closed-Loop Robotic Data Generation via Semantic Planning and Autonomous Causal Environment Reset](/20251126-20261125-starter-robot-data-a146a8/2603.11811v2-radar-closed-loop-robotic-data-generation-via-semantic-planning-and-autonomous-causal-environment-reset)（`Arxiv2603` · 9.0分）
   - RADAR：通过语义规划与自主因果环境重置的闭环机器人数据生成
   - 无需人工介入的全自主闭环机器人数据生成引擎
38. [RoboCurate: Harnessing Diversity with Action-Verified Neural Trajectory for Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2602.18742v1-robocurate-harnessing-diversity-with-action-verified-neural-trajectory-for-robot-learning)（`Arxiv2602` · 10.0分）
   - RoboCurate：利用经动作验证的神经轨迹驾驭多样性以促进机器人学习
   - 带动作验证与过滤的合成机器人数据生成
39. [RoboPaint: From Human Demonstration to Any Robot and Any View](/20251126-20261125-starter-robot-data-a146a8/2602.05325v2-robopaint-from-human-demonstration-to-any-robot-and-any-view)（`Arxiv2602` · 9.0分）
   - RoboPaint：从人类演示到任意机器人与任意视角
   - 真实-仿真-真实流水线将人类演示转换为机器人训练数据
40. [Rethinking Video Generation Model for the Embodied World](/20251126-20261125-starter-robot-data-a146a8/2601.15282v1-rethinking-video-generation-model-for-the-embodied-world)（`Arxiv2601` · 9.0分）
   - 重新思考面向具身世界的视频生成模型
   - 面向多样化机器人数据的视频生成及RBench评估基准
41. [Iterative Compositional Data Generation for Robot Control](/20251126-20261125-starter-robot-data-a146a8/2512.10891v5-iterative-compositional-data-generation-for-robot-control)（`Arxiv2512` · 9.0分）
   - 用于机器人控制的迭代式组合数据生成
   - 组合扩散模型生成合成机器人转移数据用于策略学习
42. [IGen: Scalable Data Generation for Robot Learning from Open-World Images](/20251126-20261125-starter-robot-data-a146a8/2512.01773v2-igen-scalable-data-generation-for-robot-learning-from-open-world-images)（`Arxiv2512` · 10.0分）
   - IGen：面向机器人学习的开放世界图像可扩展数据生成
   - 从开放世界图像可扩展生成逼真视觉观测与可执行动作，用于机器人学习
43. [ReGen: Generative Robot Simulation via Inverse Design](/conference/iclr-2025/openreview-iclr-2025-ebcubpzjm1-regen-generative-robot-simulation-via-inverse-design)（`ICLR25` · 8.0分）
   - ReGen：基于逆向设计的生成式机器人仿真
   - 通过逆向设计生成仿真以扩展机器人学习与场景增强
44. [LLaRA: Supercharging Robot Learning Data for Vision-Language Policy](/conference/iclr-2025/openreview-iclr-2025-ivxxgzlxh6-llara-supercharging-robot-learning-data-for-vision-language-policy)（`ICLR25` · 8.0分）
   - LLaRA：为视觉-语言策略大幅增强机器人学习数据
   - 自动化流水线从现有数据生成机器人对话式指令微调数据
45. [Data Augmentation for Instruction Following Policies via Trajectory Segmentation](/conference/aaai-2025/aaai-2025-33892-data-augmentation-for-instruction-following-policies-via-trajectory-segmentation)（`AAAI25` · 8.0分）
   - 基于轨迹分割的指令遵循策略数据增强
   - 指令跟随策略的数据增强
46. [Data Scaling Laws in Imitation Learning for Robotic Manipulation](/conference/iclr-2025/openreview-iclr-2025-pislzg7ktl-data-scaling-laws-in-imitation-learning-for-robotic-manipulation)（`ICLR25` · 8.0分）
   - 机器人操作模仿学习中的数据缩放定律
   - 跨环境与物体的规模化机器人数据采集以研究数据缩放定律
47. [RoboScape: Physics-informed Embodied World Model](/conference/neurips-2025/openreview-neurips-2025-wbzcbbrq3w-roboscape-physics-informed-embodied-world-model)（`NeurIPS25` · 8.0分）
   - RoboScape：物理信息驱动的具身世界模型
   - 物理感知世界模型生成逼真机器人视频以缓解数据稀缺
48. [Instant Policy: In-Context Imitation Learning via Graph Diffusion](/conference/iclr-2025/openreview-iclr-2025-je3gzisszc-instant-policy-in-context-imitation-learning-via-graph-diffusion)（`ICLR25` · 8.0分）
   - Instant Policy：基于图扩散的上下文模仿学习
   - 利用仿真中生成的伪示教轨迹作为合成训练数据
49. [RoboAtom: Large-scale Atomic-Action Supervision for Robot Learning](/20251126-20261125-starter-robot-data-a146a8/2610.40207v1-roboatom-large-scale-atomic-action-supervision-for-robot-learning)（`Arxiv2610` · 8.0分）
   - RoboAtom：面向机器人学习的大规模原子动作监督
   - 大规模原子动作标注与数据集构建
50. [Uranus: Building the Next-Generation Simulation Infrastructure for Embodied AI](/20251126-20261125-starter-robot-data-a146a8/2609.24815v2-uranus-building-the-next-generation-simulation-infrastructure-for-embodied-ai)（`Arxiv2609` · 8.0分）
   - Uranus：构建面向具身智能的下一代仿真基础设施
   - 支持可扩展机器人数据生成与策略训练评估的仿真基础设施
