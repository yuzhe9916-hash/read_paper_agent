## Review setup
- **Input scope** 全文（含摘要、引言、结果、讨论、材料与方法）
- **Assessment boundary** 仅基于所提供手稿文本进行评估；补充材料（图S1、表1、表2、文件S1–S3）内容不可直接核验
- **Shared manuscript claim summary** 作者报告了在glaucophyte Cyanophora paradoxa中建立首个CRISPR–Cas9基因编辑方案，通过电穿孔递送核糖核蛋白复合物靶向破坏单拷贝APT基因座，获得两个独立突变株系，均表现出2-氟腺嘌呤抗性且生长正常
- **Visible evidence base** 结果部分包含：HMM搜索与拷贝数分析、体外DNA切割验证、电穿孔与突变体筛选、Sanger测序确认突变、21天生长曲线、AlphaFold结构预测
- **Missing materials affecting confidence** 图1–4、表1–2、图S1、文件S1–S3均未提供；突变体分离的详细流程（单细胞分离效率、筛选时间线）描述有限；未提供Southern blot或全基因组测序等独立验证脱靶效应的手段

## Reviewer
- **Overall assessment** 该手稿报告了glaucophyte中首个成功的基因编辑方案，填补了Archaeplastida功能基因组学的一个明确空白。方法学上采用DNA-free RNP电穿孔策略，逻辑合理，规避了该物种缺乏内源启动子验证和DNA整合不确定性的问题。两个独立突变体的获得、Sanger测序确认以及表型（2-FA抗性）与基因型的一致性，构成了有说服力的证据链。主要不足在于：突变体分离效率未量化、脱靶分析仅依赖计算预测、生长曲线统计处理不明确。总体而言，这是一个方法学上扎实、领域内需求明确的贡献，但需补充若干技术细节后方可完全支撑其结论。

- **Who would be interested in the results, and why** 藻类功能基因组学研究者、光合真核生物进化生物学家、以及从事非模式生物基因编辑方法开发的技术专家。该工作为glaucophyte这一关键进化节点类群提供了首个实验操作工具，对研究质体起源、内共生事件和Archaeplastida早期演化具有直接价值。同时，APT/2-FA选择系统的跨物种适用性使其对更广泛的藻类研究群体具有参考意义。

- **Major strengths** 1) 填补明确空白：glaucophyte此前完全缺乏基因编辑工具，该工作具有首创性；2) 方法设计合理：DNA-free RNP策略避免了启动子验证和转基因整合等不确定因素；3) 证据链完整：从体外切割验证到突变体分离、基因型确认和表型表征，逻辑连贯；4) 突变体稳定性：21天生长监测显示突变体在选择性条件下生长正常，支持长期维持的可行性。

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** No
- **Axis** 技术充分性
- **Claim pointer** "From all electroporation trials, two flasks showed stable growth under 2-FA" 以及 "Two independent lines were described"
- **Evidence pointer** Results, "Electroporation and selection of apt mutants" 部分；location not provided
- **Concern** 作者报告从20次电穿孔试验（2个株系 × 10次）中仅获得2个稳定生长的培养瓶，但未提供突变体分离效率的量化数据。具体而言：20次试验中多少瓶出现初步生长？单细胞分离的成功率是多少？从电穿孔到获得纯合突变体的时间线是多久？这些参数对方法学的可复制性至关重要，也是读者评估该方案实用性的关键信息。
- **Why it matters** 基因编辑方案的实用价值不仅在于"可行"，更在于"效率可预期"。缺乏效率数据，其他实验室难以判断该方案的投入产出比，也无法优化实验设计。
- **Resolution test** 补充突变体分离效率的量化描述（如：X次电穿孔中获得Y个抗性克隆，其中Z个经测序确认为靶向突变），并提供从电穿孔到获得稳定突变株系的时间线。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** No
- **Axis** 数据呈现完整性
- **Claim pointer** "Both lines were insensitive to 2-fluoroadenine and displayed normal growth relative to the wild-type strain"
- **Evidence pointer** Results, "apt1 and apt2 mutants are stable and grow under 2FA-selection" 部分；图3
- **Concern** 生长曲线数据（图3）的统计处理未在正文中说明。作者提到"three replicates were conducted"，但未说明数据展示方式（均值±SD/SEM？）、统计检验方法（是否有显著性检验？）、以及21天监测的时间点密度。此外，图4的"representative culture image"作为定性证据，其代表性如何保证？
- **Why it matters** 生长表型是突变体功能验证的核心指标。缺乏明确的统计描述，读者无法判断"normal growth"这一结论的稳健性，也无法评估生物学变异的影响。
- **Resolution test** 在图例或方法部分明确统计方法（如：数据以均值±SD展示，n=3，使用双向ANOVA进行组间比较），并说明时间点采样频率。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** 脱靶效应评估
- **Claim pointer** "Guide specificity was guaranteed by CRISPOR"
- **Evidence pointer** Materials and Methods, "Ribonucleoprotein complex design" 部分
- **Concern** 脱靶效应的评估完全依赖CRISPOR的计算预测。作者列出了预测的off-target位点（34个四错配、3个三错配、1个两错配），但未提供任何实验验证。对于方法学首创性论文，读者会期望至少对预测的高风险位点进行Sanger测序验证，或讨论脱靶风险在该系统中的可能影响。
- **Why it matters** 基因编辑工具的可信度取决于其特异性。仅依赖计算预测而不进行实验验证，在方法学论文中是不够充分的，尤其当该方案将被其他实验室采用时。
- **Resolution test** 对预测的两错配和三错配位点进行PCR扩增和Sanger测序，确认无脱靶突变；或在讨论中明确说明脱靶验证的局限性和未来计划。

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** 结论外推范围
- **Claim pointer** "This work provides a long-missing toolkit for functional studies in glaucophytes"
- **Evidence pointer** Discussion, "First characterization of a knockout mutant in glaucophytes" 部分
- **Concern** 作者在讨论中估计该方案可应用于199个其他物种，但这一外推基于的假设（电穿孔效率、RNP递送兼容性、APT单拷贝性）仅在一个物种中验证。glaucophyte四个属之间的细胞壁组成、培养条件差异可能显著影响方法的可转移性。
- **Why it matters** 对方法普适性的过度承诺可能误导其他研究者投入无效尝试。适度的表述和明确的适用条件说明更为科学。
- **Resolution test** 在讨论中明确说明该估计的假设条件，并建议在其他glaucophyte物种中验证的优先级标准。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** 数据可获取性
- **Affected element** 表1与图S1的HMM搜索结果
- **Evidence pointer** Results, "APT locus and copy number verification" 部分；表1、图S1
- **Issue** 表1和图S1作为补充材料未在正文中充分解读。294个物种中APT拷贝数分布的具体模式、glaucophyte与其他类群的比较意义未在正文中讨论。
- **Required correction** 在正文中简要总结HMM搜索的关键发现（如"绝大多数Archaeplastida物种携带单拷贝APT，而陆地植物中拷贝数显著扩增"），并解释该发现对选择APT作为选择标记的支撑意义。

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** 方法描述完整性
- **Affected element** 电穿孔参数
- **Evidence pointer** Materials and Methods, "Electroporation" 部分
- **Issue** 电穿孔参数仅给出电压、脉冲数等基本设置，未说明细胞密度、RNP浓度、电穿孔缓冲液体积等关键变量。这些参数对实验复现至关重要。
- **Required correction** 补充细胞密度（如cells/ml）、RNP用量（μg或pmol）、电穿孔总体积等参数。

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** 术语准确性
- **Affected element** 摘要中"arguably described as a sister group of green plants"
- **Evidence pointer** Summary 部分
- **Issue** "arguably"一词在系统发育语境中略显模糊。近期系统基因组学研究对glaucophytes位置已有较明确结论，建议使用更精确的表述。
- **Required correction** 改为"recent phylogenomic analyses support a sister group relationship between glaucophytes and green plants"或类似表述，并引用相应文献。

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** 文献支撑
- **Affected element** 引言中关于glaucophytes重要性的论述
- **Evidence pointer** Introduction 部分
- **Issue** 引言对glaucophytes在质体演化研究中的独特价值论述充分，但未引用近期关于glaucophyte基因组或比较基因组学的研究，可能使非专业读者低估该领域的活跃程度。
- **Required correction** 补充1–2篇近期glaucophyte基因组或进化研究的引用，以体现领域进展。

- **Technical failings that need to be addressed before the case is established** R1-M1（效率数据缺失）、R1-M2（统计描述不完整）、R1-M3（脱靶验证不足）。这些不构成对核心结论（基因编辑可行）的否定，但影响方法学的完整性和可复制性评估。

- **Assessment against Nature-style criteria** 
  - **Originality**：高。这是glaucophyte中首个基因编辑方案，方法本身虽为已有技术的组合应用，但目标物种的首次突破具有明确原创性。
  - **Scientific importance**：中高。glaucophyte是Archaeplastida中唯一缺乏功能基因组学工具的类群，该工作填补了这一空白，对质体起源和早期真核演化的实验研究具有直接推动作用。
  - **Interdisciplinary readership**：中。主要受众为藻类学、进化生物学和植物科学研究者；方法学部分对合成生物学和基因组编辑领域也有一定吸引力，但整体受众范围相对集中。
  - **Technical soundness**：中。核心实验逻辑合理，证据链基本完整，但效率数据缺失、脱靶验证不足和统计描述不明确削弱了技术严谨性的评价。
  - **Readability for nonspecialists**：中。摘要和引言对glaucophyte的背景介绍清晰，但结果部分对非专业读者可能略显技术化；图表（未提供）的解读依赖正文说明。

- **Recommendation posture** 有条件支持。核心结论（CRISPR–Cas9基因编辑在C. paradoxa中可行）有充分证据支撑，但需补充突变体分离效率数据、明确统计方法、增加脱靶验证（或明确讨论其局限性）后方可完全确立方法学的完整性和可复制性。

## Risk / unsupported claims
1. "This work provides a long-missing toolkit for functional studies in glaucophytes" — 该表述暗示方法的普适性，但仅在单一物种中验证，外推至整个glaucophyte类群缺乏直接证据。
2. "We estimate that this approach can be used on 199 other species" — 该估计基于HMM搜索的序列存在性，未考虑电穿孔效率、RNP递送兼容性、培养条件等实际限制，属于推测性声明。
3. "Both lines were insensitive to 2-fluoroadenine and displayed normal growth relative to the wild-type strain" — 生长表型的统计支撑不明确（见R1-M2），"normal growth"的结论稳健性无法从当前描述中完全评估。
4. "Guide specificity was guaranteed by CRISPR" — "guaranteed"一词过于绝对；计算预测不能等同于实验验证，该表述超出证据支持范围。