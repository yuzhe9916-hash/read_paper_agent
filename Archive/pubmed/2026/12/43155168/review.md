## Review setup
- **Input scope** 摘要
- **Assessment boundary** 仅基于摘要文本，不涉及全文数据、图表或方法细节
- **Shared manuscript claim summary** 作者开发了一种基于ADAR的错配编程DNA碱基编辑器（MP-ABE），通过工程化A-C错配实现腺嘌呤靶向脱氨，并通过理性突变扩展至胞嘧啶编辑（MP-CBE），在HEK293T细胞中实现高效编辑、低脱靶活性，并在致病位点修复中显著优于TadA-ABE
- **Visible evidence base** 摘要中报告的数据点包括：73个内源位点编辑效率最高32.9%，MP-CBE效率最高3%，靶向-旁观者编辑精度较TadA-ABE提升最高160倍，以及全基因组和转录组脱靶分析结果
- **Missing materials affecting confidence** 全文数据、方法学细节、图与表、统计方法、脱靶分析的具体实验设计、蛋白工程突变体信息、mpRNA设计原则均未提供

## Reviewer
- **Overall assessment** 该摘要报告了一种概念上新颖的碱基编辑策略，将ADAR的RNA脱氨活性重定向至DNA底物，并通过错配编程实现精确编辑。核心创新点在于利用A-C错配作为特异性决定因素，这在碱基编辑领域具有潜在突破意义。然而，摘要中关键数据点之间存在明显的不一致性和未解释的矛盾，尤其是MP-CBE效率极低（3%）与声称的"互补编辑器"定位之间的张力，以及脱靶分析结论与已知ADAR非特异性活性之间的冲突。在缺乏方法学细节和原始数据的情况下，核心结论的稳健性尚无法充分评估。

- **Who would be interested in the results, and why** 基因编辑领域的研究人员，特别是从事碱基编辑器开发和应用的研究组；基因治疗开发者，关注精准修复致病点突变的方法；以及RNA编辑和ADAR生物学研究者，因为该工作将ADAR的功能拓展至DNA底物，具有酶学机制上的新意。

- **Major strengths** 
  1. 概念创新性突出，将ADAR从RNA编辑酶重新定位为DNA碱基编辑器，拓展了碱基编辑的工具箱
  2. 错配编程策略在原理上具有通用性，可能适用于其他脱氨酶家族
  3. 在疾病相关位点（Hurler综合征、TP53剪接位点）的功能恢复数据具有转化意义
  4. 靶向-旁观者精度较TadA-ABE提升160倍是一个有说服力的定量优势声明

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** 数据一致性
- **Claim pointer** "Rational mutagenesis further enabled cytidine deamination, generating a complementary mismatch-programmed cytosine base editor with editing efficiencies of up to 3% at endogenous sites"
- **Evidence pointer** 摘要，MP-CBE效率数据
- **Concern** 摘要将MP-CBE描述为与MP-ABE"互补"的编辑器，但其最高效率仅为3%，比MP-ABE低一个数量级以上。摘要未解释这一效率差异的机制原因，也未说明3%的效率是否足以支持任何实际应用或功能恢复实验。如果MP-CBE仅在极低效率下工作，将其称为"互补编辑器"可能过度承诺。
- **Why it matters** 如果MP-CBE效率无法通过后续优化提升，该工具的实际应用价值将严重受限，且"互补"定位可能误导读者对其可用性的预期。此外，3%的效率是否足以在疾病模型中产生可检测的功能恢复，摘要中未提供相关数据。
- **Resolution test** 需要提供MP-CBE的详细优化过程、效率分布数据（不仅是最大值）、以及在功能实验中MP-CBE是否达到治疗相关阈值的信息。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** 脱靶评估充分性
- **Claim pointer** "Genome-wide and transcriptome-wide analyses revealed minimal off-target activity"
- **Evidence pointer** 摘要，脱靶分析声明
- **Concern** 摘要声称全基因组和转录组脱靶分析显示"minimal off-target activity"，但未提供任何关于分析方法的细节，包括使用的细胞系、测序深度、分析流程、脱靶位点鉴定标准、以及"minimal"的定量定义。考虑到ADAR在细胞中天然具有广泛的RNA编辑活性，且该策略涉及将ADAR招募至DNA-RNA杂交体，其脱靶谱可能比传统碱基编辑器更为复杂。此外，DNA脱氨活性在非靶向DNA-RNA杂交体上的潜在脱靶效应也未在摘要中讨论。
- **Why it matters** 脱靶安全性是碱基编辑器临床转化的关键考量。如果脱靶分析的方法学不充分或阈值设定过于宽松，"minimal off-target activity"的结论可能不成立，从而影响该工具的安全性声明。
- **Resolution test** 需要提供脱靶分析的具体方法（如GUIDE-seq、CIRCLE-seq或全基因组测序）、脱靶位点数量与类型、以及与非编辑对照的比较数据。同时需要讨论ADAR天然RNA编辑活性是否被纳入评估范围。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** 机制验证
- **Claim pointer** "We identified an ADAR homolog that functioned as a mismatch-programmed adenine base editor (MP-ABE) when fused to Cas9 nickase and guided by a mismatch-programming RNA (mpRNA)"
- **Evidence pointer** 摘要，MP-ABE机制描述
- **Concern** 摘要未说明所鉴定的ADAR同源物的具体来源、其与已知ADAR家族成员（ADAR1/2/3）的序列相似性、以及为何该同源物能在DNA底物上工作而天然ADAR不能。此外，A-C错配如何被ADAR的脱氨结构域特异性识别的分子机制未作解释。这些信息对于评估该策略的可推广性和工程化潜力至关重要。
- **Why it matters** 如果该ADAR同源物的DNA脱氨活性依赖于特定的结构特征，那么该策略的适用范围可能受限于这一特定酶。缺乏机制理解将限制理性工程化改进和向其他靶向系统的移植。
- **Resolution test** 需要提供该ADAR同源物的鉴定过程、系统发育分析、关键残基的突变分析、以及A-C错配识别的结构或生化证据。

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** 效率与普适性
- **Claim pointer** "Structure-guided protein engineering and optimization of the mismatch-programming RNA increased editing efficiencies to up to 32.9% across 73 endogenous loci in HEK293T cells"
- **Evidence pointer** 摘要，MP-ABE效率数据
- **Concern** 摘要报告了73个内源位点的编辑效率，但仅给出最高值32.9%，未提供效率分布的中位数、均值、位点间变异系数等统计信息。此外，73个位点的选择标准、序列背景多样性（GC含量、染色质状态、靶位点侧翼序列）均未说明。如果这73个位点经过预筛选或偏向于高编辑效率的序列环境，则32.9%可能不代表典型性能。
- **Why it matters** 碱基编辑器的临床实用性取决于其在多样化序列背景下的稳定性能。仅报告最大值而不提供分布信息，无法评估该工具在真实应用场景中的可靠性。
- **Resolution test** 需要提供73个位点的效率分布数据（如箱线图或散点图）、位点选择标准、以及在不同细胞类型或染色质环境下的性能验证。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** 数据呈现
- **Affected element** MP-ABE与TadA-ABE的精度比较
- **Evidence pointer** 摘要，160倍精度提升声明
- **Issue** "up to 160-fold greater target-to-bystander editing accuracy"中的"up to"暗示该值可能仅在特定位点实现，但摘要未说明这一比较是在多少个位点上进行的、中位改善倍数是多少、以及是否存在TadA-ABE表现更好的位点。
- **Required correction** 提供比较的位点数量、中位或平均改善倍数、以及任何反向结果（即MP-ABE精度低于TadA-ABE的位点）。

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** 术语准确性
- **Affected element** "mismatch-programmed"术语
- **Evidence pointer** 摘要，标题与正文
- **Issue** "mismatch-programmed"这一术语在摘要中未明确定义其与现有碱基编辑器中"spacer mismatch"或"mismatch repair"策略的区别。读者可能难以判断该策略的独特之处。
- **Required correction** 在摘要中简要说明"mismatch-programmed"的具体含义，即通过工程化A-C错配来指导ADAR的脱氨特异性，而非依赖PAM或间隔序列的天然错配。

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** 可重复性
- **Affected element** 实验条件描述
- **Evidence pointer** 摘要，方法概述
- **Issue** 摘要未提及MP-ABE和MP-CBE的编辑窗口（editing window）范围、PAM要求、以及是否支持多重编辑。这些参数对于用户评估工具适用性至关重要。
- **Required correction** 在摘要或方法部分补充编辑窗口、PAM限制和多重编辑能力的信息。

- **Technical failings that need to be addressed before the case is established** R1-M1（MP-CBE效率与"互补"定位的矛盾）、R1-M2（脱靶分析缺乏方法学细节）、R1-M3（ADAR同源物机制验证不足）

- **Assessment against Nature-style criteria** 
  - **Originality** 高。将ADAR从RNA编辑酶重定向至DNA底物并利用错配编程实现精确编辑，在碱基编辑领域具有明确的新颖性。
  - **Scientific importance** 中高。如果数据可靠，该策略可能解决碱基编辑中旁观者编辑这一核心问题，但MP-CBE的低效率限制了其当前重要性。
  - **Interdisciplinary readership** 中。主要吸引基因编辑、RNA生物学和基因治疗领域的研究者，对更广泛的生物医学读者吸引力有限。
  - **Technical soundness** 当前不可充分评估。摘要缺乏方法学细节，关键数据点（如脱靶分析、效率分布）无法验证。
  - **Readability for nonspecialists** 可接受。摘要结构清晰，但"mismatch-programmed"和"mpRNA"等术语对非专业读者可能构成理解障碍。

- **Recommendation posture** 目前基于摘要证据，核心结论尚不充分确立。该工作在概念上有潜力，但需要全文数据来验证效率声明、脱靶安全性和机制解释。建议在获得完整稿件后重新评估。

## Risk / unsupported claims
- "minimal off-target activity"声明缺乏方法学支撑，当前不可评估
- MP-CBE作为"互补编辑器"的定位与其3%的最高效率之间存在张力，可能过度承诺
- "up to 160-fold greater target-to-bystander editing accuracy"的比较基础未说明，可能具有选择性
- 73个内源位点的效率数据仅报告最大值，无法评估性能分布和普适性
- ADAR同源物的鉴定和机制解释未提供，无法验证其作为DNA脱氨酶的合理性