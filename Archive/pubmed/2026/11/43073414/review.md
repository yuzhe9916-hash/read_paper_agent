## Review setup
- **Input scope** 完整手稿（摘要、引言、结果、讨论、方法、图注）
- **Assessment boundary** 仅基于提供的材料进行评估；未提供补充图、补充表、补充数据文件及源数据的具体内容
- **Shared manuscript claim summary** 作者报告了Casδ-1（一种小型RNA引导的内切核酸酶）的生化与结构表征，包括：人细胞中的高效编辑与低脱靶；体外dsDNA切割活性及NTS/TS切割位点定位；靶标依赖的trans-cleavage活性；3.04 Å分辨率的Casδ-1-crRNA-dsDNA三元复合物冷冻电镜结构；PAM识别、crRNA组织及RuvC结构域介导的双链切割机制；基于结构比较提出的从TnpB到Cas12的进化路径假说
- **Visible evidence base** 图1a–g（细胞编辑、体外切割、切割位点、trans-cleavage、饱和实验）；图2a–c（整体结构）；图3a–i（crRNA识别）；图4a–h（PAM识别、NTS结合、突变验证）；图5a–f（结构比较与进化模型）；补充图1a–e、2（仅提及，内容未提供）；补充表1（仅提及，内容未提供）；补充数据1–3（仅提及，内容未提供）
- **Missing materials affecting confidence** 补充图1–2、补充表1、补充数据1–3的具体内容未提供；冷冻电镜数据质量指标（如FSC曲线、局部分辨率图、方向分布图）未在正文中展示；图1d、e中切割位点定位的原始凝胶数据未展示；图4h中细胞编辑实验的统计细节（如生物学重复数、统计检验方法）未在正文或图注中说明

## Reviewer
- **Overall assessment** 该手稿对Casδ-1这一新型小型RNA引导内切核酸酶进行了系统的生化与结构表征，核心发现——包括PAM识别机制、crRNA组织方式、RuvC结构域介导的双链切割机制以及基于结构比较提出的进化路径——对该领域具有实质性贡献。3.04 Å分辨率的冷冻电镜结构为理解Casδ-1的催化机制提供了直接的结构证据。然而，若干关键证据（补充材料）未在本次评审范围内提供，部分结论的支撑强度无法充分评估。此外，进化路径的论述在部分段落中超出了当前数据所能支撑的范围，需要更谨慎的表述。

- **Who would be interested in the results, and why** 该研究对以下群体具有直接吸引力：(1) CRISPR-Cas领域的研究人员，特别是关注新型Cas效应物发现与机制表征的实验室；(2) 基因编辑工具开发人员，Casδ-1的紧凑尺寸和简单RNA引导要求使其成为潜在的递送优化候选工具；(3) 进化生物学研究者，Casδ-1作为连接TnpB与经典Cas12的进化中间体的定位具有比较基因组学意义；(4) 分子诊断领域，其靶标依赖的trans-cleavage活性可能被开发为检测平台。

- **Major strengths** 1. 研究填补了Casδ-1结构信息的空白，3.04 Å分辨率的冷冻电镜结构为理解其工作机制提供了直接依据。2. 生化实验与结构分析结合紧密，突变验证实验（图4g、h）将结构观察与功能结果联系起来。3. 与Cas12h的结构比较（图5a–e）为理解RuvC结构域如何从单链切割进化为双链切割提供了有价值的结构基础。4. 对PAM识别的分子细节（Ser111、Tyr114、Thr359）进行了结构-功能双重验证，增强了结论的可信度。

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** 证据完整性
- **Claim pointer** 作者声称"通过冷冻电镜结构揭示了RuvC结构域介导的DNA切割机制"，并基于结构比较提出Casδ-1与Cas12h的切割活性差异源于RuvC活性位点口袋的开放程度（17.9 Å vs 8.5 Å）
- **Evidence pointer** 图4d–f、图5d–e；补充图8（内容未提供）
- **Concern** 核心机制结论依赖于NTS在RuvC活性位点中的结合模式（图4d–f），但正文中未展示该区域的局部分辨率质量、NTS的B-factor或occupancy信息，也未提供与已发表结构（如Cas12h）的活性位点叠加比较的定量数据。补充图8被引用为"与多篇已发表研究的NTS结合模式一致"，但该补充图内容不在本次评审范围内。此外，图5d–e中17.9 Å与8.5 Å的口袋宽度测量方法（如测量的原子对、测量方向）未在正文或图注中说明。
- **Why it matters** 该结构比较是作者解释Casδ-1双链切割能力与Cas12h单链切割差异的核心证据，也是进化论述的关键支撑。如果该测量缺乏明确的方法学描述或局部结构质量不足以支撑该结论，则核心机制主张的可靠性将受到影响。
- **Resolution test** 在正文或方法中明确说明口袋宽度的测量方法（包括选择的原子对和测量方向）；展示RuvC活性位点区域的局部分辨率图或密度图与模型的拟合质量；提供与Cas12h活性位点的定量结构叠加比较。

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** 数据可获取性
- **Claim pointer** 作者声称"Casδ-1表现出高保真度，在预测的脱靶位点未检测到可观察的插入缺失突变"（图1a、b）
- **Evidence pointer** 图1a、b；方法"Cell culture and plasmid transfection"部分
- **Concern** 脱靶分析仅检测了由Cas-OFFinder预测的位点，这是一种计算预测工具，其预测范围有限。作者未提供全基因组水平的脱靶分析（如GUIDE-seq、CIRCLE-seq或Digenome-seq），因此"高保真度"的表述可能超出当前证据所能支撑的范围。此外，图1a、b中仅展示了VEGFA和AAV1两个位点的数据，统计细节（如测序深度、生物学重复数、检测下限）未在正文或图注中说明。
- **Why it matters** 高保真度是Casδ-1作为基因编辑工具的核心卖点之一。如果该结论仅基于有限位点的靶向测序，读者可能高估其安全性。Nature Communications的读者群包括转化医学研究者，该表述需要更严格的证据支撑或更谨慎的措辞。
- **Resolution test** 将"高保真度"的表述限定为"在所检测的预测脱靶位点中未检测到脱靶突变"；或补充全基因组脱靶分析数据；或在正文中明确说明检测方法的局限性。

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** 结论与证据匹配度
- **Claim pointer** 作者提出"Casδ-1占据TnpB与经典Cas12之间的进化中间位置"，并基于结构比较" delineate the evolutionary trajectory from TnpB to canonical type V systems as proceeding sequentially through Casδ-1 and Cas12h, culminating in Cas12a and Cas12b"
- **Evidence pointer** 图5f；讨论部分
- **Concern** 进化路径的论述主要基于结构相似性和结构域存在/缺失的比较，但缺乏系统发育分析（如最大似然树或贝叶斯推断）的支撑。Casδ-1与Cas12h的结构相似性（RMSD 3.1 Å）可以支持同源关系，但"顺序进化"的表述暗示了时间方向性，这需要系统发育分析或至少更广泛的比较基因组学证据。此外，作者未讨论水平基因转移或基因重组可能对Casδ-1进化位置的影响。
- **Why it matters** 进化论述是讨论部分的重要组成，也是该研究超越单纯结构表征的增值点。但如果该论述缺乏方法学支撑，可能被领域内专家视为过度解读，削弱整体论述的可信度。
- **Resolution test** 补充系统发育分析或明确将论述限定为"结构比较提示Casδ-1可能代表一种中间状态"，避免使用暗示时间顺序的措辞。

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** 方法学完整性
- **Claim pointer** 作者报告了Casδ-1在Ni²⁺存在下表现出切割活性（补充图1b），并据此提出"宽泛的金属离子耐受性可能代表一种在镁限制环境下的补偿策略"
- **Evidence pointer** 补充图1b（内容未提供）；讨论部分
- **Concern** 金属离子依赖性实验的详细结果仅在补充图1b中展示，不在本次评审范围内。正文中未提供Ni²⁺切割活性的定量数据（如相对活性百分比、剂量响应曲线），也未与其他Cas12家族成员的金属离子依赖性进行比较。此外，讨论中提出的"补偿策略"假说缺乏实验验证。
- **Why it matters** 金属离子耐受性是一个有趣的发现，如果得到充分表征，可能具有应用价值（如在某些金属离子富集环境中的活性调控）。但当前证据不足以评估该发现的稳健性和独特性。
- **Resolution test** 在正文中提供Ni²⁺活性的定量数据；或将该论述明确标记为推测性假说。

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** 表述准确性
- **Affected element** 摘要与讨论中对"miniature"的强调
- **Evidence pointer** 摘要；讨论部分
- **Issue** 作者反复强调Casδ-1的"miniature"特性，但正文中未提供Casδ-1与Cas9、Cas12a等常用编辑器在蛋白大小上的直接比较数据（如氨基酸数目对比表）。
- **Required correction** 在正文中提供Casδ-1与其他Cas效应物的尺寸比较（如氨基酸数目），或弱化"miniature"的表述。

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** 方法学描述
- **Affected element** 图1d、e中切割位点定位实验
- **Evidence pointer** 图1d、e；方法"Nucleic acid cleavage assays"部分
- **Issue** 切割位点定位实验使用了荧光标记的寡核苷酸底物，但方法中未说明使用的是何种荧光标记（如6-FAM、TAMRA、Cy5），也未说明标记位置（5'端或3'端）如何影响切割产物的电泳迁移率分析。
- **Required correction** 在方法中补充荧光标记的具体信息，并说明切割产物大小计算方式。

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** 数据呈现
- **Affected element** 图4g、h中突变实验的统计信息
- **Evidence pointer** 图4g、h
- **Issue** 图4g、h中展示了多个突变体的活性变化，但图注中未说明实验重复次数、误差棒类型（SD或SEM）以及统计检验方法。
- **Required correction** 在图注中补充统计信息，或在方法中统一说明。

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** 文献引用
- **Affected element** 引言中关于Cas12家族成员的描述
- **Evidence pointer** 引言部分
- **Issue** 引言中提到"compact members of the Cas12 family, such as Cas12j, have been demonstrated to exhibit high mismatch sensitivity"，但未提供具体文献引用编号。
- **Required correction** 补充相应文献引用。

- **Concern ID** R1-m5
- **Severity** Minor
- **Axis** 结构图质量
- **Affected element** 图2b、c
- **Evidence pointer** 图2b、c
- **Issue** 图2b、c中Casδ-1各结构域的颜色方案与图2a的域组织图一致，但CTD域在结构图中未显示（因未解析），建议在图注中明确说明CTD未能在密度图中解析。
- **Required correction** 在图注中补充说明CTD未解析。

- **Concern ID** R1-m6
- **Severity** Minor
- **Axis** 术语一致性
- **Affected element** 全文
- **Evidence pointer** 全文
- **Issue** 作者在部分段落中使用"Casδ-1"，在另一些段落中使用"Casδ−1"（含Unicode减号），术语格式不统一。
- **Required correction** 统一使用"Casδ-1"。

## Risk / unsupported claims
1. **"高保真度"声明**：基于有限位点的靶向测序（图1a、b），未提供全基因组脱靶分析，该表述超出当前证据支撑范围。
2. **进化路径的"顺序"论述**：图5f和讨论中提出的"从TnpB经Casδ-1、Cas12h到Cas12a/Cas12b的顺序进化"缺乏系统发育分析支撑，属于结构比较基础上的推测。
3. **"宽泛的金属离子耐受性作为补偿策略"**：该假说缺乏实验验证，且Ni²⁺活性的定量数据仅在补充材料中（不在评审范围内）。
4. **"Casδ-1的紧凑crRNA支架"**：摘要和引言中暗示Casδ-1的crRNA比经典Cas12更简单，但正文中未提供crRNA长度或结构复杂性的直接比较数据。
5. **"慢产物释放"解释**：图1g中DNA/酶比例接近等摩尔时活性饱和被解释为"慢产物释放"，但未提供直接证据（如产物释放动力学实验）排除其他解释（如底物抑制或酶失活）。