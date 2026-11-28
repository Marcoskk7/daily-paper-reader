---
title: "EnerVerse: Envisioning Embodied Future Space for Robotics Manipulation"
title_zh: EnerVerse：为机器人操作构想具身未来空间
authors: "Siyuan Huang, Liliang Chen, Pengfei Zhou, Shengcong Chen, Yue Liao, Zhengkai Jiang, Yue Hu, Peng Gao, Hongsheng Li, Maoqing Yao, Guanghui Ren"
date: 2025-09-18
pdf: "https://papers.neurips.cc/paper_files/paper/2025/file/360052c2c6d0c8ec24c476d43236ab25-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 9.0
evidence: 生成式机器人模型及其数据引擎EnerVerse-D生成机器人数据
tldr: 针对机器人操作中具身空间建模与数据稀缺问题，提出EnerVerse生成式机器人基础模型，采用分块自回归视频扩散从指令预测未来具身空间，并用多视角视频表示与稀疏上下文记忆支持长期推理。其EnerVerse-D数据引擎结合生成建模与4D高斯泼溅构建自增强数据回路，缩小仿真到现实差距。最终通过策略头将4D世界表示转化为物理动作，为机器人数据生成与世界建模提供统一框架。
source: NeurIPS-2025-Accepted
selection_source: topic_research
id: openreview-neurips-2025-igtjrqfght
canonical_id: "work:1fc9acb418ae420eb89d1f2a"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://papers.neurips.cc/paper_files/paper/2025/file/360052c2c6d0c8ec24c476d43236ab25-Paper-Conference.pdf"
official_link: "https://papers.neurips.cc/paper_files/paper/2025/hash/360052c2c6d0c8ec24c476d43236ab25-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 488, \"height\": 416}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 473, \"height\": 432}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-005.webp\", \"caption\": \"\", \"page\": 4, \"index\": 5, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 650, \"height\": 695}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-008.webp\", \"caption\": \"\", \"page\": 4, \"index\": 8, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-009.webp\", \"caption\": \"\", \"page\": 4, \"index\": 9, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 694, \"height\": 434}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-014.webp\", \"caption\": \"\", \"page\": 7, \"index\": 14, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-015.webp\", \"caption\": \"\", \"page\": 7, \"index\": 15, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-016.webp\", \"caption\": \"\", \"page\": 7, \"index\": 16, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-017.webp\", \"caption\": \"\", \"page\": 7, \"index\": 17, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-018.webp\", \"caption\": \"\", \"page\": 7, \"index\": 18, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-019.webp\", \"caption\": \"\", \"page\": 7, \"index\": 19, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-020.webp\", \"caption\": \"\", \"page\": 7, \"index\": 20, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-021.webp\", \"caption\": \"\", \"page\": 7, \"index\": 21, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-022.webp\", \"caption\": \"\", \"page\": 7, \"index\": 22, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-023.webp\", \"caption\": \"\", \"page\": 7, \"index\": 23, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-024.webp\", \"caption\": \"\", \"page\": 7, \"index\": 24, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-025.webp\", \"caption\": \"\", \"page\": 7, \"index\": 25, \"width\": 480, \"height\": 384}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-026.webp\", \"caption\": \"\", \"page\": 7, \"index\": 26, \"width\": 2048, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-027.webp\", \"caption\": \"\", \"page\": 7, \"index\": 27, \"width\": 2048, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-028.webp\", \"caption\": \"\", \"page\": 7, \"index\": 28, \"width\": 2048, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-029.webp\", \"caption\": \"\", \"page\": 7, \"index\": 29, \"width\": 1536, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-030.webp\", \"caption\": \"\", \"page\": 7, \"index\": 30, \"width\": 1536, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-031.webp\", \"caption\": \"\", \"page\": 7, \"index\": 31, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-032.webp\", \"caption\": \"\", \"page\": 7, \"index\": 32, \"width\": 1536, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-033.webp\", \"caption\": \"\", \"page\": 8, \"index\": 33, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-034.webp\", \"caption\": \"\", \"page\": 8, \"index\": 34, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-035.webp\", \"caption\": \"\", \"page\": 8, \"index\": 35, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-036.webp\", \"caption\": \"\", \"page\": 8, \"index\": 36, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-037.webp\", \"caption\": \"\", \"page\": 8, \"index\": 37, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-038.webp\", \"caption\": \"\", \"page\": 8, \"index\": 38, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-039.webp\", \"caption\": \"\", \"page\": 8, \"index\": 39, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-040.webp\", \"caption\": \"\", \"page\": 8, \"index\": 40, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-041.webp\", \"caption\": \"\", \"page\": 8, \"index\": 41, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-042.webp\", \"caption\": \"\", \"page\": 8, \"index\": 42, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-043.webp\", \"caption\": \"\", \"page\": 8, \"index\": 43, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-044.webp\", \"caption\": \"\", \"page\": 22, \"index\": 44, \"width\": 1071, \"height\": 1428}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-045.webp\", \"caption\": \"\", \"page\": 22, \"index\": 45, \"width\": 960, \"height\": 540}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-046.webp\", \"caption\": \"\", \"page\": 23, \"index\": 46, \"width\": 1536, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-047.webp\", \"caption\": \"\", \"page\": 23, \"index\": 47, \"width\": 1536, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-048.webp\", \"caption\": \"\", \"page\": 24, \"index\": 48, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-049.webp\", \"caption\": \"\", \"page\": 24, \"index\": 49, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-050.webp\", \"caption\": \"\", \"page\": 24, \"index\": 50, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-051.webp\", \"caption\": \"\", \"page\": 24, \"index\": 51, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-052.webp\", \"caption\": \"\", \"page\": 24, \"index\": 52, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-053.webp\", \"caption\": \"\", \"page\": 24, \"index\": 53, \"width\": 512, \"height\": 320}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-054.webp\", \"caption\": \"\", \"page\": 25, \"index\": 54, \"width\": 1162, \"height\": 1185}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-055.webp\", \"caption\": \"\", \"page\": 25, \"index\": 55, \"width\": 1162, \"height\": 1185}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-056.webp\", \"caption\": \"\", \"page\": 25, \"index\": 56, \"width\": 1162, \"height\": 1185}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-057.webp\", \"caption\": \"\", \"page\": 25, \"index\": 57, \"width\": 1162, \"height\": 1185}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-058.webp\", \"caption\": \"\", \"page\": 25, \"index\": 58, \"width\": 1162, \"height\": 1185}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-059.webp\", \"caption\": \"\", \"page\": 26, \"index\": 59, \"width\": 557, \"height\": 615}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-060.webp\", \"caption\": \"\", \"page\": 26, \"index\": 60, \"width\": 557, \"height\": 615}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-061.webp\", \"caption\": \"\", \"page\": 27, \"index\": 61, \"width\": 634, \"height\": 474}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-062.webp\", \"caption\": \"\", \"page\": 27, \"index\": 62, \"width\": 631, \"height\": 466}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-063.webp\", \"caption\": \"\", \"page\": 27, \"index\": 63, \"width\": 629, \"height\": 472}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-064.webp\", \"caption\": \"\", \"page\": 27, \"index\": 64, \"width\": 628, \"height\": 472}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-065.webp\", \"caption\": \"\", \"page\": 28, \"index\": 65, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-066.webp\", \"caption\": \"\", \"page\": 28, \"index\": 66, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-067.webp\", \"caption\": \"\", \"page\": 28, \"index\": 67, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-068.webp\", \"caption\": \"\", \"page\": 28, \"index\": 68, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-069.webp\", \"caption\": \"\", \"page\": 28, \"index\": 69, \"width\": 640, \"height\": 480}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-igtjrqfght/fig-070.webp\", \"caption\": \"\", \"page\": 28, \"index\": 70, \"width\": 640, \"height\": 480}]"
motivation: 机器人操作缺乏可解释的具身空间建模与可扩展的机器人数据来源。
method: 用分块自回归视频扩散预测未来具身空间，并以生成建模结合4D高斯泼溅构建数据引擎。
result: 形成自增强数据回路，缩小仿真到现实差距，并可将4D表示转为可执行动作。
conclusion: 为机器人操作提供生成式世界建模与机器人数据生成的统一框架。
paper_media_checked: true
reading_section: deep
---

## 摘要
我们提出 EnerVerse，一种构建并解释具身空间的生成式机器人基础模型。EnerVerse 采用分块自回归视频扩散框架，根据指令预测未来的具身空间，并通过稀疏上下文记忆增强长期推理能力。为对 3D 机器人世界建模，我们采用多视角视频表示，提供丰富视角以应对运动歧义和 3D grounding 等挑战。此外，EnerVerse-D 是一种将生成式建模与 4D Gaussian Splatting 相结合的数据引擎流程，形成自我强化的数据闭环，以缩小仿真到现实的差距。借助这些创新，EnerVerse 通过策略头（EnerVerse-A）将 4D 世界表示转化为物理动作，在仿真和真实世界任务中均取得最先进性能。为提升效率，EnerVerse-A 复用第一个去噪步骤的特征并预测动作块，在单块 RTX 4090 上每 8 步动作块约耗时 280 ms。更多视频演示和数据集样本可在我们的项目页面中找到。

## Abstract
We introduce EnerVerse,  a generative robotics foundation model that constructs and interprets embodied spaces. EnerVerse employs a chunk-wise autoregressive video diffusion framework to predict future embodied spaces from instructions, enhanced by a sparse context memory for long-term reasoning. To model the 3D robotics world, we adopt a multi-view video representation, providing rich perspectives to address challenges like motion ambiguity and 3D grounding. Additionally, EnerVerse-D, a data engine pipeline combining generative modeling with 4D Gaussian Splatting, forms a self-reinforcing data loop to reduce the sim-to-real gap. Leveraging these innovations, EnerVerse  translates 4D world representations into physical actions via a policy head (EnerVerse-A), achieving state-of-the-art performance in both simulation and real-world tasks. For efficiency, EnerVerse-A reuses features from the first denoising step and predicts action chunks, achieving about 280 ms per 8-step action chunk on a single RTX 4090. Further video demos, dataset samples could be found in our project page.

---

## 论文详细总结（自动生成）

# EnerVerse 论文结构化总结

## 1. 核心问题与研究动机

- **背景**：视频生成模型展现出强大的时空想象能力，能够根据指令预测未来帧；机器人操作同样需要根据语言指令预测未来动作，二者共享“未来空间预测”这一原则。
- **核心问题**：现有工作（如 AVID、GR-2、VidMan）多是把通用视频生成模型简单微调到机器人数据上，忽视了通用模型表示空间与“三维、时序互联”的机器人环境之间的巨大差距，导致动作策略预测不准。
- **关键挑战**：
  - 单视角视频难以恢复准确 3D 结构、处理遮挡，而增加相机又带来硬件成本、I/O 带宽与系统复杂度；
  - 精确标定的多相机+动作数据采集昂贵；仿真数据虽多但存在显著 Sim2Real gap；
  - 长序列自回归生成易崩溃，难以支撑长程任务推理。
- **整体含义**：论文提出 **EnerVerse**，一个“构建并解释具身未来空间”的生成式机器人基础模型，试图把视频生成、4D 场景重建、数据引擎与动作策略统一到一个框架中，实现“预测未来空间 → 转化为物理动作”的闭环。

## 2. 方法论

### 2.1 核心思想
- 将未来具身空间的最小单位定义为 **chunk（块）**，用**分块自回归视频扩散**反复预测下一个 chunk，逐步扩展未来空间；再通过策略头把 4D 世界表示翻译为动作。
- 整体由三部分组成：**EnerVerse-G**（多视角视频生成）、**EnerVerse-A**（动作策略头）、**EnerVerse-D**（4DGS 数据引擎）。

### 2.2 分块自回归扩散（Next Chunk Diffusion）
- 观测帧与渲染帧经冻结 VAE 编码为 latent，目标是在文本 prompt $c$ 与观测 $o^{1:K}_t$ 条件下生成预测 latent $z^{1:M}_t$，即建模 $p_\theta(z^{1:M}_t \mid c, o^{1:K}_t)$。
- 训练目标为噪声预测 MSE；采用 **v-prediction**：$v_t = \alpha_t \epsilon_t - \sigma_t x_0$，其中 $\alpha_t=\sqrt{\bar\alpha_t}$、$\sigma_t=\sqrt{1-\alpha_t^2}$。
- 推理时把新生成的去噪帧作为下一轮干净输入，迭代直到检测到 **EoS（End-of-Sequence）帧**——通过计算各帧 latent 与 EoS 的 L1 距离并设阈值实现。
- 文本由冻结 T5 编码后经 MLP 投影；不同子数据集使用**域嵌入**（与 diffusion timestep embedding 融合）缓解异构数据冲突。

### 2.3 稀疏上下文记忆（Sparse Memory）
- 训练时**不用连续帧**作干净上下文，而是**稀疏随机采样**干净帧；约 80% 帧可被丢弃而不损失训练效果。
- 作用：利用视频冗余、提升对 OOD/协变量偏移的鲁棒性、避免自回归模型崩溃，理论上支持无限长序列生成；同时节省显存与计算。
- 推理时干净帧来自观测/渲染帧，并采用**滑动窗口**保证过渡平滑。

### 2.4 多视角扩散生成器块
- 将单视角扩散扩展为多视角：输入 m 视角观测，直接预测未来多视角 latent。
- **Ray Direction Map**：把相机内外参编码为逐视角射线方向图，与图像 latent 按通道拼接，使表示具备视角感知能力。
- **跨视角注意力**：在 view 维度上对对应空间位置做 attention 建模几何一致性；**空间注意力**保持 pixel-to-ray 对齐；**时间注意力**捕捉场景动态。
- 预训练阶段用仿真器提供真值相机参数，真实视频用相对机器人基座估计的外参；推理时若有深度，可对观测帧做 **depth-warp** 合成辅助渲染视角，以贴近多视角训练条件。
- 关键论点：多视角预训练带来的 3D 先验，即使**单相机部署**也能受益。

### 2.5 EnerVerse-D 数据引擎（4DGS 数据飞轮）
- 在 4D 基础模型预训练后，微调其接受**稀疏多视角输入**：m 个视角中至少 n≪m 个有完整观测序列，这些视角**跳过加噪**、以干净 latent 作条件；缺失视角走标准加噪-去噪流程。
- 用观测+生成的多视角视频及其位姿做 **4D Gaussian Splatting** 重建，渲染到目标视角得到几何一致的高保真帧；渲染帧可重新加噪回灌生成器，再进入下一轮 4DGS 优化，形成迭代降噪闭环；积累真实多视角 episode 后继续微调生成器。

### 2.6 EnerVerse-A 策略头
- 从 UNet 主干 **middle block、第一个（最噪）去噪步**提取视觉 latent $E$，兼顾计算效率与任务相关信息；该特征在动作去噪各步间**缓存复用**。
- 动作头为 DiT blocks + 线性投影（共 190M 参数），采用 DDPM 式训练：$a^0 \leftarrow f_\theta(c,o_t,a^k,k)=h_\theta(E,a^k,k)$，最小化去噪 MSE；推理从 $a^K$ 迭代去噪到 $a^0$。
- 预测**动作块**（chunk），每步 7 维：delta position (x,y,z)、rotation (roll,pitch,yaw)、gripper openness。
- 视觉按视角/帧解码，但策略条件通过 $E$ 在空间维度取均值实现**视角聚合**。

## 3. 实验设计

### 3.1 数据与场景
- **预训练数据**（异构具身数据集）：RT-1（3.7M 帧/87K episodes）、Language Table（7.0M/442K）、Bridge（2.0M/25K）、RoboTurk（72K/1.9K）、ManiSkill（4.0M/30K，仿真）、Isaac Sim 自建多视角数据（3.0M 帧/40K episodes，8 任务，自我中心+8 第三视角）。正文 3.1 还提到 Taco-Play，但附录统计未列出，数据统计存在小不一致。
- **视频生成评测**：RT-1 数据集，生成 200 条不同长度视频，指标 PSNR、FVD，并做机器人专家用户研究（语义准确性、帧一致性、运动连续性）。
- **策略评测 benchmark**：
  - **LIBERO**：Spatial / Object / Goal / Long 四个 suite，各 10 任务、50 人类演示，每任务 50 rollouts、3 个随机种子平均；
  - **CALVIN**：ABC→D 协议，指标为连续完成 5 个子任务的成功序列长度；
  - **真实世界**：方块精确放置（9 个格位）、透明塑料物体分拣、水果分拣。
- **数据引擎评测**：Isaac Sim“arrange workpieces”任务，50 条生成 episode，2 名盲评专家评估幻觉。

### 3.2 对比方法
- 视频生成：DynamiCrafter + FreeNoise（DC-FN）。
- LIBERO：Diffusion Policy、Octo、OpenVLA、MDT、MAIL（含 2×S-RGB 版本）。
- CALVIN：RoboFlamingo、GR-1、3D Diffuser Actor、SUSIE。
- 真实世界：OpenVLA。
- 消融：无/有稀疏记忆、四种训练策略（从头训练、DC 预训练初始化、一阶段联合训练、两阶段微调）、单 RGB vs 加 1/2 个渲染视角、单视角视频模型+DP 头 vs 4D 版本、OOD 纹理变化、attention map 分析。

## 4. 资源与算力

- **训练**：以 LIBERO-Spatial 单 S-RGB 为例，视频生成适配阶段需 **8×A100 约 20 小时**，动作学习阶段再加 **约 12 小时**；未给出全部预训练（多数据集、多视角）的总算力/总 GPU 时。
- **推理**：
  - 视频生成单视角约 **12 GB** 显存，三视角约 **13.5 GB**；单个视频 chunk 每视角约 **20 秒**；
  - 动作推理单 S-RGB 约 **10.6 GB**，三视角约 **12 GB**；单个 8 步动作块约 **300 ms**（摘要称单 RTX 4090 上约 280 ms）。
- **模型规模**：基座 DynamiCrafter 1.4B、策略头 190M、冻结 VAE 83.7M。
- **说明**：论文只披露了单个微调案例的算力，**预训练总算力、数据引擎 4DGS 优化的开销未明确报告**。

## 5. 实验数量与充分性

- **实验组数**：大致包括 1 组视频生成定量+用户研究、1 组多视角生成定性、LIBERO 四 suite 主实验、CALVIN 主实验、约 5 组消融（稀疏记忆、训练策略、渲染视角、3D vs 4D、OOD 鲁棒性）、1 组 attention 可解释性分析、3 个真实世界任务、1 组数据引擎消融，整体覆盖面较广（生成质量、策略性能、数据引擎、仿真+真实）。
- **充分性**：
  - 优点是多维度交叉验证（视频指标、用户研究、仿真 benchmark、真实机器人、OOD、可视化分析），消融针对性强。
  - 但作者在 checklist 中承认**因预训练成本高未重复实验、未报告误差棒/置信区间**，仅策略评估用多随机种子；视频生成只对比了 DC-FN 一个 baseline；用户研究人数与评分细节未披露；真实世界每格位仅执行 5 次；数据引擎仅 50 条 episode、2 名专家，统计效力有限。
- **客观与公平性**：
  - CALVIN 中作者**在新任务开始时故意不重置 memory**，使自身模型处于更不利条件，体现了较诚实的评测态度；
  - 部分 baseline 结果直接引用原论文而非统一复现，存在训练/评测配置不完全对齐的风险；
  - OOD 实验中 OpenVLA 大幅掉点（88.4→64.9），而本文模型几乎不掉，但两者预训练数据与适配方式不同，比较并非严格受控；
  - 真实世界指令跟随弱于 OpenVLA，作者也如实报告，未选择性隐藏。

## 6. 主要结论与发现

- **分块自回归 + 稀疏记忆**能稳定生成长序列、避免模型崩溃；稀疏记忆对长程策略至关重要：LIBERO-Long 从 **30.8 提升到 73**。
- **多视角预训练提供有效 3D 先验**：即使只用单 RGB，EnerVerse-A 在 LIBERO 平均 **84.1**，超过 MAIL（81.5）、OpenVLA（76.5）等；加 1/2 个渲染视角进一步提升到 **85.5 / 88.5**。
- **4D 表示优于纯 2D 视频先验**：DynamiCrafter+DP 仅 79.0，EnerVerse-A 达 92.1（LIBERO-Spatial）。
- **两阶段训练最优**：从头训练不收敛；DC 预训练初始化 79；一阶段联合训练 86.3；两阶段微调 92.1，说明视频生成任务能反哺策略学习。
- **视频生成质量**：PSNR 26.1 vs 25.42、FVD 404.65 vs 445.94，运动连续性 90 vs 80，且能预测 EOS、支持长任务；语义准确性持平（97），帧一致性略低（89 vs 92）。
- **CALVIN** 上平均序列长度 3.00，具竞争力但不及 3D Diffuser（3.27）。
- **真实世界**：抓取 1.0 vs OpenVLA 0.89、放置 0.89 vs 0.61，但指令跟随 0.78 vs 0.96（作者归因于 CLIP 文本编码器弱于 LLM）。
- **数据引擎有效**：引入 4DGS 使自遮挡场景下的生成幻觉**降低约 40%**。
- **效率**：复用首个去噪步特征使动作推理约 280–300 ms/8 步 chunk，具备一定实时性。

## 7. 优点

- **框架统一性强**：把“未来空间生成—4D 重建—数据合成—动作预测”串成闭环，EnerVerse-G/A/D 分工清晰。
- **稀疏记忆设计简洁有效**：无需复杂记忆模块，仅靠稀疏采样即同时获得鲁棒性、长序列能力与算力节省，消融证据充分（30.8→73 的提升非常显著）。
- **多视角预训练 + 单相机部署的巧思**：用 ray direction map 与跨视角注意力注入 3D 先验，推理时用 depth-warp 渲染辅助视角，规避多相机硬件成本，且实验证明单 RGB 已 SOTA。
- **数据飞轮思路有实用价值**：生成模型补全缺失视角、4DGS 提供几何约束反向抑制生成幻觉，形成自增强循环，并用盲评量化幻觉下降 40%。
- **工程效率考虑周到**：复用首个去噪步特征、缓存 latent、动作块预测，使策略推理可在单卡运行。
- **评测较诚实**：明确声明“不主张像素质量与控制成功的单调关系”；CALVIN 不重置 memory；如实报告指令跟随弱于 OpenVLA；报告 OOD 与失败格位。
- **可解释性尝试**：attention map 显示早期决策步依赖稀疏记忆、后期转向生成未来空间，为“生成预训练如何帮助策略”提供了初步证据。

## 8. 不足与局限

- **生成伪影仍存在**：复杂动力学、可变形物体（如折布）会出现表面穿透、跳变；作者承认物理知识（运动学/动力学）注入仍是难题。
- **域差距明显**：预训练模型直接在 LIBERO 上生成会场景崩溃，若跳过 LIBERO 视频生成适配，策略从 93.2 掉到 85，说明对目标域生成适配有较强依赖。
- **渲染视角位姿启发式**：固定绕 Z 轴 ±30°，非最优，作者提出未来可引入 Next-Best-View。
- **机制理解不足**：动作空间与视觉空间如何对齐仅有初步 attention 分析，缺乏系统性解释。
- **统计严谨性不足**：无误差棒/置信区间，预训练仅单次运行；用户研究、真实世界（每格 5 次）、数据引擎（50 episodes、2 专家）样本量偏小，结论稳健性受限。
- **baseline 覆盖有限**：视频生成仅对比 DC-FN；部分 baseline 数值引用他文，未统一复现，公平性存在不确定性。
- **真实世界任务范围窄**：限于桌面 pick-and-place/分拣，未覆盖灵巧操作、移动操作、多机器人或动态环境；且在动作空间边界格位 (3,2)(3,3) 完全失败。
- **语言理解偏弱**：CLIP 文本编码器导致指令跟随明显弱于基于 LLM 的 OpenVLA，限制复杂语言指令场景。
- **算力门槛与实时性**：单 suite 微调即需 8×A100 约 32 小时，视频生成 20 s/chunk，难以满足高实时闭环控制；预训练与 4DGS 优化开销未完整披露。
- **复现性受限**：checklist 明确代码/数据暂未开放；依赖 Isaac Sim 自建多视角数据与相机标定/深度信息，外部复现成本高。
- **潜在偏差风险**：多视角训练数据以仿真为主，真实场景外参为估计值，可能引入几何误差；OOD 实验仅改变纹理，未覆盖光照、物体形状、布局等更广泛分布偏移。

（完）
