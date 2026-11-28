---
title: "GraphMimic: Graph-to-Graphs Generative Modeling from Videos for Policy Learning"
title_zh: GraphMimic：用于策略学习的视频图到图生成建模
authors: "Chen, Guangyan, Cui, Te, Wang, Meiling, Yang, Chengcai, Hu, Mengxiao, Lu, Haoyang, Mu, Yao, Peng, Zicai, Zhou, Tianxing, Jiang, Xinran, Yang, Yi, Yue, Yufeng"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_GraphMimic_Graph-to-Graphs_Generative_Modeling_from_Videos_for_Policy_Learning_CVPR_2025_paper.pdf"
tags: ["query:robot-data"]
score: 8.0
evidence: 从视频进行图生成建模以为策略学习构造训练信号
tldr: 从演示学习机器人技能效果显著，但采集带动作标注的机器人数据代价高昂。GraphMimic提出图到图生成建模范式，将视频帧抽象为物体顶点与视觉动作顶点并构建状态图，预训练模型在给定当前帧图的条件下生成未来图，从而从无动作标签视频中学习行为与物理知识。该表示可为策略学习提供可迁移的先验，降低对昂贵动作标注数据的依赖，为利用海量视频构建机器人学习数据开辟了新思路。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper
canonical_id: "work:e63c26e35cd888a6a4fce9d0"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 434, \"height\": 299}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 435, \"height\": 304}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 435, \"height\": 304}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 514, \"height\": 354}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 514, \"height\": 352}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 435, \"height\": 304}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 434, \"height\": 304}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 434, \"height\": 298}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 434, \"height\": 300}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 1040, \"height\": 542}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 1038, \"height\": 542}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 433, \"height\": 302}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-013.webp\", \"caption\": \"\", \"page\": 1, \"index\": 13, \"width\": 433, \"height\": 302}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-014.webp\", \"caption\": \"\", \"page\": 1, \"index\": 14, \"width\": 434, \"height\": 304}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-015.webp\", \"caption\": \"\", \"page\": 1, \"index\": 15, \"width\": 514, \"height\": 352}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-016.webp\", \"caption\": \"\", \"page\": 1, \"index\": 16, \"width\": 434, \"height\": 304}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-017.webp\", \"caption\": \"\", \"page\": 1, \"index\": 17, \"width\": 514, \"height\": 352}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-018.webp\", \"caption\": \"\", \"page\": 3, \"index\": 18, \"width\": 461, \"height\": 314}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-019.webp\", \"caption\": \"\", \"page\": 3, \"index\": 19, \"width\": 458, \"height\": 312}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-020.webp\", \"caption\": \"\", \"page\": 3, \"index\": 20, \"width\": 458, \"height\": 312}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-021.webp\", \"caption\": \"\", \"page\": 3, \"index\": 21, \"width\": 458, \"height\": 312}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-022.webp\", \"caption\": \"\", \"page\": 3, \"index\": 22, \"width\": 458, \"height\": 312}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-023.webp\", \"caption\": \"\", \"page\": 3, \"index\": 23, \"width\": 460, \"height\": 291}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-024.webp\", \"caption\": \"\", \"page\": 4, \"index\": 24, \"width\": 773, \"height\": 342}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-025.webp\", \"caption\": \"\", \"page\": 4, \"index\": 25, \"width\": 442, \"height\": 316}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-026.webp\", \"caption\": \"\", \"page\": 4, \"index\": 26, \"width\": 699, \"height\": 368}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-027.webp\", \"caption\": \"\", \"page\": 4, \"index\": 27, \"width\": 777, \"height\": 342}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-028.webp\", \"caption\": \"\", \"page\": 4, \"index\": 28, \"width\": 460, \"height\": 314}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-029.webp\", \"caption\": \"\", \"page\": 4, \"index\": 29, \"width\": 442, \"height\": 317}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-030.webp\", \"caption\": \"\", \"page\": 4, \"index\": 30, \"width\": 460, \"height\": 314}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-chen-graphmimic-graph-to-graphs-generative-modeling-from-videos-for-policy-learning-cvpr-2025-paper/fig-031.webp\", \"caption\": \"\", \"page\": 4, \"index\": 31, \"width\": 441, \"height\": 316}]"
motivation: 采集带动作标注的机器人演示数据代价高昂，而视频数据虽富含行为与物理知识却缺少可直接使用的动作标签。
method: 将视频帧抽象为物体顶点与视觉动作顶点构建状态图，预训练图生成模型由当前帧图生成未来图，为策略学习提供表示先验。
result: 可从无动作标签视频中学习可迁移的图生成表示，用于策略学习并减少对昂贵动作标注数据的依赖。
conclusion: 为利用视频数据构建机器人策略学习训练信号提供了新的生成式范式。
---

## 摘要
示教学习是机器人技能获取的一种强大方法。然而，收集此类带有动作标签的机器人数据的高昂成本构成了主要瓶颈。视频数据作为一种包含多样行为与物理知识的丰富数据源，成为有前景的替代方案。本文提出 GraphMimic，一种通过图到图生成建模利用视频数据的新范式，该范式预训练模型以视频帧内的图为条件生成未来图。具体而言，GraphMimic 将视频帧抽象为物体顶点和视觉动作顶点，并构建用于状态表示的图。随后，图生成建模网络有效建模所构建图的内部结构与空间关系，旨在生成未来图。生成的图作为控制策略的条件，并映射为机器人动作。我们简洁的方法捕获了重要的空间关系并提升了未来图生成精度，使得能够从有限的带动作标签数据中获取鲁棒策略。此外，可迁移的图表示促进了从跨具身视频中有效学习操作技能。实验表明，GraphMimic 仅使用 20% 的带动作标签数据即可取得优越性能。此外，我们的方法在仿真和真实世界实验中分别比最先进方法高出 17% 和 23% 以上，并在跨具身迁移实验中带来超过 33% 的提升。

## Abstract
Learning from demonstration is a powerful method for robotic skill acquisition. However, the significant expense of collecting such action-labeled robot data presents a major bottleneck. Video data, a rich data source encompassing diverse behavioral and physical knowledge, emerges as a promising alternative. In this paper, we present GraphMimic, a novel paradigm that leverages video data via graph-to-graphs generative modeling, which pre-trains models to generate future graphs conditioned on the graph within a video frame. Specifically, GraphMimic abstracts video frames into object and visual action vertices, and constructs graphs for state representations. The graph generative modeling network then effectively models internal structures and spatial relationships within the constructed graphs, aiming to generate future graphs. The generated graphs serve as conditions for the control policy, mapping to robot actions. Our concise approach captures important spatial relations and enhances future graph generation accuracy, enabling the acquisition of robust policies from limited action-labeled data. Furthermore, the transferable graph representations facilitate the effective learning of manipulation skills from cross-embodiment videos. Our experiments exhibit that GraphMimic achieves superior performance using merely 20% action-labeled data. Moreover, our method outperforms the state-of-the-art method by over 17% and 23% in simulation and real-world experiments, and delivers improvements of over 33% in cross-embodiment transfer experiments.

---

## 论文详细总结（自动生成）

# GraphMimic 论文结构化总结

## 1. 核心问题与研究动机

- **背景瓶颈**：从示教学习（Learning from Demonstration）是机器人技能获取的有效范式，但采集带动作标签的机器人演示数据成本极高，成为规模化学习的核心瓶颈。
- **视频数据的价值与挑战**：视频蕴含丰富的行为与物理知识，且易于获取，但缺少动作标签，并存在显著的具身差异（embodiment gap）与仿真—现实差距。
- **已有工作的不足**：
  - 视觉预训练方法（如 R3M）只描述当前时刻状态，忽略转移动态；
  - 视频生成/流生成方法（如 UniPi、ATM）直接在像素空间建模，忽略物体内部结构、物体间空间关系以及物体与执行器之间的交互关系。
- **核心洞察**：图表示天然编码空间关系偏置，适合结构化建模，并可显式引入“视觉动作顶点”刻画物体—执行器交互。
- **研究问题**：能否将视频预训练形式化为“图到图生成建模”（graph-to-graphs generative modeling），从而在有限动作标签数据上学习鲁棒策略，并支持跨具身迁移？

## 2. 方法论

### 2.1 总体框架
- 输入为无动作视频数据集与少量动作标注机器人演示；先用视频预训练图生成模型，再以生成的未来图为条件训练动作策略。
- 流程：视频帧 → 构图（物体顶点 + 视觉动作顶点）→ 属性感知的分层图生成 → 未来图序列 → 图引导策略 → 机器人动作。

### 2.2 动作感知可迁移图（Action-informed Transferable Graph）
- **物体顶点**：利用 VLM 根据语言指令与初始帧推断任务相关物体集合 Ω；用分割模型（Grounded SAM）预测物体掩码，在掩码内均匀采样得到物体顶点。物体动态与具体具身无关，有利于跨具身迁移。
- **视觉动作顶点**：将具身抽象为“关键交互点”。对人手视频取指尖位置，聚焦物体操作的功能性接触区域而非具体形态，从而缓解不同机器人/人手之间的形态异质性。
- **图构建**：对距离小于阈值 d 的顶点对建立双向边，得到当前帧图 G_t = (V_t, E_t)，为生成网络提供空间关系偏置。

### 2.3 属性感知图生成建模
- **目标**：以当前观测、历史观测和语言指令为条件，预测未来 F_G 步的图序列。
- **物体属性估计**：
  - 从历史图中抽取以物体为中心的子图，用在线点跟踪（TAPIR）获取顶点历史轨迹；
  - 顶点嵌入由历史位置与语义类别经 MLP 编码，经 L 层 GNN 消息传递后平均池化得物体图特征；
  - 特征送入 LSTM 建模长时依赖，再经 MLP 投影为物体属性特征 φ，实现无需人工指定刚度等参数的自适应属性推断。
- **分层图建模**：
  - 对每个顶点集用 K-means 按空间位置聚类，每簇增设一个“全局根顶点”（位置为簇内叶顶点均值）；
  - 构建三类边：叶→根、根→叶、根↔根，与原局部边共同组成分层图；
  - 顶点嵌入融合历史位置、语义类别与估计属性，经 L 层 GNN 得图嵌入。该设计在保留局部内部结构的同时实现长程空间关系传播。
- **图生成**：Transformer 生成器融合图嵌入、图像嵌入（ResNet）与语言嵌入（BERT），经两层 MLP 预测头输出未来顶点像素位置；边仍按距离阈值 d 导出，从而简化生成目标。

### 2.4 图引导策略学习
- **状态编码器**：各模态专用编码器（GNN 编码图、ResNet 编码图像、MLP 编码本体感知）投影至共享空间，加模态位置嵌入并拼接 CLS token，经自注意力聚合为状态表示。
- **动作头**：将状态 CLS token 与图 token 拼接为策略条件，用 MLP 输出动作序列。
- **训练**：图生成网络以预测顶点位置与 CoTracker 跟踪真值之间的 MSE 预训练；策略网络在少量动作标注数据上以 MSE 微调。

## 3. 实验设计

- **仿真 benchmark**：LIBERO，含 130 个语言条件操作任务，分 Spatial、Object、Goal、Long、90 五个 suite。
- **真实世界场景**：12 个桌面操作任务（开抽屉、叠积木、开烤箱、放水果、按按钮、倒水、扫桌、插盒、推盒、折布、折布并放置、理绳）。
- **对比基线**：BC（仅用动作数据）、R3M（视觉预训练）、UniPi（文本引导视频扩散 + 逆动力学）、ATM（任意点轨迹建模）；附录另与 Diffusion Policy、Im2Flow2Act 比较。
- **统一设置**：每任务 50 条无动作视频用于预训练、10 条动作标注演示用于策略训练，三个随机种子；作者方法额外报告仅用 20%（即 2 条）动作演示的结果。
- **跨具身实验**：
  - 机器人→机器人：Franka 视频预训练 + UR 动作演示，在 LIBERO 上评估；
  - 人→机器人：真实人手视频 50 条 + Franka 动作演示 10 条，在真实世界评估。
- **消融实验**：状态表示（网格顶点 / 相关点流 / 图+相关顶点）、视觉动作表示（无动作 / 末端执行器 / 交互点）、物体表示（仅被操作物体 / 全部物体 / 任务相关物体）、分层建模（仅局部 / 仅全局 / 分层）、物体属性估计（无估计 / 无 LSTM / 图+LSTM）。

## 4. 资源与算力

- 论文正文及所提供文本**未明确说明** GPU 型号、数量、训练时长、参数量或预训练总计算量。
- 仅可推断其依赖多个预训练外部组件：BERT、ResNet、Grounded SAM、TAPIR、CoTracker 等，但各自的具体训练/推理开销未报告。
- 因此该工作在算力可复现性与成本透明度方面信息不足。

## 5. 实验数量与充分性

- **规模**：覆盖 130 个 LIBERO 仿真任务 + 12 个真实世界任务（合计 140+ 任务），另含机器人→机器人、人→机器人两组跨具身实验，以及 5 组正文消融（附录还有补充）。
- **充分性**：
  - 仿真与真实世界、同具身与跨具身、多组消融均有覆盖，任务类型涵盖刚体、可变形物体、长程任务，覆盖面较广；
  - 三个随机种子并报告标准差，仿真结果统计性较好。
- **公平性**：
  - 基线与方法使用相同的视频数、动作演示数与预训练/微调流程，比较条件基本一致；
  - “Ours (20%)”仅用 2 条演示即与基线 10 条演示对比，数据效率结论有说服力；
  - 但真实世界每任务仅 10 次随机位置/朝向评估，成功率由人工判定，样本量与评估主观性限制了统计严谨性；与 DP、Im2Flow2Act 的对比被置于附录，正文未完整呈现。

## 6. 主要结论与发现

- 将视频预训练表述为图到图生成建模是可行且有效的：生成图可作为策略学习的精确、可解释条件。
- 仅使用 20% 动作标注数据即可优于使用完整动作数据的基线；使用同等数据时，仿真提升超过 17%、真实世界提升超过 23%。
- 跨具身迁移提升超过 33%：机器人→机器人实验中 10 条演示达到约 70% 成功率，人→机器人实验整体成功率 0.64，显著优于 ATM 的 0.27。
- 消融表明：任务相关物体 + 交互点 + 分层图 + 属性估计的组合最优；仅用局部或仅用全局连接、仅关注被操作物体或全部物体、使用网格顶点或末端执行器表示均会导致性能下降。
- 图建模使策略具备一定的失败恢复能力，作者归因于其学到了物体交互的一般性原则。

## 7. 优点

- **范式新颖**：把视频预训练从像素空间生成转向结构化图生成，显式注入空间关系与交互结构先验。
- **跨具身设计巧妙**：以“关键交互点”替代完整具身形态，聚焦功能性接触，缓解形态异质性问题。
- **属性估计自动化**：用历史轨迹 + GNN + LSTM 自动推断物体属性，避免人工指定刚度等物理参数。
- **分层图设计合理**：通过全局根顶点在局部结构与长程空间关系之间取得平衡，避免扩大边范围破坏内部结构。
- **数据效率突出**：20% 动作数据即可超越基线，具有较强的实际部署价值。
- **实验体系较完整**：仿真、真实、跨机器人、人→机器人、多组消融相互印证，结论一致性较好。

## 8. 不足与局限

- **作者自述局限**：现有跟踪模型在低纹理物体大幅运动时易失败，直接影响图序列训练数据质量。
- **流水线误差累积**：方法依赖 VLM、分割、点跟踪、CoTracker 等多个外部模块，任一环节失败都会传播至图构建与策略学习，端到端鲁棒性未充分讨论。
- **表示维度受限**：图基于 2D 像素位置，缺乏 3D 几何、接触力、材质等物理信息；边由固定距离阈值 d 导出，对超参数较敏感且未系统分析。
- **实验覆盖有限**：真实世界仅 12 个桌面任务、每任务 10 次评估，样本量偏小且成功判定含人工主观性；未涉及动态、多物体堆叠、非桌面等更复杂场景。
- **对比完整性**：与 Diffusion Policy、Im2Flow2Act 的对比放在附录，正文主表未呈现；缺少失败案例与长程误差累积的定量分析。
- **算力与训练细节缺失**：未报告 GPU 资源、训练时长与模型规模，影响复现与成本评估。
- **应用限制**：需要任务相关物体的可靠分割与语言指令，对开放世界、未知物体或强遮挡场景的适用性尚待验证。

（完）
