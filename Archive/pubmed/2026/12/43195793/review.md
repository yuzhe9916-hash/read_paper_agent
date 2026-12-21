## Review setup
- **Input scope** 完整手稿全文，包括摘要、引言、材料与方法、结果、讨论、结论及补充信息说明
- **Assessment boundary** 仅基于提供的稿件文本进行评估；未提供原始数据、补充表格（Table S1–S4）、补充图表（Fig. S1–S6）及原始凝胶/结合曲线数据
- **Shared manuscript claim summary** 作者开发了一种优化的荧光偏振（FP） assay，用于定量Cas9和Cas12a变体对含不同PAM（包括表观遗传修饰的胞嘧啶）DNA靶标的结合亲和力；鉴定了影响结合亲和力的Cas9残基；发现LbCas12a对甲基化和羟甲基化PAM表现出增强的结合和反式切割活性
- **Visible evidence base** 正文中呈现的FP结合曲线描述、Kd值汇总、酵母GFP报告实验描述、DETECTR assay描述；所有具体数据点均指向补充材料
- **Missing materials affecting confidence** 所有补充图表和数据表（Table S1–S4, Fig. S1–S6）未提供；原始FP滴定曲线、Z'因子计算数据、酵母实验原始流式数据、DETECTR时间过程数据均不可见；蛋白质纯度SDS-PAGE结果未展示

## Reviewer
- **Overall assessment** 该手稿报道了一个经过优化的FP assay，用于定量CRISPR蛋白对含不同PAM（包括表观遗传修饰PAM）DNA靶标的结合亲和力，并系统评估了SpCas9高保真变体和工程化变体的结合特性。研究发现LbCas12a对甲基化和羟甲基化PAM表现出增强的结合和反式切割活性，这是一个有趣的观察。然而，手稿存在几个关键问题：核心数据全部位于补充材料中，正文中无法验证主要结论；统计方法描述与结果呈现之间存在不一致；部分结论（如"residues 1320, 1322 and 1323 tune binding"）的机制解释缺乏直接结构或生化证据。该工作具有一定的技术贡献，但当前呈现形式下，核心主张的可验证性不足。

- **Who would be interested in the results, and why** CRISPR工程领域的研究人员会对SpCas9变体的结合亲和力定量数据感兴趣，特别是那些从事PAM工程和高保真变体优化的团队。开发诊断 assay 的研究者可能关注LbCas12a对表观遗传修饰PAM的差异响应。合成生物学和表观遗传学工具开发者可能对能够区分修饰/未修饰胞嘧啶的CRISPR变体感兴趣。然而，由于未鉴定出能显著区分修饰与未修饰胞嘧啶的SpCas9变体，该工作的实际应用价值目前有限。

- **Major strengths** 1) 开发了一个经过优化的FP assay，解决了非特异性结合问题，这对该领域的定量研究有方法论价值；2) 系统性地评估了多种高保真变体对非经典PAM的结合亲和力，填补了部分知识空白；3) 将结合亲和力与已知的切割活性数据进行了关联分析；4) 对LbCas12a与表观遗传修饰PAM的相互作用进行了初步探索，这是一个新颖的研究方向。

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence accessibility and verifiability
- **Claim pointer** 所有定量结论，包括Kd值、变体间比较、修饰/未修饰PAM的差异响应
- **Evidence pointer** Fig. 2, 3, 5, 6; Table S3; Fig. S1–S6 (location not provided in main text)
- **Concern** 手稿中所有关键的定量数据（Kd值、误差棒、重复次数、统计检验结果）均指向补充材料，正文中仅呈现代表性曲线或汇总描述。作为审稿人，无法从当前提供的材料中验证任何具体的Kd数值、变体间差异的显著性、或修饰/未修饰PAM比较的统计效力。特别是Fig. 5中声称的"0.69-fold to 2.19-fold range"和"statistically significant"等结论，缺乏正文中可检查的数据支持。
- **Why it matters** Nature系列期刊要求核心结论必须在正文或可直接访问的补充材料中得到充分支持。当前形式下，读者无法独立评估数据质量、实验可重复性或统计结论的可靠性。这直接影响了所有主要主张的可信度。
- **Resolution test** 提供完整的补充材料，包括所有Kd值及其误差、生物学重复次数、统计检验的完整输出。核心比较（如M5 vs WT，修饰 vs 未修饰PAM）应在正文或补充中展示原始滴定曲线和拟合结果。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Statistical rigor and experimental design
- **Claim pointer** "All thirteen variants altered DNA binding relative to wild type" 和 "statistically significant" 的表述
- **Evidence pointer** Fig. 5; Statistical analysis section (Methods)
- **Concern** 统计方法部分描述了对84个variant–PAM组合进行两因素方差分析，但结果部分仅报告了"fold-change"和"adjusted p < 0.05"，未提供效应量、置信区间或具体的adjusted p值。此外，对于13个变体×6个PAM的组合，每个组合的生物学重复次数未在正文中说明。考虑到FP assay的变异性，3次重复可能不足以检测较小的效应量。更关键的是，作者声称"none of the engineered variants significantly improved discrimination between modified and unmodified cytosines"，但未报告用于检验这一具体假设的统计功效。
- **Why it matters** 该手稿的核心贡献之一是鉴定能够区分修饰/未修饰胞嘧啶的变体。如果统计功效不足，阴性结果可能被过度解读。同时，多个变体间的多重比较需要适当的校正方法，但正文中未明确说明。
- **Resolution test** 提供每个variant–PAM组合的重复次数、完整的ANOVA表（包括F值、自由度、效应量）、所有adjusted p值。对于"no improved discrimination"的结论，应提供功效分析或置信区间以支持阴性结果的解释。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Mechanistic interpretation
- **Claim pointer** "Residues 1,320 and 1,322 are critical for PAM recognition and DNA target binding, with residue 1,323 further modulating these effects"
- **Evidence pointer** Fig. 4, 5; Discussion
- **Concern** 作者基于13个变体的结合数据推断这些残基"critical for PAM recognition"，但缺乏直接的结构或机制证据。变体设计基于结构预测，但未进行结构验证（如共晶结构或突变体的结构分析）。此外，结合亲和力的变化可能反映的是蛋白质整体稳定性或折叠的改变，而非特异的PAM识别变化。作者在讨论中也承认"the reduced affinity may result, at least in part, from impaired R-loop formation"，这与"PAM recognition"的表述存在张力。
- **Why it matters** 如果这些残基的作用是通过影响R-loop稳定性而非直接的PAM碱基识别，那么"tuning PAM recognition"的框架可能具有误导性。这影响读者对变体设计原理的理解和未来工程策略的制定。
- **Resolution test** 提供额外的实验区分PAM识别与R-loop稳定性的贡献，例如使用不含PAM的DNA底物进行结合实验，或进行R-loop形成动力学分析。或者，在讨论中更谨慎地限定结论范围。

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Functional validation and physiological relevance
- **Claim pointer** "LbCas12a has enhanced binding and trans-cleavage activity toward DNA targets containing methylated and hydroxymethylated PAMs"
- **Evidence pointer** Fig. 6A, 6B
- **Concern** LbCas12a对修饰PAM的增强结合和切割活性仅通过体外实验证明。作者未讨论这种差异在基因组编辑或检测应用中的实际意义。例如，在基因组中，CpG甲基化通常发生在对称的CpG位点，PAM序列中的胞嘧啶甲基化是否在自然基因组中常见？此外，DETECTR assay中观察到的增强反式切割是否会导致检测灵敏度的实际提升，需要更定量的比较（如检测限的测定）。
- **Why it matters** 如果该观察仅具有体外意义而缺乏实际应用场景的验证，其科学影响力将大打折扣。Nature系列期刊的读者会关注该发现是否具有转化潜力。
- **Resolution test** 在基因组DNA或临床样本中验证LbCas12a对甲基化PAM位点的检测能力，或提供定量比较（如LOD、信噪比）表明该差异具有实际应用价值。

- **Concern ID** R1-M5
- **Severity** Major
- **Blocking** No
- **Axis** Internal consistency and interpretation
- **Claim pointer** "increasing fidelity reduces overall binding affinities to all PAMs" 与 "M5 and M6 bound TGG 2.4-fold and 1.8-fold more tightly than wild type"
- **Evidence pointer** Fig. 3B, Fig. 5, Fig. S5A
- **Concern** 手稿报告高保真变体（HF1, Hypa, evo）对所有PAM的结合亲和力降低，但工程化变体M5和M6对TGG PAM的结合亲和力反而增强。作者未充分讨论这一看似矛盾的现象。如果高保真变体的结合降低是"trade-off"的体现，那么M5/M6对TGG的增强结合是否意味着它们可能具有更高的脱靶风险？作者在讨论中未涉及这一潜在的安全性问题。
- **Why it matters** 如果M5/M6对TGG的增强结合伴随着脱靶活性的增加，这将限制其应用价值。作者需要讨论这一可能性，或提供脱靶活性的实验数据。
- **Resolution test** 在讨论中明确解释高保真变体与工程化变体结合行为的差异，并提供脱靶活性的实验评估（如体外切割 assay 或细胞实验）。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity and reproducibility
- **Affected element** Methods: FP assay conditions
- **Evidence pointer** Materials & Methods: Fluorescence polarization assay
- **Issue** 正文中未明确说明FP assay的缓冲液组成、温度、平衡时间等关键实验条件。虽然提到"binding buffer (25 mM HEPES, pH 7.4, 0.15 M KCl, 2 mM MgCl2, 1 mM TCEP)"，但未说明是否所有实验均使用该缓冲液，以及DETECTR assay的缓冲液是否不同。
- **Required correction** 在Methods中提供所有实验的完整缓冲液组成、温度、孵育时间，并注明不同实验之间的差异。

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Data presentation
- **Affected element** Fig. 5
- **Evidence pointer** Fig. 5 (location not provided in main text)
- **Issue** 正文中描述"All thirteen variants altered DNA binding relative to wild type"，但未在正文中展示变体的具体突变组合。读者需要查阅Table S3才能理解每个变体的设计逻辑。
- **Required correction** 在正文或Fig. 5图例中简要列出每个变体的突变位点，以便读者在不查阅补充材料的情况下理解实验设计。

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Language precision
- **Affected element** Discussion: "residues 1,320, 1,322 and 13,23"
- **Evidence pointer** Discussion section
- **Concern** 正文中出现"13,23"的笔误，应为"1,323"。
- **Required correction** 修正拼写错误。

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Experimental scope
- **Affected element** Yeast reporter assay
- **Evidence pointer** Fig. S6 (location not provided in main text)
- **Issue** 酵母报告实验仅测试了M1、M5和M13三个变体，且仅使用了一个AGG-PAM位点。作者未测试这些变体在其他PAM背景下的转录激活活性，限制了"binding affinity correlates with activity"结论的普适性。
- **Required correction** 在讨论中明确说明该验证实验的局限性，或补充更多PAM背景下的活性数据。

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** Literature context
- **Affected element** Introduction/Discussion
- **Evidence pointer** Introduction section
- **Issue** 引言中提到了"early and continuing efforts"扩展PAM兼容性，但未系统回顾已有的PAM工程研究（如SpCas9-VQR、SpCas9-NG、SpRY等）。讨论中也未将本研究的变体与这些已有工具进行直接比较。
- **Required correction** 在引言或讨论中增加对已有PAM工程变体的简要回顾，并讨论本研究的变体与它们的异同。

- **Technical failings that need to be addressed before the case is established** R1-M1（数据可验证性）和R1-M2（统计严谨性）是当前最需要解决的问题。没有完整的补充数据，核心结论无法被独立验证。此外，R1-M3（机制解释）需要更谨慎的表述或额外实验支持。

- **Assessment against Nature-style criteria** 
  - **Originality**: 中等。FP assay优化和系统性的结合亲和力测量具有一定新意，但方法本身并非全新。LbCas12a对修饰PAM的差异响应是一个新颖的观察，但缺乏机制解释。
  - **Scientific importance**: 中等偏低。该工作提供了有用的定量数据，但未鉴定出能显著区分修饰/未修饰胞嘧啶的SpCas9变体，限制了其在表观遗传检测中的应用潜力。LbCas12a的观察可能具有应用价值，但需要进一步验证。
  - **Interdisciplinary readership**: 有限。主要吸引CRISPR工程和合成生物学领域的研究者。表观遗传学研究者可能对LbCas12a的观察感兴趣，但该部分内容较初步。
  - **Technical soundness**: 方法设计合理，但当前呈现形式下无法充分评估数据质量。统计方法描述与结果呈现之间的不一致需要解决。
  - **Readability for nonspecialists**: 总体可读，但部分技术细节（如FP assay原理、变体设计逻辑）对非专业读者可能较难理解。建议增加示意图或简化技术描述。

- **Recommendation posture** 目前无法从提供的材料中确认核心结论的可靠性。如果补充材料能提供完整的数据支持，且作者能解决统计呈现和机制解释的问题，该工作可能达到发表标准。但当前形式下，建议"major revision required"或"not currently established from the provided evidence"。

## Risk / unsupported claims
- "All thirteen variants altered DNA binding relative to wild type" — 无补充数据支持，不可验证
- "Residues 1,320 and 1,322 are critical for PAM recognition" — 缺乏直接机制证据，属于过度解读
- "LbCas12a has enhanced binding and trans-cleavage activity toward DNA targets containing methylated and hydroxymethylated PAMs" — 仅基于体外实验，未提供定量比较或应用验证
- "increasing fidelity reduces overall binding affinities to all PAMs" — 与M5/M6对TGG增强结合的发现存在张力，未充分讨论
- "The yeast reporter assay validated the reduced binding of M1" — 仅测试了三个变体和一个PAM位点，结论外推有限
- 所有Kd值、统计检验结果、Z'因子计算 — 均指向补充材料，当前不可评估