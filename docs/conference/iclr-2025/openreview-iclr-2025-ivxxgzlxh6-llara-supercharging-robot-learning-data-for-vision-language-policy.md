---
title: "LLaRA: Supercharging Robot Learning Data for Vision-Language Policy"
title_zh: LLaRA：为视觉-语言策略大幅增强机器人学习数据
authors: "Xiang Li, Cristina Mata, Jongwoo Park, Kumara Kahatapitiya, Yoo Sung Jang, Jinghuan Shang, Kanchana Ranasinghe, Ryan D Burgert, Mu Cai, Yong Jae Lee, Michael S Ryoo"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/909f526db5127f8bd8158af32d9e313a-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 8.0
evidence: 自动化流水线从现有数据生成机器人对话式指令微调数据
tldr: 将预训练视觉语言模型改造为机器人控制策略时，常受限于演示数据稀缺。作者提出LLaRA，把机器人动作策略建模为视觉-文本对话，并设计自动化流水线从现有行为克隆数据集生成对话式指令微调数据，从而将动作对齐到语言空间。该方法实现了预训练VLM向视觉-语言-动作模型的高效迁移。其贡献在于以数据构造方式放大有限演示的价值，提升机器人策略学习效果。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-ivxxgzlxh6
canonical_id: "work:530b95294be6f93e9a720766"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/909f526db5127f8bd8158af32d9e313a-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/909f526db5127f8bd8158af32d9e313a-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 590, \"height\": 1024}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 390, \"height\": 330}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 631, \"height\": 479}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-006.webp\", \"caption\": \"\", \"page\": 9, \"index\": 6, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-007.webp\", \"caption\": \"\", \"page\": 9, \"index\": 7, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-008.webp\", \"caption\": \"\", \"page\": 9, \"index\": 8, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-009.webp\", \"caption\": \"\", \"page\": 9, \"index\": 9, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-010.webp\", \"caption\": \"\", \"page\": 9, \"index\": 10, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-011.webp\", \"caption\": \"\", \"page\": 9, \"index\": 11, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-012.webp\", \"caption\": \"\", \"page\": 9, \"index\": 12, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-013.webp\", \"caption\": \"\", \"page\": 9, \"index\": 13, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-014.webp\", \"caption\": \"\", \"page\": 9, \"index\": 14, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-015.webp\", \"caption\": \"\", \"page\": 9, \"index\": 15, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-016.webp\", \"caption\": \"\", \"page\": 29, \"index\": 16, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-017.webp\", \"caption\": \"\", \"page\": 31, \"index\": 17, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-018.webp\", \"caption\": \"\", \"page\": 31, \"index\": 18, \"width\": 2570, \"height\": 1444}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-019.webp\", \"caption\": \"\", \"page\": 31, \"index\": 19, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-020.webp\", \"caption\": \"\", \"page\": 31, \"index\": 20, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-021.webp\", \"caption\": \"\", \"page\": 31, \"index\": 21, \"width\": 2570, \"height\": 1444}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-022.webp\", \"caption\": \"\", \"page\": 31, \"index\": 22, \"width\": 2570, \"height\": 1444}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-023.webp\", \"caption\": \"\", \"page\": 31, \"index\": 23, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-024.webp\", \"caption\": \"\", \"page\": 31, \"index\": 24, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-025.webp\", \"caption\": \"\", \"page\": 31, \"index\": 25, \"width\": 640, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-ivxxgzlxh6/fig-026.webp\", \"caption\": \"\", \"page\": 31, \"index\": 26, \"width\": 2570, \"height\": 1444}]"
motivation: 将预训练视觉语言模型适配为机器人控制策略困难，主要受限于机器人演示数据数量有限。
method: 把机器人动作策略表述为视觉-文本对话，并用自动化流水线从现有行为克隆数据集生成指令微调数据。
result: 该方法实现预训练VLM向视觉-语言-动作模型的高效迁移，放大了有限演示数据的价值。
conclusion: 工作表明数据构造式微调可有效提升机器人视觉-语言策略学习。
paper_media_checked: true
reading_section: deep
---

## 摘要
视觉语言模型（VLM）近期已被用于生成机器人动作，从而形成视觉-语言-动作（VLA）模型。然而，直接将预训练 VLM 适配用于机器人控制仍然具有挑战性，尤其是在受限于少量机器人演示数据时。在这项工作中，我们提出 LLaRA：Large Language and Robotics Assistant（大型语言与机器人助手），一个将机器人动作策略表述为视觉-文本对话的框架，并能够高效地将预训练 VLM 迁移为强大的 VLA；这一工作受到计算机视觉中视觉指令微调成功的启发。首先，我们提出一个自动化流水线，从现有的行为克隆数据集中为机器人生成对话式指令微调数据，并将机器人动作与图像像素坐标对齐。此外，我们通过定义六个辅助任务，以自监督方式增强该数据集，且不需要任何额外的动作标注。我们表明，使用有限数量的此类数据集微调的 VLM 能够为机器人控制产生有意义的动作决策。通过在多个模拟和真实世界任务上的实验，我们证明 LLaRA 在实现最先进性能的同时，保留了大语言模型的泛化能力。代码、数据集和预训练模型可在 https://github.com/LostXine/LLaRA 获取。

## Abstract
Vision Language Models (VLMs) have recently been leveraged to generate robotic actions, forming Vision-Language-Action (VLA) models. However, directly adapting a pretrained VLM for robotic control remains challenging, particularly when constrained by a limited number of robot demonstrations. In this work, we introduce LLaRA: Large Language and Robotics Assistant, a framework that formulates robot action policy as visuo-textual conversations and enables an efficient transfer of a pretrained VLM into a powerful VLA, motivated by the success of visual instruction tuning in Computer Vision. First, we present an automated pipeline to generate conversation-style instruction tuning data for robots from existing behavior cloning datasets, aligning robotic actions with image pixel coordinates. Further, we enhance this dataset in a self-supervised manner by defining six auxiliary tasks, without requiring any additional action annotations. We show that a VLM finetuned with a limited amount of such datasets can produce meaningful action decisions for robotic control. Through experiments across multiple simulated and real-world tasks, we demonstrate that LLaRA achieves state-of-the-art performance while preserving the generalization capabilities of large language models. The code, datasets, and pretrained models are available at https://github.com/LostXine/LLaRA.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：视觉语言模型（VLM）已展现出强大的视觉理解、常识与推理能力，近期被用于生成机器人动作，形成视觉-语言-动作（VLA）模型。但将预训练 VLM 直接适配为机器人控制策略仍很困难，核心瓶颈是**机器人演示数据有限**，且机器人动作与视觉/语言表征之间存在鸿沟。
- **核心问题**：如何在少量机器人演示数据条件下，高效地把预训练 VLM 转化为可执行机器人操作的 VLA 策略，同时尽量保留 VLM 的泛化能力。
- **整体含义**：论文提出 **LLaRA（Large Language and Robotics Assistant）**，将机器人动作策略表述为“视觉-文本对话”，通过自动化数据构造把行为克隆（BC）数据转成指令微调数据，并用自监督辅助任务“增强/放大”有限演示数据的价值。其核心主张是：**数据构造与动作表示方式**（动作对齐到图像像素坐标）比单纯扩大模型或引入复杂动作头更关键。

## 2. 方法论

### 2.1 核心思想

- 借鉴 LLaVA 的视觉指令微调范式，把机器人控制建模为多轮/单轮视觉问答：输入当前图像、任务描述、历史动作，输出自然语言形式的动作。
- 动作不采用 RT-2/OpenVLA 式的离散化特殊 token，而是用**归一化 2D 图像坐标**和文本旋转角表示，使动作与图像像素空间直接对齐，便于预训练 VLM 迁移。
- 在基础指令数据之外，利用同一批轨迹自动生成六类辅助对话数据，以自监督方式增强空间、时序、动态理解。

### 2.2 关键技术细节

- **策略形式**：策略写作 \(\pi(a_t \mid s_t, a_h)\)，其中 \(s_t\) 包含当前视觉观察与任务描述，\(a_h\) 为历史动作。历史动作被加入查询，以增强单轮对话下的任务上下文理解。
- **动作文本化**：动作被写成类似“Pick up the object at `<b>(x,y)</b>`, rotate `<r>[r]</r>` degrees, and drop it at `<b>(x,y)</b>`”的格式；坐标归一化到 \([0,1]\)，旋转角以文本表示。推理时提取坐标与角度，再通过预定义标定映射到机器人动作空间。
- **多步规划、只执行第一步**：训练时模型被要求生成后续多步动作，但推理时只执行第一步，然后重新观察并查询，形成闭环。
- **inBC 数据构造**：将每个状态-动作对转换为对话样本；当前观测图像作为视觉输入，任务描述与历史动作作为用户指令，动作文本作为回答。
- **D-inBC 数据构造**：由于 LLaVA 类模型单图输入能力有限，参考图像不直接作为多图输入，而是先用目标检测把参考图转成文本描述（物体类别、中心坐标、宽高），再填入任务描述。主观测图像仍直接输入 VLM。
- **D-inBC(L) 变体**：用 Qwen2-VL-7B 生成参考图像的自然语言描述，去掉坐标数字；性能略低于结构化文本版 D-inBC。
- **六类辅助自监督任务**：
  - 物体定位（Localization）：给定物体，输出边界框中心与宽高。
  - 场景检测（Detection）：输出场景中所有物体的边界框列表。
  - 动作预测（Action Prediction）：给定前后两个状态描述，预测连接动作。
  - 未来预测（Future Prediction）：给定当前状态与动作，预测下一状态描述。
  - 空间关系（Spatial Relationship）：描述两物体相对方位、2D 中心距离与欧氏距离。
  - 时序关系（Temporal Relationship）：描述两时刻间物体相对位置变化。
- **模板与多样性**：每类辅助任务有标准指令模板，并用 GPT-4 改写为多种问法；答案由规则模板基于专家信息生成。辅助数据不需要额外动作标注。
- **训练设置**：从 LLaVA-1.5-7B 初始化，单阶段微调；更新 LLM 与投影层，冻结视觉编码器；余弦退火、warmup 0.03、最大学习率 \(2\times10^{-5}\)；VIMA-0.8k/8k 使用 batch size 32，VIMA-80k 使用 128；推理时贪心解码。

## 3. 实验设计

- **模拟环境与 benchmark**：
  - 使用 **VIMA-Bench**，包含 17 个桌面机器人操作任务，任务描述为多模态（文本+参考图像）。完整 VIMA 数据约 660k 专家轨迹，覆盖 13/17 任务。
  - 构造三个子集：**VIMA-0.8k、VIMA-8k、VIMA-80k**，并评估 L1–L3 难度；L4 因原数据中 sweeping 任务旋转信息记录异常未报告。
  - 评价指标为任务成功率；每个任务用 20 个随机种子评估。
- **真实机器人实验**：
  - 平台为 **xArm7 机械臂+夹爪+固定 RGB 相机**（Logitech C140），动作空间与简化 VIMA 一致：4 DoF 拾放位置+1 DoF 旋转；通过标定建立图像坐标到机器人动作的线性映射。
  - 主要任务：T1 将物体移入大碗；T2 将物体旋转指定角度；T3 将物体放到托盘上。物体为 10 种塑料玩具，测试物体不在训练集中。
  - 真实数据：收集 1,256 张图像，构造 **xArm-Det**（定位/检测）与 **xArm-Action**（旋转/叠放）两个域内指令数据集，各 2,447 条单轮对话。
  - 检测器：真实实验使用 **OWLv2**（ViT-base, patch 16）做 one-shot 检测。
- **对比方法**：
  - **RT-2 Style**：用特殊 token 表示量化动作。
  - **D-RT-2 Style**：RT-2 Style 加参考图检测文本。
  - **D-RT-2 Style (I)**：用特殊 token 表示图像坐标动作，是 LLaRA 动作表示的量化版本。
  - **VIMA**：官方最强模型，使用前视+顶视图像、660k 轨迹。
  - **GPT-4o**：零样本真实任务基线；另有 GPT-4o、Llama 3 70B、LLaVA-1.5/1.6 的 few-shot 对比。
- **实验协议**：
  - 模拟：不同数据规模、不同辅助数据组合、不同 epoch、检测器/Orcale 对比。
  - 真实：**zero-shot 泛化**、**真实数据微调（FT）**、**模拟+真实联合训练（JT）**。
  - 额外泛化：带干扰物、复杂任务改写、未见任务 T4，以及需要语义理解的 T5–T7。

## 4. 资源与算力

- 论文给出了训练超参数：LLaVA-1.5-7B、单阶段微调、冻结视觉编码器、学习率 \(2\times10^{-5}\)、batch size 32/128、余弦退火与 warmup 0.03 等。
- **未明确报告 GPU 型号、GPU 数量、总训练时长、能耗或总算力预算**。因此无法从论文中准确评估其训练成本与可复现算力需求。
- 真实实验硬件为 xArm7、Logitech C140 相机与 OWLv2 检测器，但这不是训练算力信息。

## 5. 实验数量与充分性

- **实验规模较大**：
  - 模拟端覆盖 VIMA-0.8k、8k、80k 及完整数据，多方法、多难度、20 随机种子。
  - 真实端覆盖 3 个主任务、3 种协议（ZS/FT/JT）、多种数据组合，并额外评估 T4–T7、干扰物、复杂改写。
  - 消融包括：辅助数据组合 A/B/C/D、辅助数据相对规模、训练 epoch 延长、动作历史、多步规划、多图输入、检测器类型（VLM 自检测/OD/Oracle）、推理 prompt、RT-2 Style 变体（2R、+Aux）、10% 动作失败鲁棒性。
  - 附录表 21–27 给出大量原始数值结果。
- **充分性评价**：
  - 覆盖模拟与真实、零样本/微调/联合训练、数据规模与辅助任务消融，整体较充分。
  - 作者专门用“更长训练 epoch”排除“辅助数据只是增加优化步数”的替代解释，较客观。
  - 但仍有局限：L4 未报告；真实每任务 20 episodes，统计波动与显著性检验未充分报告；真实任务数量、物体类别、场景多样性有限；部分对比使用 Oracle 检测，实际部署依赖检测器；未报告算力与训练成本。
- **公平性**：
  - 作者同时比较 RT-2 Style、D-RT-2 Style、D-RT-2 Style(I)，并指出 RT-2 Style 需要大量数据学习新 token 语义，低数据下劣势明显；也做了 RT-2 Style(2R) 与 +Aux 变体，较注意公平性。
  - 但 Oracle 检测与 OD 检测结果差异明显，需区分“上限分析”和“实际部署”结果；辅助数据配置选择也可能对 benchmark 有一定调优偏差。

## 6. 主要结论与发现

- **inBC/D-inBC 优于 RT-2 Style**：在模拟和真实低数据条件下，将动作表示为图像坐标自然语言比特殊 token 更易迁移；RT-2 Style 在数据有限时表现很差。
- **D-inBC 通常优于 inBC**：参考图像经检测转文本后提供更多任务信息；但依赖检测质量。
- **辅助数据在低数据下收益显著**：VIMA-0.8k/8k 上辅助数据明显提升成功率；在 VIMA-80k 等大数据下收益边际化，甚至可能干扰主任务，需要控制辅助数据比例。
- **模拟性能**：作者报告最佳模型 D-inBC + Aux(B) + Oracle 仅用 12% 数据达到 L1/L2/L3 = 90.0/88.1/79.2，优于 VIMA 的 80.7/81.9/77.9，且只使用前视图像。
- **真实性能**：
  - 零样本下 inBC 平均 36.6%，优于 GPT-4o 的 31.6%；辅助数据在零样本下可能因过拟合 VIMA 域而下降。
  - 真实数据微调后，D-inBC + Aux(C) + OD + xArm-Action 平均成功率达 **91.6%**，为表中最高。
  - 联合训练中 xArm-Det 通常比 xArm-Action 更有益，说明检测/定位信息对真实域适应重要。
- **泛化能力**：T1 带干扰物微调后达 75%；复杂改写 40%；未见任务 T4 为 20%；语义任务 T5/T6/T7 分别为 60/55/50%，而 RT-2 Style 均为 0。
- **设计消融**：动作历史与多步规划有效；多图直接输入会显著降低性能；检测器质量对 D-inBC 很关键；推理时 action prompt 选择影响不大；对 10% 动作失败有一定鲁棒性。
- **总体结论**：数据构造式视觉指令微调、动作-像素坐标对齐、自监督辅助数据，是在有限机器人演示下将 VLM 高效转为 VLA 的有效路径，并能保留一定语言与语义泛化能力。

## 7. 优点

- **数据构造自动化程度高**：从现有 BC 轨迹自动生成对话式指令数据，不需要人工标注对话。
- **动作表示简洁有效**：用图像坐标自然语言表示动作，不修改 VLM 架构、不引入新动作 token，降低预训练-微调分布差距，数据效率高。
- **自监督辅助任务设计系统**：六类任务覆盖定位、检测、动作、未来、空间、时序，且无需额外动作标签，能“放大”有限轨迹。
- **工程细节务实**：历史动作、多步规划只执行第一步、参考图检测转文本、推理闭环等设计贴合单图 VLM 限制。
- **实验较全面**：模拟+真实、零样本+微调+联合训练、多规模数据、多类消融、额外语义泛化任务，且开源代码/数据/模型。
- **对负面结果有讨论**：如多图输入下降、辅助数据在充足数据下可能干扰、D-inBC(L) 略差、零样本辅助数据过拟合等，分析较客观。

## 8. 不足与局限

- **单图 VLM 限制**：参考图像只能靠检测器转文本，依赖有限类别检测器（如 OWLv2），开放词汇与复杂参考图描述能力受限；直接多图输入性能显著下降。
- **参考图信息损失与噪声**：语言/检测描述难以精确表达某些关键视觉概念；论文也指出参考图与当前观测存在位置/颜色不一致等噪声。
- **2D-2D 映射限制**：依赖图像坐标到机器人动作的标定映射，适合固定相机、平面桌面任务；复杂 3D 运动、遮挡、动态场景与多视角场景扩展性有限。
- **真实实验覆盖有限**：固定相机、桌面拾放/旋转为主，物体集合仅 10 种玩具，每任务 20 episodes，统计显著性与方差报告不足；真实任务难度与开放环境复杂度仍有限。
- **L4 缺失**：因 VIMA 数据中 sweeping 任务旋转信息异常，未报告 L4，影响与 VIMA 的完整难度对比。
- **辅助数据使用需调参**：大数据下辅助数据收益边际化甚至可能干扰；辅助数据比例、组合配置在真实场景中需要仔细调节。
- **模型规模与语义理解有限**：使用 7B LLaVA-1.5，复杂语言理解任务（T5–T7）虽优于 RT-2 Style，但仍有混淆与失败。
- **算力与成本未报告**：缺少 GPU 型号、数量、训练时长，难以评估实际训练成本与可复现资源需求。
- **对比公平性需注意**：部分最佳结果使用 Oracle 检测，实际部署依赖 OD；GPT-4o 零样本对比虽作参考，但模型规模/训练数据差异大，不宜直接等同公平比较。

（完）
