---
title: "Two by Two: Learning Multi-Task Pairwise Objects Assembly for Generalizable Robot Manipulation"
title_zh: Two by Two：学习多任务成对物体装配以实现可泛化的机器人操作
authors: "Qi, Yu, Ju, Yuanchen, Wei, Tianming, Chu, Chi, Wong, Lawson L.S., Xu, Huazhe"
date: 2025-06-01
pdf: "https://openaccess.thecvf.com/content/CVPR2025/papers/Qi_Two_by_Two_Learning_Multi-Task_Pairwise_Objects_Assembly_for_Generalizable_CVPR_2025_paper.pdf"
tags: ["query:robot-data"]
score: 8.0
evidence: 面向日常成对物体装配的大规模标注数据集
tldr: 现有3D装配基准多聚焦几何碎片或工厂零件，难以覆盖插花、插座插入等日常物体交互装配。作者构建2BY2大规模标注数据集，覆盖18类细粒度成对物体装配任务，共包含1034个实例和517组成对物体，并提供位姿与对称性标注。该数据集为多任务装配策略学习提供真实场景基准，有望推动可泛化机器人操作研究，并弥补日常装配数据不足的问题。
source: CVPR-2025-Accepted
selection_source: topic_research
id: cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper
canonical_id: "work:681434418788808be98111a4"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 475, \"height\": 606}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 1262, \"height\": 609}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1194, \"height\": 738}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 1069, \"height\": 800}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 2040, \"height\": 1112}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 861, \"height\": 653}, {\"url\": \"assets/figures/cvpr-2025-accepted/cvpr-2025-qi-two-by-two-learning-multi-task-pairwise-objects-assembly-for-generalizable-cvpr-2025-paper/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 1704, \"height\": 1151}]"
motivation: 现有3D装配数据集多面向几何碎片或工厂零件，难以覆盖日常物体交互装配的复杂性。
method: 构建2BY2大规模标注数据集，涵盖18类日常成对物体装配任务并提供位姿与对称性标注。
result: 数据集包含1034个实例和517组成对物体，为多任务装配策略学习提供真实场景基准。
conclusion: 该数据集有望推动面向日常场景的可泛化机器人装配操作研究。
---

## 摘要
三维装配任务（如家具组装和部件装配）在日常生活中有重要作用，也是未来家用机器人的基本能力。现有基准和数据集主要关注装配几何碎片或工厂零件，难以应对日常物体交互与装配的复杂性。为弥补这一差距，我们提出 2BY2，一个用于日常成对物体装配的大规模带标注数据集，涵盖反映真实生活场景的18个细粒度任务，例如插入插座、将花插入花瓶以及将面包放入烤面包机。2BY2 数据集包含1,034个实例和517个成对物体，并带有位姿和对称性标注，要求方法在对齐几何形状的同时考虑物体之间的功能和空间关系。利用2BY2数据集，我们提出一种两步SE(3)位姿估计方法，采用等变特征处理装配约束。与先前的形状装配方法相比，我们的方法在2BY2数据集全部18个任务上达到最先进性能。此外，机器人实验进一步验证了我们的方法在复杂3D装配任务中的可靠性和泛化能力。更多细节和演示见 https://tea-lab.github.io/TwoByTwo/。

## Abstract
3D assembly tasks, such as furniture assembly and component fitting, play a crucial role in daily life and represent essential capabilities for future home robots. Existing benchmarks and datasets predominantly focus on assembling geometric fragments or factory parts, which fall short in addressing the complexities of everyday object interactions and assemblies. To bridge this gap, we present 2BY2, a large-scale annotated dataset for daily pairwise objects assembly, covering 18 fine-grained tasks that reflect real-life scenarios, such as plugging into sockets, arranging flowers in vases, and inserting bread into toasters. 2BY2 dataset includes 1,034 instances and 517 pairwise objects with pose and symmetry annotations, requiring approaches that align geometric shapes while accounting for functional and spatial relationships between objects. Leveraging the 2BY2 dataset, we propose a two-step SE(3) pose estimation method with equivariant features for assembly constraints. Compared to previous shape assembly methods, our approach achieves state-of-the-art performance across all 18 tasks in the 2BY2 dataset. Additionally, robot experiments further validate the reliability and generalization ability of our method for complex 3D assembly tasks. More details and demonstrations can be found at https://tea-lab.github.io/TwoByTwo/.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：3D装配是家用机器人未来必备能力，但现有装配数据集/基准多聚焦于**几何碎片拼接**（如 Breaking Bad、Neural Shape Mating）或**工厂零件装配**（如 Factory），难以覆盖日常生活中“插头插入插座、花插入花瓶、面包放入烤面包机”等成对物体装配。
- **核心问题**：日常成对物体装配不仅要求几何形状对齐，还需要考虑物体间的**功能关系与空间关系**，并要求方法具备跨任务、跨物体形状的泛化能力。
- **整体含义**：论文提出 **2BY2 数据集**，定位为“首个大规模日常成对物体装配数据集”，包含 18 个细粒度任务、1,034 个实例、517 组成对物体，并提供位姿与对称性标注；同时提出两步 SE(3) 位姿估计方法，为可泛化机器人装配操作建立基准与方法框架。

## 2. 方法论

- **核心思想**：模仿人类装配逻辑，先确定“接收/基座物体”的位姿，再据此确定“插入/配合物体”的位姿。例如先放花瓶再插花、先定位信箱口再投信。
- **问题形式化**：
  - 输入为两个点云 \(P_A\)、\(P_B\)，各为 \(1024 \times 3\)，分别来自物体 \(O_A\) 与 \(O_B\) 的规范位姿，并随机施加 SO(3) 旋转、平移到质心。
  - 输出为两个 SE(3) 位姿，将 \(O_A\)、\(O_B\) 装配回预定义规范空间。
  - 数据标注中，**Object B** 为基座/接收件（螺母、花瓶、信箱等），**Object A** 为配合件（螺栓、花、信件等）。
- **网络架构：两步成对网络**
  - **Branch B**：预测 \(P_B\) 的位姿。使用双尺度 Vector Neuron DGCNN 提取 SE(3) 等变特征 \(E_B\)，再由两个独立 MLP 头分别预测平移 \(T\) 与旋转 \(R\)。
  - **Branch A**：在 \(P_B\) 被变换后，与 \(P_A\) 一起输入，提取 \(E_A\) 及 SO(3) 不变特征 \(I_B\)；通过逐点乘法融合 \(I_B\) 与 \(E_A\)，使 \(P_A\) 中每个点同时携带两物体几何信息，同时保持旋转等变性，再预测 \(P_A\) 位姿。
- **关键技术细节**：
  - **双尺度 Vector Neuron DGCNN**：采用两组不同 KNN 的 K 值，分别捕获局部与全局几何信息；通过 Vector Neuron 层获得 SO(3) 等变/不变特征。
  - **平移等变**：输入点云先减去质心，使网络满足 \(f(P+T)=f(P)+T\)。
  - **跨物体融合**：使用逐点乘法融合 \(I_B\) 与 \(E_A\)，论文给出旋转等变关系 \(f(R\cdot(I_B * E_A))=R\cdot f(I_B * E_A)\)。
  - **训练/评估策略**：Branch A 与 Branch B **独立训练**；训练 Branch A 时使用规范位姿下的 \(P_B\) 真值，测试时先预测 B 位姿，再变换 \(P_B\) 并预测 A 位姿，以减少联合训练中的误差干扰。
- **损失函数**：
  - 总损失 \(L=\lambda_{rot}L_{rot}+\lambda_{trans}L_{trans}\)。
  - 平移使用 L1 损失：\(L_{trans}=L_1(T_{pred},T_{gt})\)。
  - 旋转使用测地距离：\(L_{rot}=\arccos((\mathrm{tr}(R_{gt}R_{pred}^{T})-1)/2)\)。
- **数据生成与标注**：
  - 网格来自 3D Warehouse、SAPIEN PartNet-Mobility、Google SketchUp 3D Challenge、Objaverse。
  - 人工配对、清理、缩放，并将每对物体对齐到规范位姿：物体稳定置于 XY 平面，最低点位于 \(Z=0\)。
  - 使用蓝噪声采样从网格表面均匀采样 \(1024\times3\) 点云。
  - 标注对称性：如瓶子、螺丝沿 Z 轴旋转对称；面包、信件沿 X 轴镜像对称。

## 3. 实验设计

- **数据集/场景**：
  - 使用自建 **2BY2** 数据集，覆盖 3 大类：**Lid Covering、Inserting、High Precision Placing**，细分为 18 个任务。
  - 任务包括 Kitchenport、Bottle、Kettle、Coffee machine、Cup、Plug、Children’s toy、Letter、Bread、Nut、Coin、Key、USB、Box、Tissue、Flower、Teaware、Position 等。
  - 测试集包含**训练中未见的几何形状**，并用 Chamfer Distance 量化训练/测试集几何差异。
- **Benchmark 与指标**：
  - 在 18 个细粒度任务上分别训练/测试。
  - 额外评估跨类别任务：Lid Covering、Inserting、High Precision Placing，以及覆盖全部任务的 **All task**。
  - 指标为平移与旋转的 **RMSE**；旋转使用欧拉角并考虑对称性。
- **对比方法**：
  - **Jigsaw**：基于全局/局部几何特征匹配碎片。
  - **Puzzlefusion++**：基于扩散模型的自动聚集式 3D 碎片装配。
  - **Neural Shape Mating (NSM)**：PointNet 编码 + Transformer 融合，联合预测装配位姿。
  - **SE(3)-Assembly**：利用 SE(3) 等变性建模多部件相关性并联合预测位姿。
- **训练参数**：
  - batch size 4，Adam 初始学习率 \(1e-4\)，训练 1000 epochs。
- **真实机器人实验**：
  - 使用 **UR5 机械臂 + Robotiq 2F-85 夹爪**。
  - 选择 Cup、Flower、Bread、Plug 四个任务，物体以随机初始位姿摆放并扫描点云。
  - 使用预训练模型预测位姿，手工设计抓取位姿并规划轨迹完成装配。
  - 每个任务测试 10 个不同初始位姿，与 SE(3)-Assembly 对比成功率。

## 4. 资源与算力

- 论文**未明确说明**所使用的 GPU 型号、数量、训练总时长或总算力规模。
- 仅报告了训练超参数：batch size 4、Adam 学习率 \(1e-4\)、训练 1000 epochs。
- 因此无法从文中判断其计算成本、训练效率或可复现性所需的具体硬件条件。

## 5. 实验数量与充分性

- **主要定量实验**：
  - 在 18 个细粒度任务上与 4 个基线方法对比，报告平移/旋转 RMSE。
  - 在 3 个跨类别任务及 All task 上评估跨任务泛化。
- **真实机器人实验**：
  - 4 个任务 × 10 个初始位姿 = 40 次试验，与 SE(3)-Assembly 对比成功率。
- **消融实验**：
  - 编码器消融：双尺度 VN DGCNN vs VN DGCNN、DGCNN、PointNet。
  - 网络设计消融：两步网络 vs 端到端联合预测。
  - 在 Lid Covering、Inserting、Precision Placing、All 上报告结果。
- **充分性评价**：
  - 优点：覆盖 18 个任务、跨类别任务、真实机器人验证和编码器/训练策略消融，实验面较广。
  - 局限：每个任务的数据量较小（部分任务仅 14–32 对），真实机器人每任务仅 10 次试验；未报告多次随机种子、方差或统计显著性检验。
  - 公平性：所有方法在同一 2BY2 benchmark 上比较，指标一致；但基线多为碎片装配方法，迁移到日常成对装配时的训练/调参细节未充分展开，公平性只能部分判断。
  - 消融未单独覆盖跨物体融合模块、双尺度 K 值选择、损失权重、对称性处理等关键设计，消融维度仍可扩展。
  - 论文称 517 组成对物体，但表 2 各任务 Pair Num 逐项相加为 518，存在轻微数字不一致，建议作者澄清。

## 6. 主要结论与发现

- 2BY2 数据集能够覆盖日常成对物体装配的多样任务，并包含未见几何形状测试，为泛化评估提供基准。
- 所提两步 SE(3) 位姿估计方法在 **全部 18 个任务**上优于 Jigsaw、Puzzlefusion++、NSM、SE(3)-Assembly。
- 平均提升：平移 RMSE 降低 **0.046**，旋转 RMSE 降低 **8.97**。
- 在 All task 上，方法达到 **0.110 平移 RMSE / 41.44 旋转 RMSE**，相比 SE(3)-Assembly 的 0.233 / 52.34，分别改善 0.123 和 10.90。
- 真实机器人实验中，所提方法总体成功率为 **77.5%**，显著高于 SE(3)-Assembly 的 **22.5%**。
- 消融表明：双尺度 VN DGCNN 编码器与两步独立预测策略均有效；端到端联合预测会带来性能下降。

## 7. 优点

- **数据集贡献明确**：首个面向日常成对物体装配的大规模标注数据集，任务贴近真实家庭场景，并包含功能/空间关系。
- **标注较细致**：提供规范位姿、对称性标注、训练/测试几何差异量化，测试集包含未见形状，有利于评估泛化。
- **方法设计有直觉合理性**：两步“先基座、后配合件”的流程模拟人类装配逻辑，分支解耦可减少两物体位姿误差相互干扰。
- **等变特征利用充分**：SE(3) 等变与 SO(3) 不变特征提升样本效率和旋转泛化能力；双尺度结构兼顾局部与全局几何。
- **实验链条较完整**：从 18 任务基准、跨类别任务、消融到真实 UR5 机器人验证，形成较完整的验证闭环。
- **真实机器人结果提升显著**：在 4 个任务上成功率从 22.5% 提升到 77.5%，说明方法具有实际部署潜力。

## 8. 不足与局限

- **数据集规模与覆盖有限**：517 组成对物体、18 个任务，相比大规模几何装配数据集仍较小；仅覆盖成对物体，不涉及多物体、多步骤或长程装配。
- **真实实验统计有限**：仅 4 个任务、每任务 10 次试验，缺少更多物体类别、复杂背景、遮挡和失败模式分析。
- **抓取依赖手工设计**：真实机器人实验使用手工设计抓取位姿，未实现端到端抓取—装配策略，应用限制较明显。
- **规范位姿假设较强**：数据对齐假设物体稳定放置于 XY 平面、最低点 \(Z=0\)，对非稳定姿态或复杂支撑关系可能不足。
- **计算资源与效率未报告**：缺少 GPU 型号、数量、训练时长和推理时间，难以评估实际部署成本。
- **实验统计严谨性不足**：未报告随机种子、方差、置信区间或显著性检验；部分任务样本量小，结果稳定性需进一步验证。
- **基线适配细节不足**：基线方法原多面向碎片装配，迁移到 2BY2 的训练协议、调参预算和适配方式未充分说明，公平性无法完全确认。
- **消融覆盖不完整**：未单独分析跨物体融合、双尺度 K 值、损失权重、对称性处理等模块的贡献。
- **数据统计存在轻微不一致**：正文称 517 组成对物体，但表 2 逐项数字相加为 518，建议澄清。

（完）
