## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, or numerical data were available for verification
- **Shared manuscript claim summary** The authors report that G-quadruplex (G4) structures formed by (TGGG)n sequences can act as cis-targets for Cas12a activation while simultaneously suppressing collateral trans-cleavage of single-stranded DNA, and that this functional asymmetry depends on G4 architecture, sequence context, and ionic conditions
- **Visible evidence base** Abstract text only; no figures, tables, methods, or supplementary materials provided
- **Missing materials affecting confidence** Full methods, all experimental data (fluorescence curves, CD spectra, FRET traces, gel images), statistical analyses, construct sequences, and control details

## Reviewer
- **Overall assessment** The abstract presents an interesting and potentially significant observation regarding structure-dependent regulation of Cas12a activities. The central claim, that G4 folding can uncouple cis-activation from trans-cleavage, is conceptually novel and would be of interest to the CRISPR diagnostics and nucleic-acid structure communities. However, the abstract alone provides insufficient detail to evaluate the robustness of the experimental evidence. Several claims are stated without quantitative support, and the mechanistic interpretation rests on inferences that cannot be verified from the provided material. The work appears promising but the case is not fully established from the abstract alone.

- **Who would be interested in the results, and why** Researchers developing CRISPR-based diagnostic platforms would be interested in the potential to control trans-cleavage output through DNA structure. The nucleic-acid structure community, particularly those studying G-quadruplex biology, would find the functional coupling between G4 folding and enzyme activity relevant. Additionally, groups working on Cas12a biochemistry and on engineering programmable nuclease specificity would benefit from understanding how substrate structure modulates enzyme function.

- **Major strengths** The central observation, that G4 architecture can suppress trans-cleavage while preserving cis-activation, is conceptually novel and potentially impactful. The use of multiple orthogonal assays (fluorescence, CD, FRET, electrophoresis) suggests methodological breadth. The inclusion of control experiments, such as G-rich non-G4 sequences and core-disrupted variants, indicates attention to ruling out trivial explanations based on guanine content.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "G4-forming sequences activated Cas12a as guide-complementary cis-targets, while their labelled counterparts showed almost complete suppression of collateral trans-cleavage"
- **Evidence pointer** Abstract; location not provided
- **Concern** The abstract states that G4-forming sequences activated Cas12a as cis-targets while suppressing trans-cleavage, but no quantitative data are provided. The magnitude of activation, the degree of suppression, and the dynamic range of the assays are not reported. The term "almost complete suppression" is vague and cannot be evaluated without numerical values or representative traces.
- **Why it matters** The central claim of functional uncoupling rests entirely on the demonstration that cis-activation occurs while trans-cleavage is suppressed. Without quantitative evidence showing the extent of both activities, the reader cannot assess whether the effect is robust, partial, or within experimental noise.
- **Resolution test** Provide quantitative values for cis-activation (e.g., fold-change over background) and trans-cleavage rates (e.g., initial velocities or endpoint fluorescence) for G4 versus linear controls, with error bars and statistical comparisons.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Mechanistic interpretation
- **Claim pointer** "FRET controls using shortened terminal segments linked G4 structural rearrangement to recognition by preassembled gRNA-Cas12a and activation measured with a separate reporter"
- **Evidence pointer** Abstract; location not provided
- **Concern** The FRET experiments are described as linking G4 structural rearrangement to recognition and activation, but the logic of this connection is not explained. It is unclear what conformational change is being monitored, how the shortened terminal segments relate to the full G4 construct, and how FRET efficiency changes correlate with functional outcomes.
- **Why it matters** The mechanistic claim that G4 structural rearrangement is responsible for the observed functional asymmetry depends on this FRET evidence. Without a clear description of the FRET design and the relationship between structural and functional readouts, the interpretation remains speculative.
- **Resolution test** Describe the FRET construct design, the specific conformational states monitored, and show quantitative correlation between FRET changes and activation/suppression measurements.

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** No
- **Axis** Generalizability
- **Claim pointer** "K(+) increased G4 thermal persistence and reduced reporter-cleavage rates"
- **Evidence pointer** Abstract; location not provided
- **Concern** The effect of K(+) is reported as a single observation, but the abstract does not specify the concentration range tested, whether the effect was dose-dependent, or whether it was observed with both LbCas12a and AsCas12a. The connection between thermal persistence and functional suppression is implied but not explicitly demonstrated.
- **Why it matters** The claim that ionic conditions modulate the functional asymmetry suggests a condition-dependent mechanism. If the K(+) effect is not dose-dependent or is enzyme-specific, the generalizability of the proposed regulatory mechanism would be weakened.
- **Resolution test** Provide dose-response data for K(+) effects on both G4 stability and trans-cleavage rates, and specify whether the effect is consistent across both Cas12a orthologs tested.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract; location not provided
- **Issue** The term "labelled counterparts" is ambiguous. It is unclear whether this refers to fluorescently labelled G4 constructs, or to constructs with a different type of label, and how labelling would affect G4 folding or enzyme recognition.
- **Required correction** Specify the nature of the label, its position, and provide evidence that labelling does not disrupt G4 formation.

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Sequence context
- **Evidence pointer** Abstract; location not provided
- **Issue** The abstract mentions the G4 scaffold (TGGG)(n) but does not specify the number of repeats tested, the flanking sequences, or whether multiple G4 variants were compared.
- **Required correction** Provide the specific sequences used and the range of repeat numbers tested.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Interpretation
- **Affected element** Control logic
- **Evidence pointer** Abstract; location not provided
- **Issue** The statement that "core disruption and G-rich non-G4 controls restored reporter cleavage" is presented as evidence for G4 architecture specificity, but the abstract does not describe what "core disruption" entails or how the non-G4 controls were designed.
- **Required correction** Describe the disruption strategy and the sequence features of the non-G4 controls to allow assessment of whether they adequately control for G4 structure.

- **Technical failings that need to be addressed before the case is established** R1-M1 and R1-M2 are the primary technical concerns. The absence of quantitative data for the central claim and the unclear FRET logic prevent the case from being established from the abstract alone. R1-M3 is secondary but relevant to the generalizability of the proposed mechanism.

- **Assessment against Nature-style criteria** 
  - Originality: The concept of using G4 structure to functionally uncouple cis-activation from trans-cleavage is original and not a straightforward extension of existing work on Cas12a substrate specificity.
  - Scientific importance: If fully substantiated, the finding would have implications for understanding how DNA structure modulates Cas12a function and for designing structure-responsive diagnostic systems. The importance is moderate to high within the CRISPR diagnostics and nucleic-acid structure fields.
  - Interdisciplinary readership: The topic bridges structural biology, enzymology, and diagnostic assay development, which could attract readers across these communities. However, the abstract does not yet articulate the broader implications in a way that would draw a wide interdisciplinary audience.
  - Technical soundness: Cannot be fully assessed from the abstract. The use of multiple orthogonal methods is encouraging, but the lack of quantitative data and unclear FRET logic prevent verification of technical rigor.
  - Readability for nonspecialists: The abstract is reasonably accessible, though terms such as "cis-activation" and "collateral trans-cleavage" are used without brief definition. The logic of the findings is presented clearly at a conceptual level.

- **Recommendation posture** Currently not established from the provided evidence. The central claim is interesting and potentially significant, but the abstract alone does not provide sufficient quantitative or mechanistic detail to support the conclusions. A full manuscript with complete experimental data would be required to assess whether the case can be made.

## Risk / unsupported claims
- The claim of "almost complete suppression" of trans-cleavage is unsupported without quantitative data.
- The mechanistic link between G4 structural rearrangement and functional outcomes, based on FRET, is not evaluable from the abstract.
- The statement that G4 functions as a "productive cis-target" is asserted but not quantitatively demonstrated.
- The generalizability of the K(+) effect across both Cas12a orthologs is not established.
- The claim that resistance depends on "G4 architecture rather than guanine content" is plausible but cannot be verified without details of the control constructs.