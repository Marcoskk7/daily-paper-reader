---
title: "RoboScape: Physics-informed Embodied World Model"
title_zh: RoboScape：物理信息驱动的具身世界模型
authors: "Yu Shang, Xin Zhang, Yinzhou Tang, Lei Jin, Chen Gao, Wei Wu, Yong Li"
date: 2025-09-18
pdf: "https://papers.neurips.cc/paper_files/paper/2025/file/5c1ff00b27ba052039bb41531236baac-Paper-Conference.pdf"
tags: ["query:robot-data"]
score: 8.0
evidence: 物理感知世界模型生成逼真机器人视频以缓解数据稀缺
tldr: 具身世界模型可生成机器人视频以缓解数据稀缺，但现有模型缺乏物理感知，难以刻画接触丰富的三维几何与运动动态。作者提出RoboScape，联合学习RGB视频生成与物理知识，引入时序深度预测增强三维几何一致性，并用关键点动力学学习隐式编码运动规律。该模型生成更符合物理的机器人视频，为具身数据生成与机器人学习提供了高质量合成数据来源。
source: NeurIPS-2025-Accepted
selection_source: topic_research
id: openreview-neurips-2025-wbzcbbrq3w
canonical_id: "work:6ca0b63d31192f7f52007d6a"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://papers.neurips.cc/paper_files/paper/2025/file/5c1ff00b27ba052039bb41531236baac-Paper-Conference.pdf"
official_link: "https://papers.neurips.cc/paper_files/paper/2025/hash/5c1ff00b27ba052039bb41531236baac-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 764, \"height\": 360}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 833, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 832, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 833, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 833, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-006.webp\", \"caption\": \"\", \"page\": 3, \"index\": 6, \"width\": 382, \"height\": 360}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-007.webp\", \"caption\": \"\", \"page\": 3, \"index\": 7, \"width\": 723, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-008.webp\", \"caption\": \"\", \"page\": 3, \"index\": 8, \"width\": 723, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-009.webp\", \"caption\": \"\", \"page\": 3, \"index\": 9, \"width\": 722, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-010.webp\", \"caption\": \"\", \"page\": 3, \"index\": 10, \"width\": 1330, \"height\": 1408}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-011.webp\", \"caption\": \"\", \"page\": 3, \"index\": 11, \"width\": 665, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-012.webp\", \"caption\": \"\", \"page\": 3, \"index\": 12, \"width\": 665, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-013.webp\", \"caption\": \"\", \"page\": 3, \"index\": 13, \"width\": 1330, \"height\": 1408}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-014.webp\", \"caption\": \"\", \"page\": 3, \"index\": 14, \"width\": 384, \"height\": 360}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-015.webp\", \"caption\": \"\", \"page\": 3, \"index\": 15, \"width\": 665, \"height\": 704}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-016.webp\", \"caption\": \"\", \"page\": 4, \"index\": 16, \"width\": 361, \"height\": 343}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-017.webp\", \"caption\": \"\", \"page\": 4, \"index\": 17, \"width\": 588, \"height\": 349}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-018.webp\", \"caption\": \"\", \"page\": 4, \"index\": 18, \"width\": 355, \"height\": 363}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-019.webp\", \"caption\": \"\", \"page\": 6, \"index\": 19, \"width\": 2103, \"height\": 209}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-020.webp\", \"caption\": \"\", \"page\": 6, \"index\": 20, \"width\": 2103, \"height\": 209}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-021.webp\", \"caption\": \"\", \"page\": 6, \"index\": 21, \"width\": 2105, \"height\": 210}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-022.webp\", \"caption\": \"\", \"page\": 6, \"index\": 22, \"width\": 2105, \"height\": 210}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-023.webp\", \"caption\": \"\", \"page\": 6, \"index\": 23, \"width\": 2103, \"height\": 218}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-024.webp\", \"caption\": \"\", \"page\": 6, \"index\": 24, \"width\": 2103, \"height\": 209}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-025.webp\", \"caption\": \"\", \"page\": 9, \"index\": 25, \"width\": 1870, \"height\": 215}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-026.webp\", \"caption\": \"\", \"page\": 9, \"index\": 26, \"width\": 1866, \"height\": 210}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-027.webp\", \"caption\": \"\", \"page\": 9, \"index\": 27, \"width\": 1866, \"height\": 208}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-028.webp\", \"caption\": \"\", \"page\": 9, \"index\": 28, \"width\": 1870, \"height\": 206}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-029.webp\", \"caption\": \"\", \"page\": 24, \"index\": 29, \"width\": 2212, \"height\": 520}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-030.webp\", \"caption\": \"\", \"page\": 24, \"index\": 30, \"width\": 2212, \"height\": 948}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-031.webp\", \"caption\": \"\", \"page\": 24, \"index\": 31, \"width\": 2104, \"height\": 213}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-032.webp\", \"caption\": \"\", \"page\": 24, \"index\": 32, \"width\": 2104, \"height\": 208}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-033.webp\", \"caption\": \"\", \"page\": 24, \"index\": 33, \"width\": 2105, \"height\": 209}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-034.webp\", \"caption\": \"\", \"page\": 24, \"index\": 34, \"width\": 2105, \"height\": 197}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-035.webp\", \"caption\": \"\", \"page\": 24, \"index\": 35, \"width\": 2107, \"height\": 214}, {\"url\": \"assets/figures/openreview/openreview-neurips-2025-wbzcbbrq3w/fig-036.webp\", \"caption\": \"\", \"page\": 24, \"index\": 36, \"width\": 2104, \"height\": 206}]"
motivation: 现有具身世界模型缺乏物理感知，生成的接触丰富机器人视频不够真实。
method: 提出统一物理感知世界模型，联合学习RGB视频生成与时序深度预测、关键点动力学。
result: 模型在三维几何一致性与运动动态建模上更优，生成更真实的机器人视频。
conclusion: 为缓解具身数据稀缺提供了物理一致的视频生成与合成数据方案。
---

## 摘要
世界模型已成为具身智能不可或缺的工具，作为强大的模拟器，能够生成逼真的机器人视频，同时应对关键的数据稀缺挑战。然而，当前的具身世界模型在物理感知方面表现有限，尤其是在建模三维几何和运动动力学方面，导致在接触丰富的机器人场景中生成不真实的视频。本文提出 RoboScape，一种统一的物理信息驱动世界模型，在集成框架内联合学习 RGB 视频生成和物理知识。我们引入两个关键的物理信息联合训练任务：时序深度预测，可增强视频渲染中的三维几何一致性；以及关键点动力学学习，可隐式编码物理属性（例如物体形状和材料特性），同时改进复杂运动建模。大量实验表明，RoboScape 能够在多样化的机器人场景中生成具有更优视觉保真度和物理合理性的视频。我们进一步通过下游应用验证其实用性，包括利用生成数据进行机器人策略训练和策略评估。我们的工作为构建高效的物理信息驱动世界模型以推进具身智能研究提供了新见解。代码和演示见：https://github.com/tsinghua-fib-lab/RoboScape。

## Abstract
World models have become indispensable tools for embodied intelligence, serving as powerful simulators capable of generating realistic robotic videos while addressing critical data scarcity challenges. However, current embodied world models exhibit limited physical awareness, particularly in modeling 3D geometry and motion dynamics, resulting in unrealistic video generation for contact-rich robotic scenarios. In this paper, we present RoboScape, a unified physics-informed world model that jointly learns RGB video generation and physics knowledge within an integrated framework. We introduce two key physics-informed joint training tasks: temporal depth prediction that enhances 3D geometric consistency in video rendering, and keypoint dynamics learning that implicitly encodes physical properties (e.g., object shape and material characteristics) while improving complex motion modeling. Extensive experiments demonstrate that RoboScape generates videos with superior visual fidelity and physical plausibility across diverse robotic scenarios. We further validate its practical utility through downstream applications including robotic policy training with generated data and policy evaluation. Our work provides new insights for building efficient physics-informed world models to advance embodied intelligence research. Our code and demos are available at: https://github.com/tsinghua-fib-lab/RoboScape.

---

## 论文详细总结（自动生成）

# RoboScape：物理信息驱动的具身世界模型 —— 论文结构化总结

## 1. 核心问题与研究动机

- **背景**：机器人学习受限于真实数据采集成本高（依赖遥操作演示），世界模型被视为缓解数据稀缺的关键手段——它根据历史观测与动作预测未来帧，可作为可扩展的仿真环境与数据生成器。
- **核心问题**：现有具身世界模型（IRASim、iVideoGPT、Genie、CogVideoX 等）的训练目标基本只优化 RGB 像素，缺乏物理意识：
  - 三维几何不一致（空间结构漂移）；
  - 运动动力学不合理，尤其在**接触丰富、含可变形物体**（如布料）的操纵场景中出现物体形变失真、运动不连续等伪影；
  - 这些物理不一致会直接损害由其数据训练出的策略的有效性。
- **根因判断**：模型过度依赖视觉 token 拟合，未注入物理知识。
- **既有物理注入路线及其局限**（作者归纳为三类）：
  1. **物理先验正则**（局部刚性、旋转相似性约束于 GS 特征/点云）——局限于人体运动、刚体等窄领域；
  2. **物理仿真器蒸馏**（用仿真器产生运动信号/语义图作条件）——级联管线带来过高计算复杂度；
  3. **材质场建模**——多为物体级建模，难扩展到场景级生成。
- **论文主张**：在**世界模型内部**通过多任务联合训练隐式注入物理知识，避免重量级外部模型级联，同时兼顾视觉保真度与物理合理性。

## 2. 方法论

### 2.1 问题形式化
- 学习动力学函数 \(o_{t+1}\sim f_\theta(o_{t+1}\mid o_{1:t},a_{1:t})\)，其中 \(o\) 为 RGB 帧，\(a\in\mathbb{R}^k\) 为连续动作向量（机器人末端位置、末端朝向、执行器位置拼接）。

### 2.2 数据管线（带物理先验标注）
- 基于 AgiBotWorld-Beta 构建多模态具身数据集，包含四步：
  - **物理属性标注**：用 Video Depth Anything 生成深度序列；用 SpatialTracker 采样关键点并跟踪轨迹。
  - **视频切片**：TransNetV2 做镜头边界检测，Intern-VL 生成动作语义，保证片段属性归一、运动连续、单一动作语义。
  - **片段过滤**：FlowNet 剔除运动不清晰/混乱片段；Intern-VL 标注关键帧并剔除与关键帧无明确关系的帧。
  - **片段分类**：按动作难度（Level1–3）与场景（厨房/办公室/商店/工业/房间）重组，支持课程学习（由易到难）。

### 2.3 模型架构
- **视频/深度 token 化**：MAGVIT-2 将 RGB 帧压缩为离散 latent token \(s_{1:T}\)（空间下采样因子 \(\alpha\)，通道维 \(D\)）；深度图转为三通道 RGB 格式后用同一 tokenizer 得到 \(z_{1:T}\)。
- **双分支共自回归 Transformer（DCT）**：RGB 分支与深度分支各含 32 个时空 Transformer（ST-Transformer）块；时间注意力用因果掩码保证生成因果性，空间注意力为双向以建模全上下文。
  - 每步预测：\(\hat s_t=F_{RGB}(s_{1:t-1}\oplus c_{1:t-1}\oplus e_{1:t-1})\)，\(\hat z_t=F_{Depth}(z_{1:t-1}\oplus c_{1:t-1}\oplus e_{1:t-1})\)，其中 \(c\) 为动作嵌入（机器人动作编码器 \(E_a\)），\(e\) 为位置嵌入；采用简单加性融合以兼顾控制效果与效率。
- **跨分支特征融合（几何一致性增强）**：在第 \(l\) 个 ST 块，把深度分支中间特征经可学习线性投影 \(W^l\) 后加性注入 RGB 分支：\(h^l_{RGB}\leftarrow h^l_{RGB}+W^l(h^l_{depth})\)，形成层级式“深度反馈”。

### 2.4 关键点动力学学习（隐式材质理解）
- **动机**：材质属性（刚性/弹性）无法仅靠 RGB 像素拟合学到，而物理引擎昂贵且场景受限；作者假设“接触驱动的关键点动态自监督跟踪”可隐式编码材质。
- **自适应采样**：不做分割掩码，而是按运动幅度 \(M_i=\sum_{t=1}^{T-1}\lVert p_i^{t+1}-p_i^t\rVert_2\) 从 \(N_0\) 个稠密关键点中选 top-\(K\) 最活跃点。
- **关键点一致性损失**：把各帧关键点处的预测 token 对齐到首帧：\(\mathcal{L}_{Keypoint}=\frac{1}{(T-1)K}\sum_i\sum_{t\ge2}\lVert \hat s_t(p_i^t)-\hat s_1(p_i^1)\rVert_2^2\)。
- **关键点引导注意力**：观察到高动态区域 token 误差更大，构造时空注意力图 \(A_{t,x,y}=\gamma\)（若落在关键点轨迹上）否则为 1，得到加权损失 \(\mathcal{L}_{Attention}=-\sum_t A_t\odot s_t\log p(\hat s_t)\)。

### 2.5 联合训练目标
- \(\mathcal{L}=\mathcal{L}_{RGB}+\lambda_1\mathcal{L}_{Depth}+\lambda_2\mathcal{L}_{Keypoint}+\lambda_3\mathcal{L}_{Attention}\)，其中 \(\mathcal{L}_{RGB},\mathcal{L}_{Depth}\) 为 token 级交叉熵。
- 超参：\(\lambda_1=1,\ \lambda_2=0.01,\ \lambda_3=1,\ \gamma=5\)。

## 3. 实验设计

- **数据**：从 AgiBotWorld-Beta 抽取 50,000 条视频，覆盖 147 个任务、72 种技能；约 **6.5M 训练片段 / 1.2K 测试片段**；片段为 16 帧、2Hz 采样。
- **评测维度与指标**（6 项）：
  - 外观保真：LPIPS↓、PSNR↑；
  - 几何一致性：AbsRel↓、\(\delta_1\)↑、\(\delta_2\)↑（相对深度误差与阈值精度）；
  - 动作可控性：\(\Delta\)PSNR↑（对动作条件的输出敏感度）。
- **对比基线**：具身世界模型 IRASim、iVideoGPT；通用世界模型 Genie（基于开源复现）、CogVideoX。因部分新工作（如 Aether、Tesseract）未开源训练代码而未直接比较。
- **消融**：完整模型 / w/o depth / w/o keypoint / w/o both。
- **规模实验**：模型规模 RoboScape-S(34M)/M(131M)/L(544M)；数据规模 1,000K / 3,000K / 6,000K 片段。
- **下游应用一：合成数据训练策略**
  - Robomimic **Lift** 任务 + Diffusion Policy（10k 步），合成数据 50→200 条，与“仅真实数据 200 条”对比；
  - **LIBERO**（Spatial/Object/Goal/10 四个子集）+ \(\pi_0\)，先用 200 条真实数据预热，再逐步加入 200→800 条合成数据。
- **下游应用二：作为策略评估器**
  - 在 Robomimic Lift 上用 200 条轨迹训练 DP，每 250 epoch 存一个 checkpoint 至收敛；分别在真实仿真器与各世界模型中各跑 100 次；由参与者在**随机、盲测、无模型标识**条件下人工判定成功与否；计算与真值仿真器的 Pearson 相关与 \(R^2\)。
- **补充实验（附录）**：借用 Physics-IQ 的 4 项物理正确性指标（Spatial IoU、Spatiotemporal IoU、Weighted Spatial IoU、MSE）；用 IRASim/CogVideoX 生成的合成数据训练 \(\pi_0\) 的横向对比（各 800 条）。

## 4. 资源与算力

- **明确给出**：训练使用 **32 张 NVIDIA A800-SXM4-80GB**，训练 **5 个 epoch**，耗时约 **24 小时**；推理时以首帧为条件自回归预测后续 15 帧。
- **未明确给出**：模型规模缩放实验（S/M/L）、数据规模实验（1K/3K/6K）、基线复现/微调、策略训练（DP、\(\pi_0\)）与人工评测等所需的额外算力总量未报告；也未说明推理成本（每帧延迟、显存占用）与训练总能耗。

## 5. 实验数量与充分性评估

- **实验组数概览**：
  1. 主对比：5 个方法 × 6 指标 × 5 次独立重复（报告均值±标准差）；
  2. 消融：4 种配置 × 6 指标 × 5 次重复；
  3. 模型缩放：3 个规模 × 6 指标；
  4. 数据缩放：3 个数据量 × 6 指标；
  5. 策略学习：DP 4 个数据量档 + 真实基线；\(\pi_0\) 4 个数据量档 × 4 个 LIBERO 子集 + 真实基线；
  6. 策略评估：3 个世界模型 × 多 checkpoint 的成功率相关性（含人工盲评 100 runs）；
  7. 附录：物理正确性 4 指标 × 4 模型；合成数据横向对比 4 模型 × 4 子集；
  8. 大量定性可视化（主结果、消融对比、Robomimic/LIBERO 生成数据、成功/失败案例）。
- **充分性**：覆盖“生成质量—数据可用性—策略评估”三个层面，含缩放律与消融，且报告多次重复的误差棒，整体较为完整；附录补充物理正确性与基线合成数据对比，回应了“是否只是视觉更好”的质疑。
- **客观/公平性上的注意点**：
  - 消融结果**并非单调**：w/o depth 的 LPIPS(0.126)/PSNR(21.885) 略优于完整模型，w/o keypoint 的 AbsRel(0.346)/\(\delta_1\)(0.637) 也更好，但 \(\Delta\)PSNR 显著下降（2.953 vs 3.442）。这说明指标间存在权衡，作者以“几何/可控性”解释，但**未给出统计显著性检验**，部分差异（如 LPIPS 0.126 vs 0.128）可能落在噪声范围内。
  - 策略评估采用人工主观判定，虽有盲法与随机化，但**未报告评判者数量、一致性（如 Cohen's kappa）**。
  - 策略学习实验中合成数据的动作与首帧直接取自原始数据集，属于较有利的设定；与基线世界模型的合成数据对比只在附录、且仅 \(\pi_0\)/LIBERO 一个场景。
  - 部分强基线（Aether、Tesseract）因代码不可得被排除，比较范围有限。

## 6. 主要结论与发现

- **生成质量全面领先**：RoboScape 在 6 项指标上均优于 IRASim、iVideoGPT、Genie、CogVideoX（LPIPS 0.128、PSNR 21.730、AbsRel 0.378、\(\delta_1\) 0.608、\(\delta_2\) 0.814、\(\Delta\)PSNR 3.442），实现视觉保真与几何精度的更优平衡（对比之下 CogVideoX 画质尚可但动作跟随差，两个具身基线长时生成运动建模弱）。
- **两个物理任务互补**：时序深度主要维护运动物体的几何一致性；关键点动力学对视觉保真与动作可控性更关键；缺失任一都会导致可测退化（定性上分别表现为几何扭曲与不自然运动）。
- **缩放律成立**：模型从 34M→544M，6 项指标单调改善；数据从 1M→6M 片段提升视觉质量与动作可控性，但几何指标提升有限甚至轻微下降——作者解释为小数据下模型对条件输入末帧过拟合，虚高了几何分数而非真正学到时序动态。
- **合成数据可用**：Robomimic Lift 上仅用生成数据训练 DP 可达 91%（真实数据 92%）；LIBERO 上 \(\pi_0\) 平均成功率随合成数据从 66.6% 升至 **79.1%**，超过仅用真实数据的 65.2%，并优于 IRASim(64.8%)、CogVideoX(69.8%) 生成的合成数据。
- **可作策略评估器**：与真值仿真器成功率的 Pearson 相关达 **0.953**、\(R^2=0.908\)，而 IRASim(-0.134)、iVideoGPT(-0.195) 基本无相关。
- **物理正确性（附录）**：Spatial IoU 0.7573、Spatiotemporal IoU 0.4454、Weighted Spatial IoU 0.7023、MSE 0.0184，均优于基线。

## 7. 优点与亮点

- **方法层面**：
  - 将物理知识“内化”为**辅助自监督任务**，避免仿真器级联带来的计算与工程负担，训练/推理管线简洁、易扩展。
  - 双分支**层级式跨分支特征注入**（而非仅输出级联合），让深度特征真正约束 RGB 渲染，缓解以往 RGB-深度联合建模中“几何提升、保真下降”的权衡。
  - **无需分割掩码**的自适应 top-K 关键点采样（以运动幅度为依据）简洁有效；关键点一致性 + 关键点引导注意力构成“隐式材质/形变建模”，避免显式材质场。
  - 因果时序注意力 + 双向空间注意力的 ST-Transformer 设计兼顾生成因果性与上下文建模，推理效率优于扩散类方案。
- **数据与工程层面**：构建了完整可复用的机器人数据清洗/切片/过滤/难度分级管线，并借助现成模型（Video Depth Anything、SpatialTracker、TransNetV2、Intern-VL、FlowNet）自动标注物理先验，具可迁移性。
- **实验层面**：
  - 同时从“生成质量—数据效用—策略评估”三条链路验证价值，超出多数世界模型论文只报视频指标的惯例；
  - 报告 5 次重复的均值±方差，并给出模型/数据双缩放律；
  - 策略评估采用随机盲评 + 与真值仿真器的相关性量化，设计较严谨；
  - 附录主动补充物理正确性基准与基线合成数据对比，增强说服力。

## 8. 不足与局限

- **物理覆盖不完整**（作者自述）：仅约束几何（深度）与运动学（关键点动态），**未建模力/接触动力学**；“关键点动态隐式编码材质”是经验假设，**缺乏理论保证**。
- **长时程能力受限**：推理仅支持 **48 帧** rollout，长任务（如完整叠衣）累积误差会导致物理不合理结果。
- **具身泛化有限**：验证仅限单臂/双臂操纵，四足、人形等因缺少高质量多域数据未覆盖。
- **评测偏差风险**：
  - 深度与关键点标注依赖现成模型（Video Depth Anything、SpatialTracker），其误差会成为“物理先验”的上限与偏置源，论文未量化该噪声影响；
  - 策略评估依赖人工主观判定，未报告评判者规模与一致性指标；
  - 消融中若干指标差异很小且方向不一致，缺少显著性检验，“两个模块均必要”的结论主要靠 \(\Delta\)PSNR 与定性图支撑；
  - 数据缩放中几何指标反常下降的解释（末帧过拟合）为事后推测，未做直接验证。
- **公平比较的限制**：部分先进基线因代码不可用被排除；Genie 使用第三方复现实现；基线仅在其原设定/微调设定下比较，未统一训练数据规模与算力预算。
- **算力与可复现性披露不完整**：仅报告主模型训练（32×A800、约 24 小时、5 epoch），缩放实验、基线复现、策略训练与评测的算力未披露；优化器、学习率、batch size 等关键训练细节正文缺失（称在附录/代码中）。
- **应用限制**：合成数据训练仍依赖真实动作序列与首帧观测，且主要在仿真基准（Robomimic、LIBERO）上验证，**尚未在真实机器人上闭环测试**（作者列为未来工作）；高保真生成也带来 deepfake/安全场景误用的潜在风险，作者建议以伪造检测与异常检测缓解。

（完）
