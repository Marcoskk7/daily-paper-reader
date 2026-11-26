---
title: "Instant Policy: In-Context Imitation Learning via Graph Diffusion"
title_zh: Instant Policy：基于图扩散的上下文模仿学习
authors: "Vitalis Vosylius, Edward Johns"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/5692c7dbc4abcaa50f9ce609819212e5-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 8.0
evidence: 利用仿真中生成的伪示教轨迹作为合成训练数据
tldr: 针对机器人学习新任务通常需要大量示教的问题，提出Instant Policy，用图表示与扩散模型将上下文模仿学习建模为图生成问题，从而对示教、观测与动作进行结构化推理。方法的关键在于利用仿真中任意生成的伪示教轨迹作为近乎无限的合成训练数据。仿真与真实实验表明仅需一两次示教即可即时学会新任务，说明合成轨迹可有效支撑策略学习。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-je3gzisszc
canonical_id: "work:d540153f51156dc585edf495"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/5692c7dbc4abcaa50f9ce609819212e5-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/5692c7dbc4abcaa50f9ce609819212e5-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1510, \"height\": 472}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 491, \"height\": 711}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 433, \"height\": 577}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 574, \"height\": 576}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 1734, \"height\": 685}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 1000, \"height\": 403}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 1734, \"height\": 685}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 997, \"height\": 1000}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 433, \"height\": 577}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 736, \"height\": 922}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-013.webp\", \"caption\": \"\", \"page\": 4, \"index\": 13, \"width\": 1511, \"height\": 539}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-014.webp\", \"caption\": \"\", \"page\": 6, \"index\": 14, \"width\": 484, \"height\": 460}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-015.webp\", \"caption\": \"\", \"page\": 6, \"index\": 15, \"width\": 580, \"height\": 450}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-016.webp\", \"caption\": \"\", \"page\": 6, \"index\": 16, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-017.webp\", \"caption\": \"\", \"page\": 6, \"index\": 17, \"width\": 551, \"height\": 477}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-018.webp\", \"caption\": \"\", \"page\": 6, \"index\": 18, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 495, \"height\": 553}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 478, \"height\": 600}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-024.webp\", \"caption\": \"\", \"page\": 6, \"index\": 24, \"width\": 580, \"height\": 477}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-025.webp\", \"caption\": \"\", \"page\": 6, \"index\": 25, \"width\": 1024, \"height\": 768}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 1920, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 1920, \"height\": 390}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 496, \"height\": 503}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 249, \"height\": 1034}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-030.webp\", \"caption\": \"\", \"page\": 9, \"index\": 30, \"width\": 541, \"height\": 427}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-031.webp\", \"caption\": \"\", \"page\": 9, \"index\": 31, \"width\": 464, \"height\": 359}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-032.webp\", \"caption\": \"\", \"page\": 9, \"index\": 32, \"width\": 513, \"height\": 441}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-033.webp\", \"caption\": \"\", \"page\": 9, \"index\": 33, \"width\": 449, \"height\": 381}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-034.webp\", \"caption\": \"\", \"page\": 9, \"index\": 34, \"width\": 330, \"height\": 472}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-035.webp\", \"caption\": \"\", \"page\": 9, \"index\": 35, \"width\": 305, \"height\": 453}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-036.webp\", \"caption\": \"\", \"page\": 9, \"index\": 36, \"width\": 370, \"height\": 475}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-037.webp\", \"caption\": \"\", \"page\": 9, \"index\": 37, \"width\": 352, \"height\": 463}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-038.webp\", \"caption\": \"\", \"page\": 9, \"index\": 38, \"width\": 434, \"height\": 468}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-039.webp\", \"caption\": \"\", \"page\": 9, \"index\": 39, \"width\": 467, \"height\": 489}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-040.webp\", \"caption\": \"\", \"page\": 9, \"index\": 40, \"width\": 475, \"height\": 499}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-041.webp\", \"caption\": \"\", \"page\": 9, \"index\": 41, \"width\": 467, \"height\": 448}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-042.webp\", \"caption\": \"\", \"page\": 9, \"index\": 42, \"width\": 456, \"height\": 436}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-043.webp\", \"caption\": \"\", \"page\": 9, \"index\": 43, \"width\": 311, \"height\": 510}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-044.webp\", \"caption\": \"\", \"page\": 9, \"index\": 44, \"width\": 474, \"height\": 451}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-045.webp\", \"caption\": \"\", \"page\": 9, \"index\": 45, \"width\": 349, \"height\": 457}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-046.webp\", \"caption\": \"\", \"page\": 9, \"index\": 46, \"width\": 513, \"height\": 446}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-047.webp\", \"caption\": \"\", \"page\": 9, \"index\": 47, \"width\": 309, \"height\": 415}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-048.webp\", \"caption\": \"\", \"page\": 9, \"index\": 48, \"width\": 434, \"height\": 472}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-049.webp\", \"caption\": \"\", \"page\": 9, \"index\": 49, \"width\": 409, \"height\": 449}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-050.webp\", \"caption\": \"\", \"page\": 9, \"index\": 50, \"width\": 377, \"height\": 475}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-051.webp\", \"caption\": \"\", \"page\": 9, \"index\": 51, \"width\": 539, \"height\": 463}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-052.webp\", \"caption\": \"\", \"page\": 9, \"index\": 52, \"width\": 513, \"height\": 472}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-053.webp\", \"caption\": \"\", \"page\": 9, \"index\": 53, \"width\": 414, \"height\": 379}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-054.webp\", \"caption\": \"\", \"page\": 9, \"index\": 54, \"width\": 349, \"height\": 475}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-055.webp\", \"caption\": \"\", \"page\": 9, \"index\": 55, \"width\": 392, \"height\": 550}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-056.webp\", \"caption\": \"\", \"page\": 9, \"index\": 56, \"width\": 594, \"height\": 359}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-057.webp\", \"caption\": \"\", \"page\": 9, \"index\": 57, \"width\": 422, \"height\": 298}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-058.webp\", \"caption\": \"\", \"page\": 9, \"index\": 58, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-059.webp\", \"caption\": \"\", \"page\": 9, \"index\": 59, \"width\": 449, \"height\": 314}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-060.webp\", \"caption\": \"\", \"page\": 9, \"index\": 60, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-061.webp\", \"caption\": \"\", \"page\": 9, \"index\": 61, \"width\": 1000, \"height\": 471}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-062.webp\", \"caption\": \"\", \"page\": 9, \"index\": 62, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-063.webp\", \"caption\": \"\", \"page\": 9, \"index\": 63, \"width\": 1000, \"height\": 385}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-064.webp\", \"caption\": \"\", \"page\": 9, \"index\": 64, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-065.webp\", \"caption\": \"\", \"page\": 9, \"index\": 65, \"width\": 1000, \"height\": 458}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-066.webp\", \"caption\": \"\", \"page\": 9, \"index\": 66, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-067.webp\", \"caption\": \"\", \"page\": 9, \"index\": 67, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-068.webp\", \"caption\": \"\", \"page\": 9, \"index\": 68, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-069.webp\", \"caption\": \"\", \"page\": 9, \"index\": 69, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-070.webp\", \"caption\": \"\", \"page\": 9, \"index\": 70, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-071.webp\", \"caption\": \"\", \"page\": 14, \"index\": 71, \"width\": 849, \"height\": 992}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-072.webp\", \"caption\": \"\", \"page\": 14, \"index\": 72, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-073.webp\", \"caption\": \"\", \"page\": 14, \"index\": 73, \"width\": 1000, \"height\": 758}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-074.webp\", \"caption\": \"\", \"page\": 14, \"index\": 74, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-075.webp\", \"caption\": \"\", \"page\": 14, \"index\": 75, \"width\": 577, \"height\": 433}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-je3gzisszc/fig-076.webp\", \"caption\": \"\", \"page\": 15, \"index\": 76, \"width\": 1247, \"height\": 539}]"
motivation: 机器人学习新任务通常依赖大量示教，缺乏可扩展的训练数据来源。
method: 以图表示和扩散模型建模上下文模仿学习，并用仿真生成的伪示教轨迹训练。
result: 在仿真与真实环境中仅需一两次示教即可即时学会新任务。
conclusion: 证明仿真生成的合成轨迹可作为近乎无限的训练数据支撑策略学习。
---

## 摘要
受大型 Transformer 在上下文学习中所展现的惊人能力启发，上下文模仿学习（ICIL）为机器人领域提供了颇具前景的机会。我们提出 Instant Policy，它仅需一两个演示即可即时学习新任务，并通过两个关键组件实现 ICIL。首先，我们通过图表示引入归纳偏置，并将 ICIL 建模为使用学习到的扩散过程进行的图生成问题，从而能够对演示、观察和动作进行结构化推理。其次，我们表明，此类模型可以使用伪演示——在仿真中生成的任意轨迹——作为近乎无限的训练数据池进行训练。我们在仿真和真实环境中的实验表明，Instant Policy 能够快速学习各种日常机器人任务。我们还展示了它如何作为跨具身的基础，并实现对语言定义任务的零样本迁移。

## Abstract
Following the impressive capabilities of in-context learning with large transformers, In-Context Imitation Learning (ICIL) is a promising opportunity for robotics. We introduce Instant Policy, which learns new tasks instantly from just one or two demonstrations, achieving ICIL through two key components. First, we introduce inductive biases through a graph representation and model ICIL as a graph generation problem using a learned diffusion process, enabling structured reasoning over demonstrations, observations, and actions. Second, we show that such a model can be trained using pseudo-demonstrations – arbitrary trajectories generated in simulation – as a virtually infinite pool of training data. Our experiments, in both simulation and reality, show that Instant Policy enables rapid learning of various everyday robot tasks. We also show how it can serve as a foundation for cross-embodiment and zero-shot transfer to language-defined tasks.

---

## 论文详细总结（自动生成）

# Instant Policy：基于图扩散的上下文模仿学习——论文深入总结

## 1. 核心问题与整体含义（研究动机与背景）

- **研究背景**：当前机器人模仿学习（尤其是行为克隆 BC）通常需要为每个新任务采集数百甚至数千条演示，并进行数小时的网络训练，代价高、效率低。与此同时，语言与视觉领域的大模型已展现出**上下文学习（In-Context Learning, ICL）** 能力——给定少量测试时示例即可即时泛化，而无需更新权重。
- **核心问题**：能否将 ICL 引入机器人领域，实现**上下文模仿学习（ICIL）**——只给一两个演示，机器人就能立即学会并执行新任务？
- **两大挑战**：
  1. **数据有限**：机器人领域缺乏像语言/视觉那样海量且易得的数据，需要在 3D 观测与动作表示上引入合适的**归纳偏置**以高效学习。
  2. **数据采集昂贵**：需要一种可扩展、低成本的方式来生成训练数据。
- **整体含义**：论文提出 Instant Policy，将 ICIL 从“为每个任务训练专用策略”转变为“训练一个任务无关的、能解读上下文并即时行动的通用模型”，从而大幅降低新任务的学习成本，并探索跨具身迁移与语言零样本迁移等下游可能性。

## 2. 方法论

### 2.1 核心思想
将 ICIL 建模为一个**异构图上的扩散生成问题**：把演示（context）、当前点云观测与未来动作统一表达在同一个图空间中，用扩散模型学习图上的分布，推理时只对代表动作的节点进行去噪更新，从而隐式地对条件动作分布 $p(a \mid o_t, \mathcal{C})$ 采样。训练数据则来自仿真中程序化生成的**伪演示（pseudo-demonstrations）**。

### 2.2 问题形式化
- 动作 $a = (T_{EA} \in SE(3), a_g \in \{0,1\})$：末端执行器位移 + 夹爪开合二值命令。
- 观测 $o_t$：分割点云 $P_t$、末端位姿 $T_{WE}^t$、夹爪状态 $s_g^t$。
- 目标：学习分布 $p(a_{t:t+T} \mid o_t, \{(o_i^j, a_i^j)\}_{i=1}^{L}\}_{j=1}^{N})$，其中 $T$ 为预测时域、$L$ 为演示长度、$N$ 为演示数量。

### 2.3 图表示（关键技术细节）
- **局部图 $G_l^t$**：用最远点采样从点云取 $M=16$ 个点，经预训练（冻结）的**隐式占用网络**编码为几何特征 $\{F_i, p_i\}$；夹爪用末端执行器上 6 个关键点表示，特征拼接节点类型与夹爪状态；场景与夹爪节点间用有向边连接，边属性采用**正弦/余弦位置编码**（Nerf 式多频嵌入）以捕捉高频位置变化。
- **上下文图 $G_c$**：将多个局部图按时间序列交织，用红色边连接跨时间夹爪节点表示相对运动，用灰色边把所有演示夹爪节点连到当前夹爪节点以传播信息；边数随上下文长度**线性增长**，可处理任意数量与长度的演示。
- **动作图 $G_a$**：把动作“想象”为已执行后的局部图 $G_a^l(P_t, T_{WE}^t \times T_{EA}, a_g)$，并在当前与未来夹爪节点间加相对位移边，使观测与动作处于同一图空间。
- 最终图 $G(G_a^l(a), G_c(G_l^t, \{G_l^{1:L}\}_{1}^{N}))$ 聚合上下文与当前观测并传播至动作节点。

### 2.4 图扩散学习
- **前向过程**：按 DDPM 方式向动作加噪，噪声在 $SE(3)$ 的切空间（Logmap/Expmap）上施加：$q(G_k \mid G_{k-1}) = G(G_a^l(\mathcal{N}(a_k; \sqrt{1-\beta_k}a_{k-1}, \beta_k I), G_c))$。
- **反向过程**：参数化模型预测梯度场 $\varepsilon_\theta = [\nabla_p, \nabla_{a_g}]^T$，其中位置梯度被**解耦为中心平移 $\nabla \hat{p}_t$ 与绕中心旋转 $\nabla \hat{p}_r$**，避免平移/旋转量级失衡；损失为 $MSE(\varepsilon_k - \varepsilon_\theta(G_k))$。
- **网络结构**：三个异构图 Transformer（$\sigma, \phi, \psi$）顺序更新图的不同部分，每个 2 层、隐藏维 1024、16 头；使用异构权重（不同节点/边类型独立参数）与结构化注意力（式 3），保证内存与计算随上下文长度线性增长。
- **部署（推理）**：用 DDIM 更新（式 4），再由 SVD 从两组夹爪点云估计 $SE(3)$ 变换（式 5），逐步得到 $a_{k-1}$，重复 $K$ 步得到最终动作 $a_0$。

### 2.5 伪演示数据生成
- 在仿真中用 ShapeNet 物体随机布景，采样 2–6 个物体中心路径点构成伪任务，移动夹爪并在状态切换时附着/脱离物体，生成轨迹。
- **偏置采样**：约一半样本偏向抓取、拾放、开合等常见技能模式。
- **数据增强**：30% 轨迹加局部扰动以学习恢复行为；10% 样本翻转夹爪状态（否则策略不会重新抓取）。
- 关键洞察：ICIL 模型的权重编码的是“解读上下文”的通用能力而非具体任务策略，因此**无需保证轨迹动态/运动学可行**，理论上随机化足够时生成轨迹的凸包可覆盖测试任务。

## 3. 实验设计

### 3.1 场景与 Benchmark
- **仿真**：RLBench（Franka Emika Panda），24 个任务、每个 100 次 rollout，物体位姿随机化；对标准 RLBench 做了两处修改（仅用笛卡尔空间规划生成的演示；物体朝向限制在 $[-\pi/3, \pi/3]$）。
- **真实世界**：Sawyer 机器人 + Robotiq 2F-85 夹爪 + 两个 RealSense D415 相机，16 个日常任务、每个 10 次 rollout；分割用 SAM 初始化 + XMem++ 跟踪，演示用动觉示教。
- 默认设置：$N=2$ 条演示、$L=10$ 个路径点、预测 $T=8$ 个动作；训练时随机 1–5 条演示。

### 3.2 对比方法
- **BC-Z\***、**Vid2Robot\***、**GPT2\***（均适配点云输入、使用相同预训练编码器、参数量相近，并移除依赖语言标注的组件，故加星号）。

### 3.3 实验组设置
- 仿真主实验：仅伪演示（PD only）与伪演示 + 12 个任务的各 20 条演示（PD++）两种训练配置。
- 设计选择消融：动作参数化（解耦平移/旋转 vs. 四元数/轴角）、扩散模式（flow vs. 噪声 vs. 直接回归 vs. 无扩散）、预测时域、扩散步数、演示长度、演示数量。
- 缩放趋势：3 种模型规模（69M / 117M / 178M）× 多个训练步数，报告验证损失与成功率。
- 真实世界泛化：4 个任务 × 6 组物体（4 组用于演示、2 组用于测试），不同 $N$。
- 下游应用：跨具身（Mediapipe 人手关键点映射到夹爪）、模态迁移（语言 → 动作，Sentence-BERT 嵌入 + 对比学习）。

## 4. 资源与算力

- 文中明确说明：**单张 NVIDIA GeForce RTX 3080-ti**，训练 2.5M 优化步，**约 5 天**，之后 50K 步学习率冷却；使用 float16 精度与 torch compile 加速。
- 微调额外 100K 步（伪演示与新数据 50/50 混合）。
- 训练期间持续并行生成伪演示，约等效于 **700K 条唯一轨迹**。
- 未说明多卡并行或更大规模集群的使用情况。

## 5. 实验数量与充分性

- **规模**：仿真 24 任务 × 100 rollout（2400 次）+ 真实 16 任务 × 10 rollout（160 次）；另加消融（6 类设计选择 + 若干未成功尝试）、缩放曲线（3 模型规模）、新颖物体泛化（4 任务 × 6 物体组 × 5 rollout）、跨具身与语言迁移的定性实验。
- **充分性**：覆盖面较广——同时包含仿真与真实、定量与定性、主实验与消融、下游应用与失败案例分析（附录 G），并附有“未成功的尝试”（附录 H），信息透明度较高。
- **公平性**：基线经过适配以使用相同点云编码器、参数量相近，并剥离语言标注依赖，比较条件相对公平；但基线为作者自行复现（非原论文官方实现），且真实实验中 IP 额外用 5 个任务做了共微调，可能引入一定有利偏差。
- **客观性**：报告了失败案例与任务间差异（如 Open Microwave 仅 0.23/0.56），未只呈现有利结果；但新颖物体泛化等部分样本量较小（每物体组 5 次 rollout），统计显著性有限。

## 6. 主要结论与发现

1. **伪演示是 ICIL 的有效且近乎无限的数据来源**：仅用伪演示训练，所有方法都能在简单任务上取得非零成功率；加入少量真实域演示（PD++）可显著提升性能（IP 平均 0.71 → 0.97 见任务 / 0.82 未见任务）。
2. **图表示 + 扩散显著优于基线**：仿真平均成功率 IP 0.71（PD only）vs. 基线 0.34–0.38；PD++ 下 0.97 / 0.82 vs. 0.31–0.65；真实世界 88.75% vs. 34–41%。
3. **设计选择影响巨大**：解耦平移/旋转（+15%）、flow 预测（+5%）、多动作预测（+16%）均有增益；去掉扩散性能骤降（−29%）。
4. **推理灵活性**：仅 2 步去噪即可获得不错性能；演示长度需足够密集（仅给终点效果差）；$N=2$ 通常足够消歧，但**新颖几何泛化需要更多演示**（$N=4$ 时平均 90%）。
5. **可扩展性**：验证损失随训练步数与模型容量（69M → 117M → 178M）持续下降；成功率随规模提升但会平台化，提示需要更多样化的数据。
6. **涌现能力**：模型从未在上下文中见过不同几何的物体，却能对新颖物体几何泛化（注意力可视化显示其能追踪任务阶段并聚合相关信息）。
7. **下游可行性**：人手演示可迁移到机器人（简单任务接近动觉示教）；通过瓶颈表示 + 小规模语言标注数据可实现语言零样本任务执行。

## 7. 优点

- **表示设计精巧**：异构图统一表达演示、观测与动作，边数随上下文线性增长，兼顾表达力与可扩展性；正弦/余弦位置编码与冻结占用网络编码器提供了良好的 3D 归纳偏置。
- **扩散建模有针对性**：在 $SE(3)$ 切空间加噪、解耦平移与旋转梯度、SVD 提取位姿变换，针对机器人动作的几何特性做了细致处理。
- **数据范式有启发性**：论证了 ICIL 模型权重编码的是“解读上下文”的通用能力，因而可用任意但语义一致的伪演示训练，把数据瓶颈转化为算力瓶颈。
- **实验扎实且诚实**：仿真 + 真实、定量 + 定性、含失败模式与“未成功尝试”附录，注意力可视化提供可解释性证据。
- **下游延展性强**：跨具身与语言模态迁移展示了瓶颈表示的复用价值。

## 8. 不足与局限

- **感知假设较强**：依赖分割点云，且点云无颜色/语义信息；真实实验中最常见失败即分割错误（遮挡、混入机器人或桌面点）。
- **任务范围受限**：聚焦短时域、满足马尔可夫假设的任务；不处理碰撞避免，不提供全构型空间端到端控制；对极低容差或富接触动力学任务精度不足。
- **对演示质量敏感**：演示的平滑性、方向清晰度与下采样方式显著影响性能；不一致演示会导致策略停滞或振荡。
- **泛化能力有限且部分“虚高”**：新颖几何泛化是涌现行为，部分任务（如 Mug on Plate）成功更多依赖任务容差而非真正泛化；跨具身依赖手工映射，复杂任务受限；语言迁移存在动作正确但作用位置错误的问题。
- **实验覆盖与统计**：真实实验每任务仅 10 次 rollout，新颖物体实验每组仅 5 次，样本量偏小；基线为自行复现而非官方实现；IP 在真实实验中额外做了共微调，比较条件并非完全对等。
- **效率与部署**：训练需单卡约 5 天、2.5M 步，推理需多步去噪 + SVD，实时性与算力门槛值得关注；未报告推理延迟数据。
- **可复现性**：大量依赖自建伪演示生成管线与预训练占用网络，复现成本较高。

（完）
