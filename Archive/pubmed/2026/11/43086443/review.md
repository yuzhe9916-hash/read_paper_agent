## Review setup
- **Input scope** Abstract only
- **Assessment boundary** Claims and conclusions as stated in the abstract; no methods, figures, or supplementary data were available for evaluation
- **Shared manuscript claim summary** The authors report cryo-EM structures of the type I-F PseCAST system in multiple functional states, supported by DNA transposition assays, and propose a stepwise mechanistic model for RNA-guided DNA integration. They further claim that these findings establish a unified mechanistic blueprint for type I CASTs and provide a structural framework for engineering.
- **Visible evidence base** Abstract text only; no structural coordinates, validation statistics, assay data, or methodological details provided
- **Missing materials affecting confidence** Full manuscript, all figures and tables, methods section, cryo-EM data processing and validation statistics, transposition assay protocols and results, sequence alignments, and any supplementary information

## Reviewer
- **Overall assessment** The abstract describes a technically ambitious structural biology study addressing a question of considerable interest in the genome engineering field. The proposed stepwise mechanism, from R-loop formation through TnsC heptamerization to TnsAB recruitment and catalytic activation, is logically coherent and would represent a significant advance if fully supported by the underlying data. However, the abstract alone provides no quantitative evidence, no structural validation metrics, and no direct demonstration of the causal relationships claimed. The central mechanistic claims, particularly the allosteric coupling model, cannot be evaluated from the supplied material. The study is potentially important, but the case as presented is not yet established.

- **Who would be interested in the results, and why** Researchers in CRISPR biology and genome engineering, structural biologists studying large multi-protein complexes, and developers of gene-editing technologies. The PseCAST system's high activity in mammalian cells makes this work directly relevant to therapeutic genome editing applications. The proposed unified mechanism for type I CASTs would also interest the broader transposon biology community.

- **Major strengths** The study addresses a critical gap in understanding type I CAST transpososome assembly and activation. The use of multiple functional states captured by cryo-EM, validated by functional assays, is an appropriate and powerful approach. The reported size of the holocomplex (1.2 MDa) indicates a technically demanding structural determination. The work has clear translational relevance given PseCAST's established performance in mammalian cells.

- **Major Concerns**

- **Concern ID** R1-M1
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "conformational changes in the Cascade-TniQ module, induced by R-loop formation, are associated with target-DNA stabilization and TnsC heptamerization"
- **Evidence pointer** Abstract; specific figures not provided
- **Concern** The abstract states that R-loop-induced conformational changes are "associated with" target-DNA stabilization and TnsC heptamerization, but no structural or biochemical data are presented to support this causal or temporal relationship. The use of "associated with" is appropriately cautious, but the claim of a stepwise mechanism requires demonstration that these events are ordered and causally linked, not merely co-occurring in the same structures.
- **Why it matters** The central thesis of the paper is a "stepwise mechanism." Without evidence establishing the order and dependency of these events, the mechanistic model remains correlative. This is the foundational claim upon which the rest of the model rests.
- **Resolution test** Provide structural data showing intermediate states that capture the transition from R-loop formation to TnsC recruitment, or biochemical experiments (e.g., mutant analysis, time-resolved assays) demonstrating that R-loop formation is necessary and sufficient for TnsC heptamerization.

- **Concern ID** R1-M2
- **Severity** Major
- **Blocking** Yes
- **Axis** Evidence sufficiency
- **Claim pointer** "allosteric coupling of TnsC-TnsB and TnsB-target-DNA interactions to the conformational remodelling of the TnsB catalytic site, activating donor-DNA integration"
- **Evidence pointer** Abstract; specific figures not provided
- **Concern** The abstract claims a specific allosteric mechanism linking protein-protein and protein-DNA interactions to catalytic site remodeling. This is a strong mechanistic claim requiring direct evidence: conformational comparison of the TnsB catalytic site in active versus inactive states, demonstration that the observed remodeling is functionally consequential, and exclusion of alternative explanations (e.g., the remodeling is a crystallization artifact or occurs independently of the proposed interactions).
- **Why it matters** This is the culminating mechanistic claim of the paper and the basis for the proposed "unified blueprint." If the allosteric coupling is not rigorously demonstrated, the central conclusion is undermined.
- **Resolution test** Provide structural alignments showing distinct TnsB catalytic site conformations across states, with functional validation (e.g., mutations at the TnsC-TnsB interface that abolish both remodeling and integration activity).

- **Concern ID** R1-M3
- **Severity** Major
- **Blocking** Yes
- **Axis** Generalizability
- **Claim pointer** "establish a unified mechanistic blueprint for RNA-guided DNA integration by type I CASTs"
- **Evidence pointer** Abstract; no comparative data referenced
- **Concern** The abstract studies a single system (type I-F PseCAST) and claims a "unified" mechanism for all type I CASTs. No comparative structural or functional data from other type I CAST systems are presented or referenced in the abstract. Type I CASTs include multiple subtypes (I-B, I-C, I-D, I-E, I-F) with known variations in architecture and function.
- **Why it matters** Overgeneralization from a single system could mislead the field and subsequent engineering efforts. The claim of universality requires either comparative data or a clearly justified structural argument for conservation.
- **Resolution test** Provide structural or sequence-based evidence for conservation of the key mechanistic features across type I CAST subtypes, or temper the claim to be specific to type I-F systems with a discussion of likely conserved features.

- **Concern ID** R1-M4
- **Severity** Major
- **Blocking** No
- **Axis** Technical validation
- **Claim pointer** "validated by DNA transposition assays"
- **Evidence pointer** Abstract; assay details not provided
- **Concern** The abstract mentions validation by DNA transposition assays but provides no information on the nature of these assays, the mutants tested, or the quantitative outcomes. It is unclear whether the assays test the specific mechanistic predictions derived from the structures or merely confirm that the system is functional.
- **Why it matters** The integration of structural and functional data is a key strength of the study, but the abstract does not demonstrate that the functional data specifically test the structural model. Without this linkage, the validation claim is weak.
- **Resolution test** Describe the specific mutants and assays used to test structural predictions, and show that the functional results correlate with the structural observations.

- **Minor Comments**

- **Concern ID** R1-m1
- **Severity** Minor
- **Axis** Clarity
- **Affected element** Terminology
- **Evidence pointer** Abstract, first sentence
- **Issue** The term "nuclease-deficient CRISPR-Cas system" is used without specifying which nuclease is deficient. For a general audience, this may be unclear.
- **Required correction** Specify the nuclease (e.g., Cas8f, Cas7f) or rephrase to "catalytically inactivated CRISPR-Cas effector complex."

- **Concern ID** R1-m2
- **Severity** Minor
- **Axis** Completeness
- **Affected element** Structural resolution
- **Evidence pointer** Abstract; no resolution information provided
- **Issue** The abstract does not report the resolution of the cryo-EM structures. For a structural biology paper, this is a key quality metric.
- **Required correction** Include resolution ranges for the reported structures in the abstract or indicate that this information is in the main text.

- **Concern ID** R1-m3
- **Severity** Minor
- **Axis** Context
- **Affected element** Comparison to prior work
- **Evidence pointer** Abstract; no comparative discussion
- **Issue** The abstract does not contextualize the findings relative to previously published CAST structures (e.g., type V-K or type I-B systems). This makes it difficult to assess the novelty of the specific claims.
- **Required correction** Add a sentence in the abstract or introduction noting how these structures differ from or extend prior CAST structural studies.

- **Concern ID** R1-m4
- **Severity** Minor
- **Axis** Precision
- **Affected element** Claim scope
- **Evidence pointer** Abstract, final sentence
- **Issue** The phrase "provide a structural framework to guide their engineering" is vague. It is unclear what specific engineering guidance the structures provide beyond general mechanistic understanding.
- **Required correction** Specify at least one concrete engineering implication (e.g., identification of residues that could be mutated to modulate integration efficiency or specificity).

- **Technical failings that need to be addressed before the case is established** R1-M1 (stepwise mechanism not established), R1-M2 (allosteric coupling not demonstrated), R1-M3 (generalizability claim unsupported). These are the core mechanistic claims of the paper and cannot be evaluated from the abstract alone.

- **Assessment against Nature-style criteria** 
  - Originality: Potentially high. A complete structural characterization of a type I-F CAST system in multiple functional states would be a significant advance over existing studies, which have focused on other subtypes or isolated components. However, the abstract does not clearly differentiate the findings from prior CAST structures.
  - Scientific importance: High if the mechanistic claims hold. Understanding the integration mechanism at this level of detail would inform engineering of CAST systems for genome editing, a topic of substantial current interest.
  - Interdisciplinary readership: Moderate to high. The work bridges structural biology, CRISPR biology, and genome engineering. The abstract is written accessibly, though some specialized terminology (e.g., "TnsC heptamerization") may limit accessibility.
  - Technical soundness: Not assessable from the abstract. No validation metrics, resolution information, or methodological details are provided. The claimed 1.2 MDa holocomplex structure is technically demanding, which speaks to the authors' capability, but the quality of the structures cannot be evaluated.
  - Readability for nonspecialists: The abstract is well-structured and logically organized, but assumes familiarity with CAST system components and nomenclature. The stepwise mechanism is described clearly, which helps nonspecialist comprehension.

- **Recommendation posture** Currently not established from the provided evidence. The abstract describes a potentially important study with a coherent mechanistic model, but the core claims cannot be evaluated without the full manuscript, figures, and validation data. The recommendation would be supportive if the technical concerns regarding the stepwise mechanism, allosteric coupling, and generalizability are resolved in the full manuscript.

## Risk / unsupported claims
- The "unified mechanistic blueprint for type I CASTs" is unsupported from the abstract alone, as only a single system (type I-F PseCAST) is studied.
- The "stepwise mechanism" is asserted but not demonstrated; the abstract provides no evidence for the ordering or causal linkage of the proposed steps.
- The "allosteric coupling" model is a strong mechanistic claim that requires direct structural and functional evidence not visible in the abstract.
- The claim that the structures "provide a structural framework to guide engineering" is vague and not substantiated with specific examples.
- The validation by "DNA transposition assays" is mentioned but not described in sufficient detail to assess its relevance to the structural model.