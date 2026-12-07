## Review setup
- **Input scope** 完整协议手稿（全文，含摘要、背景、步骤、验证、故障排除）
- **Assessment boundary** 仅评估所提供材料；不评估原始研究论文 [1] 中未在本协议中呈现的数据
- **Shared manuscript claim summary** 本文提出一个完全计算化的三步 UniDesign 工作流程，用于设计 PAM 松弛的 SaCas9 点突变变体，并声称该流程可复现原始研究中的 KRH 和 KKH 变体
- **Visible evidence base** 协议文本、图 1–6 的引用、Zenodo 数据存档引用、原始论文 [1] 的验证引用
- **Missing materials affecting confidence** 图 1–6 的实际图像未提供；Zenodo 存档内容未直接检查；原始论文 [1] 的图 1C–M 和补充文件 1 未提供；无实验验证数据

## Reviewer
- **Overall assessment** 该手稿描述了一个结构清晰、步骤详细的计算协议，用于设计 PAM 松弛的 SaCas9 变体。协议逻辑连贯，从结构准备到三步设计再到分析，流程完整。然而，作为一篇协议论文，其核心价值在于可复现性和适用性，而当前材料中缺少关键的可视化内容（图 1–6）和实际输出数据的直接展示，使得评估其可复现性受到限制。协议中声称的"完全计算化"设计流程在方法学上是合理的，但需要更明确的验证标准和更透明的中间数据展示。

- **Who would be interested in the results, and why** 计算蛋白设计领域的研究人员、CRISPR 工程领域的实验生物学家、以及从事蛋白-核酸相互作用设计的计算生物学家。该协议提供了一个可推广的计算框架，不仅限于 SaCas9，还可应用于其他核酸酶或蛋白-核酸界面的设计。对于缺乏深厚计算背景的实验实验室，该协议提供了可操作的步骤指导。

- **Major strengths** 
  1. 协议结构清晰，从环境设置到最终分析，步骤逻辑连贯，适合非计算专家执行
  2. 提供了详细的参数选择依据（如突变位点选择标准、RESFILE 格式说明）
  3. 包含故障排除部分，针对常见问题提供了具体解决方案
  4. 强调了随机采样的重要性，并给出了收敛性评估的实用标准
  5. 通过恢复已知的 KKH 变体作为内部验证，增强了结果的可信度

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Reproducibility
- **Claim pointer** 协议声称"可复现原始研究中的 KRH 和 KKH 变体"，且提供了 Zenodo 数据存档用于验证
- **Evidence pointer** Validation of protocol 部分；Zenodo 记录 22650473
- **Concern** 协议中引用的关键数据（图 1–6）未在提供的材料中展示。特别是图 4–6 中的能量数据（如 R1015H 的 MAD 0.62 UEU、KRH 的 −513.75 UEU）是选择变体的核心依据，但读者无法直接查看这些图表来验证所述数值。此外，Zenodo 存档的内容和结构未在协议中详细描述，用户无法确认存档中是否包含所有必要的输入文件、中间输出和最终结果。
- **Why it matters** 协议论文的核心价值在于可复现性。如果关键图表和数据不可见，读者无法验证协议声称的结果，也无法判断自己的执行是否正确。缺乏对数据存档内容的明确描述会降低协议的可信度和实用性。
- **Resolution test** 在修订版中提供所有图表的实际图像，并在协议中增加一个"数据可用性"部分，详细列出 Zenodo 存档中的文件结构、每个文件的用途和格式，以及如何将用户自己的输出与存档中的参考输出进行对比验证。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Validation rigor
- **Claim pointer** 协议声称"计算预测的 PAM 松弛与实验观察一致"，且 KRH 是"直接从计算流程中选出的领先设计，无需额外的实验优化循环"
- **Evidence pointer** Validation of protocol 部分；引用 [1] 的图 1C–M 和补充文件 1
- **Concern** 协议的验证完全依赖于原始论文 [1] 中未在此处展示的数据。虽然引用原始论文是合理的，但协议本身没有提供任何独立的验证数据，如重现运行的结果、不同初始条件下的稳定性测试、或对协议参数敏感性的分析。此外，协议声称 KRH 无需实验优化即被选出，但未提供任何实验数据来支持这一说法（如编辑效率、特异性等）。
- **Why it matters** 计算设计的预测需要实验验证才能确立其生物学相关性。如果协议仅依赖原始论文的验证，而没有提供任何新的验证数据或敏感性分析，读者无法评估该协议在独立执行时的可靠性和稳健性。
- **Resolution test** 在协议中增加一个"验证结果"部分，展示至少一次独立重现运行的关键结果（如能量分布、排名一致性），或提供对关键参数（如距离截断值、能量函数版本）的敏感性分析。如果无法提供新的实验数据，应明确说明协议验证的局限性。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Technical completeness
- **Claim pointer** 协议声称"完全计算化"设计流程，且步骤 2 和 3 中使用了"结构合理性"作为筛选标准
- **Evidence pointer** Protocol steps D2e 和 D3e；General notes 第 4 条
- **Concern** 协议在步骤 2 和 3 中要求用户"通过视觉检查评估结构合理性"，但未提供具体的评估标准或评分系统。这种主观判断可能在不同用户之间产生显著差异，影响结果的可重复性。此外，协议未说明如何处理视觉检查中发现的冲突或不确定情况。
- **Why it matters** 如果关键筛选步骤依赖于主观判断，不同用户可能得到不同的最终变体列表，这削弱了协议的标准化和可复现性。对于非结构生物学背景的用户，这种主观步骤尤其困难。
- **Resolution test** 提供更具体的结构合理性评估标准，例如：检查突变残基与 DNA 骨架原子的距离范围、侧链取向的允许角度、与相邻残基的冲突阈值等。或者，提供一套自动化的结构检查脚本，减少主观判断的依赖。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** 协议步骤 B4 中的配置变量说明
- **Evidence pointer** Protocol step B4
- **Issue** 协议提到"修改以下变量以匹配本地环境"，但未提供这些变量的完整列表及其默认值。用户可能不清楚哪些变量需要修改，哪些可以保留默认值。
- **Required correction** 在步骤 B4 中增加一个表格，列出所有需要修改的变量、其默认值、以及修改说明。

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Reproducibility
- **Affected element** 随机种子设置
- **Evidence pointer** General notes 第 6 条
- **Issue** 协议提到随机采样，但未说明是否支持设置随机种子。如果支持，应明确说明如何设置；如果不支持，应说明如何确保不同运行之间的可比性。
- **Required correction** 在协议中增加关于随机种子设置的说明，或提供一种标准化的比较不同运行结果的方法。

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Usability
- **Affected element** 故障排除部分
- **Evidence pointer** Troubleshooting 部分
- **Issue** 故障排除部分仅覆盖了编译和文件路径问题，未涉及计算过程中可能出现的常见错误（如能量计算不收敛、RESFILE 格式错误等）。
- **Required correction** 扩展故障排除部分，增加更多关于计算过程中可能遇到的问题及其解决方案。

- **Technical failings that need to be addressed before the case is established** R1-M1（关键图表缺失）、R1-M2（验证数据不足）

- **Assessment against Nature-style criteria** 
  - **Originality**：该协议将已有的 UniDesign 框架应用于 PAM 松弛设计，方法学上并非全新，但将三步设计策略（先松弛特异性、再恢复结合力、最后组合优化）系统化，具有一定的方法学贡献。然而，其创新性主要体现在工程应用层面，而非基础科学发现。
  - **Scientific importance**：PAM 限制是 CRISPR 应用的主要瓶颈之一，该协议提供了一种计算设计策略，可能减少实验筛选的工作量。但其科学重要性取决于计算预测的准确性和实验验证的可靠性，而当前材料中缺乏独立的验证数据。
  - **Interdisciplinary readership**：该协议面向计算生物学家和实验生物学家，具有跨学科吸引力。但协议的呈现方式偏向计算细节，可能对纯实验背景的读者构成一定门槛。
  - **Technical soundness**：协议的技术逻辑合理，步骤描述详细，但关键图表缺失和验证数据不足削弱了其技术可信度。主观的结构合理性评估步骤也降低了技术的标准化程度。
  - **Readability for nonspecialists**：协议整体可读性较好，步骤清晰，但部分技术细节（如 RESFILE 格式、能量单位 UEU）对非计算背景读者可能不够友好。建议增加更多解释性注释。

- **Recommendation posture** 目前证据不足以完全确立协议的可复现性和可靠性。如果作者能提供缺失的图表、更详细的验证数据（包括独立重现或敏感性分析），并改进结构合理性评估的标准化程度，则协议具有发表价值。当前状态下，建议在重大修订后重新评估。