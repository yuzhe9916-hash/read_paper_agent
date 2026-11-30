## Review setup
- **Input scope** 完整手稿（mini-review，含摘要、正文、参考文献引用）
- **Assessment boundary** 仅评估所提供材料；不评估未提供的图表内容、补充材料或同行评审历史
- **Shared manuscript claim summary** 本文为 mini-review，系统梳理 AI 在 Cas12 蛋白设计、gRNA 设计、编辑效率预测、脱靶评估及新蛋白挖掘中的应用进展，并讨论这些策略向植物基因组编辑迁移时面临的挑战
- **Visible evidence base** 正文叙述、Table 1 的引用（表格内容未提供）、参考文献引用（未提供完整文献列表）
- **Missing materials affecting confidence** Table 1 内容未提供；Figure 1 未提供；参考文献列表未提供；无法核实文中对具体模型性能数字的引用是否准确

## Reviewer
- **Overall assessment** 这是一篇结构清晰、主题聚焦的 mini-review，覆盖了 Cas12 与 AI 交叉领域的主要研究方向。作者对"AI-driven design"给出了明确的操作性定义，区分了结构引导与序列级建模两种策略，这一框架有助于读者理解该领域的多样性。对植物应用场景的特殊挑战（温度、染色质可及性、递送方式、稳定转化）的讨论是本文最有价值的部分。然而，综述的深度受限于对关键模型的技术细节描述不足，且 Table 1 和 Figure 1 的缺失使读者无法评估作者所引用的比较性结论。部分段落存在过度概括的倾向，例如将特定模型在特定细胞类型中的表现推广为一般性结论。

- **Who would be interested in the results, and why** 植物基因组编辑领域的研究人员（尤其是从事 CRISPR 工具优化的实验室）、计算生物学/机器学习应用于基因组编辑的研究者、以及关注 AI 辅助蛋白工程的方法学开发者。本文对植物特异性挑战的梳理对从事作物改良的转化研究团队具有参考价值。

- **Major strengths** 1) 对"AI-driven design"给出了清晰的两分法定义，避免了术语歧义；2) 系统梳理了从结构预测到序列建模的多层次 AI 应用；3) 对植物应用场景的独特约束（温度、染色质、递送、稳定转化）有实质性讨论，而非简单罗列；4) 指出了非植物系统训练的模型向植物迁移时的具体障碍，这一批判性视角在同类综述中不多见。

- **Major Concerns**

  - **Concern ID** R1-M1
  - **Severity** Major
  - **Blocking** No
  - **Axis** 证据充分性
  - **Claim pointer** 作者声称"enDeepCpf1 significantly improved the prediction accuracy of editing efficiency for different Cas12 variants at different target sites"
  - **Evidence pointer** Target design and editing efficiency prediction 部分；Table 1（内容未提供）
  - **Concern** 作者对 enDeepCpf1 的性能改进给出了定性描述（"significantly improved"），但未提供任何量化比较数据，如与基线模型的性能差异、测试集规模、跨变体的泛化能力等。Table 1 的缺失使读者无法核实这些结论。
  - **Why it matters** 对于一篇以"总结最新进展"为目标的综述，读者需要能够评估所引用模型的相对优劣。缺乏量化指标使"显著改进"这一说法无法验证，削弱了综述作为领域快照的参考价值。
  - **Resolution test** 在 Table 1 中补充各模型的性能指标（如 AUROC、Spearman correlation、测试集规模、与基线模型的比较），或在正文中给出至少一个代表性数字。

  - **Concern ID** R1-M2
  - **Severity** Major
  - **Blocking** No
  - **Axis** 结论外推的合理性
  - **Claim pointer** 作者在 AI-guided Cas12 improvement in plants 部分描述 en4Cas12j-8 变体时称"for some target sequences, its editing activity is comparable to that of SpCas9, and it outperforms the Cas12j-2 variant nCas12j-2 at all tested targets"
  - **Evidence pointer** AI-guided Cas12 improvement in plants 部分；引用 Bai et al., 2025
  - **Concern** 该结论基于单一研究（Bai et al., 2025），且测试靶点数量、植物物种范围、实验重复次数均未说明。"all tested targets"这一表述的适用范围不明确，读者无法判断该结论的稳健性。
  - **Why it matters** 这是文中少数直接涉及植物体内验证的正面结果之一，也是作者论证"AI 引导的 Cas12 优化在植物中有效"的关键证据。如果该结论的适用范围有限（如仅在少数靶点或单一物种中验证），则作者对植物应用前景的乐观评估可能过度。
  - **Resolution test** 补充该研究的靶点数量、物种范围、实验设计细节，或弱化表述为"在报告的靶点中"并注明样本量。

  - **Concern ID** R1-M3
  - **Severity** Major
  - **Blocking** No
  - **Axis** 覆盖完整性
  - **Claim pointer** 作者在摘要和引言中声称综述覆盖"target design, editing efficiency prediction, off-target risk assessment, and new variant discovery"
  - **Evidence pointer** 全文结构；Off-target risk assessment 部分
  - **Concern** Off-target risk assessment 部分仅用一段篇幅描述了一个基于 MLP 的框架（Kesarwani et al., 2023），未提及该领域其他重要工作，如基于深度学习的脱靶预测模型（如 DeepCRISPR 的 Cas12 扩展、CFD 评分在 Cas12 中的适用性讨论等）。考虑到脱靶评估是 Cas12 应用的核心关切之一，这一部分的覆盖明显不足。
  - **Why it matters** 综述的价值在于为读者提供领域的系统性图景。如果某一关键方向的覆盖过于单薄，读者可能对该领域的整体进展形成不完整的认识。
  - **Resolution test** 扩展该部分，至少讨论 2-3 个独立的脱靶预测方法，并比较其方法论差异和性能。

- **Minor Comments**

  - **Concern ID** R1-m1
  - **Severity** Minor
  - **Axis** 表述精确性
  - **Affected element** 引言中对 Cas12a 特性的描述
  - **Evidence pointer** Introduction 部分
  - **Issue** 作者称 Cas12a "recognizes T-rich PAM sequences"，但未指明具体 PAM 序列（如 TTN 或 TTTV），也未提及不同 Cas12a 直系同源物之间 PAM 偏好的差异。
  - **Required correction** 补充典型 PAM 序列（如 TTTV for Acidaminococcus sp. Cas12a）并注明不同来源的 Cas12a 存在 PAM 偏好差异。

  - **Concern ID** R1-m2
  - **Severity** Minor
  - **Axis** 术语一致性
  - **Affected element** 全文对 Cas12 变体的命名
  - **Evidence pointer** 多处
  - **Issue** 文中出现 Cas12j-8、Cas12i3、hpCasMINI、Cas-SF01、en4Cas12j-8 等多个变体名称，但未统一说明命名规则或变体来源（如物种来源、工程化策略）。对非专业读者可能造成混淆。
  - **Required correction** 在首次出现每个变体时注明其来源物种或工程化策略，或在 Table 1 中统一列出。

  - **Concern ID** R1-m3
  - **Severity** Minor
  - **Axis** 引用完整性
  - **Affected element** Conclusions and perspectives 部分
  - **Evidence pointer** Conclusions and perspectives 部分
  - **Issue** 作者提出"integrating protein-language models with structural prediction and experimental screening could facilitate the discovery of nucleases with self-processing activity"，但未引用任何具体方法或案例来支撑这一前瞻性判断。
  - **Required correction** 补充至少一个已发表的案例或方法学参考文献，或明确标注为作者的观点而非文献支持的建议。

- **Technical failings that need to be addressed before the case is established** R1-M1（量化指标缺失）、R1-M2（结论外推缺乏边界条件说明）

## Risk / unsupported claims
- 作者对 enDeepCpf1 和混合 CNN-SVR 模型的性能改进描述缺乏量化数据支撑，无法独立验证（R1-M1）
- en4Cas12j-8 在"all tested targets"中优于 nCas12j-2 的结论基于单一研究且未提供靶点数量与物种范围（R1-M2）
- 作者称"temperature-tolerant variants were required to achieve efficient editing in rice, maize, and tomato"（Liu et al., 2025），但未说明该结论的具体实验条件（如温度范围、变体类型），无法评估其适用范围
- 作者对 CHOOSER 模型"identifying Cas proteins with self-processing capabilities"的描述未提供该模型的性能指标（如精确率、召回率、验证集规模）
- 作者在 Conclusions 中提出的"plant-specific databases linking Cas12 variants, target sites, genomic context, editing outcomes, and off-target profiles"目前是否存在或处于开发阶段，文中未说明，属于前瞻性建议而非既有事实