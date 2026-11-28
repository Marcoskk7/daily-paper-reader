---
title: Data Augmentation for Instruction Following Policies via Trajectory Segmentation
title_zh: 基于轨迹分割的指令遵循策略数据增强
authors: "Niklas Hoepner, Ilaria Tiddi, Herke van Hoof"
date: 2025-04-11
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/33892/36047"
tags: ["query:robot-data"]
score: 8.0
evidence: 指令跟随策略的数据增强
tldr: 可指令智能体受限于指令与轨迹配对数据稀缺，而大量未标注游玩轨迹可被利用。本文在半监督设置下研究从游玩轨迹中提取带标签片段的方法，针对片段长度变化提出相应分割方案，以增强小规模标注的指令-轨迹数据集。增强后的数据用于下游模仿学习，提升了指令跟随策略的性能。工作为机器人数据增强与数据集扩展提供了实用方法。
source: AAAI-2025-Accepted
selection_source: topic_research
id: aaai-2025-33892
canonical_id: "work:a313f773d3942923ee6405f1"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 机器人或游戏中指令-轨迹配对数据有限，但存在大量未标注的游玩轨迹。
method: 在半监督设置下从游玩轨迹中提取带标签片段，提出方法处理片段长度变化以增强小规模标注数据。
result: 增强后的数据提升下游模仿学习指令跟随策略性能。
conclusion: 轨迹分割数据增强可缓解指令跟随策略的数据稀缺问题。
paper_media_checked: true
reading_section: deep
---

## 摘要
在机器人或游戏领域，可接受指令的智能体的可扩展性往往受到有限的指令与智能体轨迹配对数据的制约。然而，通常可以获得包含各种智能体行为序列（游玩轨迹）的大规模未标注轨迹数据集。在半监督设置下，我们探索从游玩轨迹中提取带标签片段的方法。目标是通过增强小型指令-轨迹对标注数据集，来提升下游通过模仿学习训练的指令遵循策略的性能。假设片段长度变化较小，最近的视频分割方法可以有效地提取带标签片段。为解决片段长度的约束，我们提出游玩分割（Play Segmentation, PS），一种概率模型，能够在仅使用单个指令片段训练的情况下，找到扩展子片段的最大可能分割。我们在游戏环境和模拟机器人夹爪设置中的结果强调了分割的重要性；随机采样的片段会降低性能，而纳入来自 PS 的带标签片段可将策略性能提升至使用两倍标注数据训练的策略水平。

## Abstract
The scalability of instructable agents in robotics or gaming is often hindered by limited data that pairs instructions with agent trajectories. However, large datasets of unannotated trajectories containing sequences of various agent behaviour (play trajectories) are often available. In a semi-supervised setup, we explore methods to extract labelled segments from play trajectories. The goal is to augment a small annotated dataset of instruction-trajectory pairs to improve the performance of an instruction-following policy trained downstream via imitation learning. Assuming little variation in segment length, recent video segmentation methods can effectively extract labelled segments. To address the constraint of segment length, we propose Play Segmentation (PS), a probabilistic model that finds maximum likely segmentations of extended subsegments, while only being trained on individual instruction segments. Our results in a game environment and a simulated robotic gripper setting underscore the importance of segmentation; randomly sampled segments diminish performance, while incorporating labelled segments from PS improves policy performance to the level of a policy trained on twice the amount of labelled data.

---

## 论文详细总结（自动生成）

# 论文总结：基于轨迹分割的指令遵循策略数据增强

## 1. 核心问题与整体含义

- **研究动机**：机器人或游戏中的可指令智能体需要大量“自然语言指令—智能体轨迹”配对数据，但这类标注数据获取成本高、规模有限。
- **可利用资源**：现实中常存在大量未标注的“游玩轨迹”（play trajectories），其中包含智能体执行多种行为的连续序列，但缺少逐段指令标签。
- **核心问题**：如何在半监督设置下，从小规模已标注指令—轨迹数据中学习，并从大规模未标注游玩轨迹中提取与具体指令对齐的带标签片段，用于增强下游模仿学习策略。
- **整体含义**：论文将“轨迹分割”视为一种数据增强手段，试图缓解指令遵循策略的数据瓶颈；同时指出随机采样片段可能包含不完整或多个指令，错误标签会损害策略性能，因此分割质量至关重要。

## 2. 方法论

### 2.1 问题设定

- 给定小型标注数据集 \(D_{ann}=(\tau_k,d^k_{T_k})_{k=1}^N\)，其中 \(\tau\) 为自然语言指令，\(d_T=(o_0,a_0,\dots,o_T)\) 为轨迹。
- 给定大型未标注游玩轨迹数据集 \(D_{unann}=(d^{k}_{T'_k})_{k=1}^M\)，通常 \(T_k \ll T'_k\)。
- 分割表示为 \(\alpha_{0:T-1}\in\{0,1\}^T\)，\(\alpha_i=1\) 表示一个片段在时刻 \(i\) 结束；带标签分割轨迹为 \((d_T,\alpha_{0:T-1},\tau_{1:K})\)，满足 \(\sum_t \alpha_t=K\)。
- 目标：从游玩轨迹中抽取带标签片段，扩充 \(D_{ann}\)，再训练下游指令遵循策略。

### 2.2 基线方法与视频分割适配

- **随机片段**：从游玩轨迹中随机采样窗口，长度在标注片段的最小/最大长度间均匀采样，再用标注数据训练的标签模型打标签。缺点是窗口边界很可能不对应完整指令，产生分布外样本。
- **UnLoc 适配**：将 UnLoc 的 action segmentation 变体用于帧级指令分类。CLIP 编码观测和指令，指令嵌入拼接到观测序列末端，自注意力输出每帧指令标签 logit。训练时在标注片段周围采样窗口，将额外帧标为 background；推理时裁剪 background 帧。计算复杂度随指令集合大小 \(|\zeta|\) 增长。
- **TriDet 适配**：将 TriDet 的时序动作定位能力用于预测扩大窗口中的动作起止边界和类别。训练时在标注片段周围采样扩大窗口；推理时从游玩轨迹采样随机窗口，由 TriDet 直接输出边界和类别。复杂度为 \(O(1)\)。
- 二者共同限制：假设存在一个窗口尺寸能以较高概率恰好覆盖一条指令的起止；若指令长度差异大，大窗口可能包含多条短指令，小窗口可能漏掉长指令。

### 2.3 Play Segmentation（PS）

- **核心思想**：建立一个条件概率模型，对给定观测序列的分割进行建模；模型只需在单个指令片段上训练，但可推广到较长游玩轨迹的分割。
- **概率分解**：
  \[
  p(\tau_{1:K},\alpha_{0:T-1}|o_{0:T})
  =p_{\theta LM}(\tau_{1:K}|\alpha_{0:T-1},o_{0:T})\cdot p_{\theta Seg}(\alpha_{0:T-1}|o_{0:T})
  \]
  并进一步分解为每段标签预测和每时刻“是否结束”的分割预测：
  \[
  \prod_{k=1}^K p_{\theta LM}(\tau_k|o_{\alpha(k):\alpha(k+1)})
  \prod_{t=0}^{T-1}p_{\theta Seg}(\alpha_t|o_{\gamma(\alpha_{0:t}):t+1})
  \]
  其中 \(\alpha(k)\) 表示第 \(k\) 段起点，\(\gamma(\alpha_{0:t})\) 表示最近一次片段结束时刻。
- **负样本构造**：标注数据只含正片段，因此对每个正片段 \((o_{t_0:t_1},\alpha=1)\) 构造负样本：
  - 左右平移：\((o_{t_0:t_1\pm k_1},\alpha=0)\)、\((o_{t_0-k_2:t_1},\alpha=0)\)；
  - 双侧扩展：\((o_{t_0-k_3:t_1+k_4},\alpha=0)\)；
  - 整体右移/左移：\((o_{t_0+k_5:t_1+k_5},\alpha=0)\)、\((o_{t_0-k_6:t_1-k_6},\alpha=0)\)。
  平移量从 \(\{t_{\min},\dots,t_{\max}\}\) 采样，作为超参数。
- **训练损失**：正样本同时训练标签模型和分割模型，负样本只训练分割模型：
  \[
  \mathcal{L}=
  \mathbb{E}_{s\sim D_{ann}}[\log p_{\theta LM}(\tau|o_{t_0:t_1})+\log p_{\theta Seg}(1|o_{t_0:t_1})]
  +\mathbb{E}_{s'\sim D^{aug}_{ann}}[\log p_{\theta Seg}(0|o_{t_0:t_1})]
  \]
  两个模型共享参数但使用不同预测头。
- **推理**：求最大可能分割
  \[
  \alpha^*=\arg\max_{\alpha}p_{\theta Seg}(\alpha|o_{0:T})
  \]
  使用动态规划/类似 Hidden Semi-Markov Model 的 Viterbi 递归求解，复杂度为 \(O(T^3)\)。
- **长轨迹处理**：由于三次复杂度，不能直接对完整长轨迹做 DP，而是在大小为 \(\omega\) 的窗口上分割。第一个窗口从 \(t=0\) 开始；若最后一个片段在窗口末端结束概率 \(>0.5\)，下一窗口起点为 \(\omega\)，否则为当前最后片段起点 \(t_k\)。

### 2.4 复杂度对比

- UnLoc：约 \(O(|\zeta|)\) 次神经函数评估，需对每个可能指令处理片段。
- TriDet：约 \(O(1)\)。
- PS：约 \(O(T^3)\)，分割时计算成本最高。

## 3. 实验设计

### 3.1 数据集与场景

- **BabyAI（GoTo 环境，7 个干扰物）**：
  - 网格环境，智能体需导航到指令描述的对象；3 种对象类型、6 种颜色，64×64 RGB 观测，4 维离散动作。
  - 由 bot 生成演示；游玩轨迹通过每完成当前任务后采样新目标生成，每条序列包含 10 个任务，长度 11–71 步。
  - 评估：25 步内完成任务百分比，512 个 episode；策略通过模仿学习训练。
- **CALVIN**：
  - 模拟 7-DOF Franka Emika Panda 机械臂桌面操作环境，含 34 类任务。
  - 游玩轨迹长度 1674–30838 步，单条指令片段长度约 32–64 步；策略输入静态相机和夹爪相机图像。
  - 评估：每条序列含 5 条指令，统计首次失败前完成指令数，1000 条序列平均；策略用多上下文模仿学习（MCIL）训练。

### 3.2 Benchmark 与对比方法

- **下游 benchmark**：增强数据后训练的指令遵循策略性能。
  - BabyAI：任务成功率/准确率。
  - CALVIN：平均完成指令序列长度。
- **对比条件**：
  - GT-100%、GT-50%、GT-25%、GT-10%：不同标注数据量。
  - GT-Relabel：用标签模型对留出标注片段重新打标签后加入。
  - Random-Relabel：随机采样片段并打标签。
  - UnLoc、TriDet：适配的视频分割方法。
  - PS：论文提出的 Play Segmentation。
- **分割质量评估（BabyAI）**：precision、recall、F1、标签准确率；并分析片段长度分布、标签分布及任务增益相关性。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、数量、训练时长、总计算量等算力细节。
- 仅致谢中提到使用了荷兰国家 e-infrastructure，并获得 SURF Cooperative 的 grant no. EINF-6630 支持。
- 代码已开源：`https://github.com/NikeHop/PlaySegmentation-AAAI2025`。
- 因此无法从论文中判断实验的绝对算力成本，只能确认使用了国家高性能计算基础设施。

## 5. 实验数量与充分性

- **主要实验规模**：
  - BabyAI：约 9 个主要条件（GT-100、GT-Relabel、GT-50、GT-25、GT-10、Random-Relabel、UnLoc、TriDet、PS），结果平均 over 8 seeds。
  - CALVIN：约 9 个主要条件，结果平均 over 4 seeds。
  - 另有分割质量表（PS/UnLoc/TriDet 的 precision、label accuracy 等）、片段长度分布图、标签分布图、任务增益与新增样本数相关性图，以及不同标注比例下的数据量曲线。
- **充分性**：
  - 覆盖两个差异较大的环境：网格游戏环境与模拟机械臂操作环境；包含多标注比例、随机基线、GT 重标注基线和两种视频分割方法，整体较系统。
  - 多随机种子平均，使用相同起始标注 split 和相同增强目标数量，公平性较好。
  - BabyAI 有真值可评估分割质量；CALVIN 无逐段真值，只能通过置信过滤和下游性能间接评估。
- **不足**：
  - 未系统消融 PS 的负样本类型、平移范围 \(t_{\min}/t_{\max}\)、窗口大小 \(\omega\)、DP 窗口策略等关键超参数。
  - CALVIN 仅 4 seeds，统计稳定性弱于 BabyAI。
  - 未在真实机器人或更多游戏/操作环境中验证。
  - 未报告计算成本实测，PS 的高复杂度对实际应用影响缺少量化。
  - 不同分割方法的调参预算是否完全一致，论文未详细说明，存在一定公平性隐忧。

## 6. 主要结论与发现

- **分割很重要**：随机采样片段可能包含不完整或多个指令，导致错误标签；在 BabyAI 中随机片段使策略性能显著下降至 0.053，远低于 GT-10% 的 0.544。
- **GT 重标注有效**：在 BabyAI 中，GT-Relabel 达到 0.843，接近 GT-100% 的 0.907，说明高准确率标签模型对留出数据重标注可恢复大部分性能。
- **视频分割方法在 BabyAI 上表现差**：UnLoc 和 TriDet 的 precision 和 label accuracy 较低（UnLoc precision 0.283、label acc 0.353；TriDet 0.338、0.323），TriDet 增强后策略性能仅 0.261，说明其难以从短标注片段泛化到长游玩轨迹。
- **PS 明显优于视频分割基线**：BabyAI 中 PS 达到 0.702，高于 GT-25% 的 0.645，

并显著高于 Random-Relabel 与 TriDet 增强结果；但仍低于 GT-50% 和 GT-100%，说明 PS 能从少量标注与大量游玩轨迹中恢复相当一部分性能，却尚未完全弥合与充分标注之间的差距。

- **CALVIN 上的趋势与 BabyAI 一致但更温和**：PS 增强后的策略在平均完成指令数上优于 Random-Relabel、UnLoc、TriDet 等基线，并缩小了与更多标注数据训练策略的差距；但由于 CALVIN 缺少逐段分割真值，提升主要体现为下游策略性能，分割质量只能间接评估，结论稳定性弱于 BabyAI。
- **分割指标与下游性能存在明显关联**：论文报告 PS 在 BabyAI 上的 precision、F1 和标签准确率整体优于 UnLoc、TriDet 适配方案，且生成片段长度分布更接近真实指令片段。相比之下，视频分割方法在短标注片段上训练后难以泛化到长游玩轨迹，常出现边界偏移、把多条短指令合并为一段或把一条长指令切碎的问题，错误标签进一步污染模仿学习数据。
- **数据增强并非“越多越好”**：新增样本数量与任务增益的相关性分析表明，低质量片段会引入噪声，单纯扩大增强数据规模不能保证性能提升；置信过滤、保留高置信片段以及控制增强比例对最终策略表现有实际影响。这也解释了为何 GT-Relabel 接近全量标注性能，而随机片段即使数量充足仍可能严重损害策略。
- **PS 的优势来自显式分割建模而非更强标签分类器**：PS 将“片段边界预测”和“片段指令标签预测”联合建模，并通过负样本学习“何时不应结束”，推理时用动态规划求全局最可能分割；这使其能处理长度差异大、连续多指令的长轨迹。UnLoc/TriDet 依赖固定窗口或边界回归假设，在游玩轨迹上更容易受窗口尺寸与指令长度分布不匹配的影响。
- **精度—成本权衡明显**：PS 的分割推理复杂度约为 \(O(T^3)\)，需窗口化处理长轨迹，计算成本高于 TriDet 的 \(O(1)\) 和 UnLoc 的 \(O(|\zeta|)\)；论文用下游性能提升证明该成本在数据增强场景下可接受，但未给出实际训练/推理耗时，因此难以量化其工程代价。

## 7. 讨论、局限与启示

- **方法启示**：论文说明，在“指令—轨迹”标注昂贵而游玩轨迹丰富的场景中，关键不只是训练一个更强的帧级分类器，而是显式建模轨迹的分段结构；负样本构造和动态规划分割是把单片段监督推广到长轨迹的有效手段。
- **数据启示**：高质量重标注可恢复大部分性能，说明标注模型准确率是半监督增强的上限之一；随机片段增强可能产生分布外样本并显著伤害策略，因此实际应用应优先保证片段边界与标签一致性，而非盲目扩充数据量。
- **主要局限**：
  - PS 推理复杂度较高，长轨迹需窗口化近似，窗口大小与跨窗口衔接策略可能影响边界质量；论文未系统消融这些超参数。
  - 负样本构造依赖平移/扩展的启发式规则，平移范围 \(t_{\min}/t_{\max}\) 等关键设计缺少充分敏感性分析。
  - CALVIN 仅使用 4 个随机种子且无逐段真值，统计稳定性和分割质量评估不如 BabyAI 充分。
  - 实验集中在两个模拟环境，尚未在真实机器人或更多游戏/操作环境中验证泛化性。
  - 未报告 GPU 型号、训练时长和总计算量，PS 相对基线的实际成本收益缺少量化。
  - 不同分割方法的调参预算是否完全一致未详细说明，存在一定公平性隐忧。
- **未来方向**：可探索更高效的层次化或自适应窗口动态规划以降低 \(O(T^3)\) 成本；学习负样本生成策略而非固定平移规则；引入置信度校准与主动样本选择，只增强高可信片段；并将方法扩展到真实机器人多任务数据和更长、更复杂的游玩轨迹。

## 8. 总体评价

论文围绕“如何利用未标注游玩轨迹增强指令遵循策略”提出了清晰的半监督数据增强框架，核心贡献在于将轨迹分割显式建模为可训练的概率模型，并用负样本与动态规划把单片段监督推广到长轨迹。实验覆盖网格游戏与模拟机械臂操作两个差异较大的场景，包含多标注比例、随机基线、GT 重标注基线和视频分割适配方法，整体设计较系统；BabyAI 上的分割质量与下游性能分析尤其有说服力。主要不足是 PS 计算成本较高、关键超参数消融不足、CALVIN 评估受限于无真值且种子较少，以及算力与工程成本报告不充分。总体而言，论文较好地证明了“分割质量决定增强质量”，并为指令遵循策略的数据高效学习提供了有参考价值的方法与实证。

（完）
